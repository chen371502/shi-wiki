# Deleted Pages Index Consistency Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Align `extract_frontmatter.py` query commands (`--all`, `--summarize`, `--search`, `--related`) with `build_index` behavior by excluding knowledge pages whose source file is marked `deleted` in `work-index.json`.

**Architecture:** Add a `_load_page_status_map()` helper that reads `work-index.json` and maps each knowledge page filename to its source file's status. Extract an `_iter_visible_pages()` generator to DRY up the common "glob .md files, skip index.md, skip deleted, load page" loop across `cmd_all`, `cmd_summarize`, and `cmd_search`. Modify the four disk-scanning commands to skip pages whose status is `deleted`, while leaving `--file` (explicit lookup) and orphan pages untouched. Non-`deleted` status takes precedence when a page is referenced by multiple entries.

**Tech Stack:** Python 3, pytest, existing `scripts/utils.py` (`read_index_locked`), subprocess-based integration tests.

---

## File Structure

| File | Responsibility |
|------|---------------|
| `scripts/extract_frontmatter.py` | Add `_load_page_status_map()` helper and `_iter_visible_pages()` generator; modify `cmd_all`, `cmd_summarize`, `cmd_search`, `cmd_related` to filter deleted pages. `--file` remains unchanged. |
| `tests/test_scripts_integration.py` | Add 11 integration tests under `TestExtract` class verifying exclusion of deleted pages, inclusion of active/orphan pages, BFS behavior, precedence rules, and backward compatibility on missing/corrupt index. |

---

## Context for Agentic Workers

- **Project root:** `llm-wiki-design/`
- **Test runner:** `pytest` (run from `llm-wiki-design/` directory)
- **Existing test helper:** `run_script(name, *args, cwd=None, env=None)` in `tests/test_scripts_integration.py` runs `python scripts/<name> <args>` as subprocess.
- **work-index.json format:** `{'version': 2, 'files': {'rel_path': {'status': 'new'|'current'|'stale'|'deleted', 'knowledge_pages': [{'filename': 'page.md', 'heading': '# Title'}]}}}`
- **Utils function:** `utils.read_index_locked(path: Path) -> dict` reads JSON with shared file locking.
- **Current `TestExtract` class** (lines ~1268) has 2 tests. All new tests go inside this class.
- **`--file` command** (`cmd_file`) is **intentionally exempt** from filtering. Do not modify it.

---

### Task 1: Add `_load_page_status_map` helper

> **Note:** This task establishes the foundational helper. Its tests are backward-compatibility regression tests — they verify that missing/corrupt index does not break behavior. Because no filtering logic exists yet, these tests pass before and after implementation. This is intentional.

**Files:**
- Modify: `scripts/extract_frontmatter.py` (add helper function)
- Test: `tests/test_scripts_integration.py` (add backward-compatibility tests)

- [ ] **Step 1: Write the failing tests**

Add these tests to `tests/test_scripts_integration.py` inside the existing `TestExtract` class (after the last test):

```python
    def test_missing_index_falls_back(self, tmp_path):
        """Backward compatibility: missing work-index.json shows all pages."""
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'page.md').write_text('# Page\n')

        result = run_script('extract_frontmatter.py', '--summarize', str(kb))
        assert result.returncode == 0
        assert '## Page' in result.stdout

    def test_corrupted_index_falls_back(self, tmp_path):
        """Backward compatibility: corrupted work-index.json shows all pages."""
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text('not json {')
        (kb / 'page.md').write_text('# Page\n')

        result = run_script('extract_frontmatter.py', '--summarize', str(kb))
        assert result.returncode == 0
        assert '## Page' in result.stdout
```

- [ ] **Step 2: Run tests to verify they currently pass**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_missing_index_falls_back tests/test_scripts_integration.py::TestExtract::test_corrupted_index_falls_back -v
```

Expected: **PASS** (no filtering exists yet, so all pages show).

- [ ] **Step 3: Add `_load_page_status_map` and `_iter_visible_pages` helpers**

Insert the following functions after `load_page()` (after line 71) and before `cmd_file()`:

```python
def _load_page_status_map(kb_path: Path) -> dict[str, str]:
    """Load a mapping of knowledge page filename -> source file status.

    Returns empty dict on file-level errors (missing index, corrupt JSON,
    read timeout) for backward compatibility.
    """
    index_path = kb_path / 'work-index.json'
    if not index_path.exists():
        return {}

    try:
        index = utils.read_index_locked(index_path)
    except (json.JSONDecodeError, TimeoutError):
        return {}

    if not isinstance(index, dict):
        return {}

    page_status = {}
    for rel_path, entry in index.get('files', {}).items():
        if not isinstance(entry, dict):
            continue
        status = entry.get('status')
        if status is None:
            continue  # Skip entries without a status key
        pages = entry.get('knowledge_pages', []) or []
        if not isinstance(pages, list):
            continue
        for p in pages:
            if not isinstance(p, dict):
                continue
            filename = p.get('filename')
            if not isinstance(filename, str) or not filename:
                continue
            # Non-deleted status takes precedence
            if status == 'deleted' and filename in page_status:
                continue
            page_status[filename] = status
    return page_status


def _iter_visible_pages(kb_path: Path):
    """Yield loaded page dicts for all visible (non-deleted) .md files."""
    page_status = _load_page_status_map(kb_path)
    for md_file in sorted(kb_path.glob('*.md')):
        if md_file.name == 'index.md':
            continue
        if page_status.get(md_file.name) == 'deleted':
            continue
        result = load_page(kb_path, md_file.name)
        if result:
            yield result
```

- [ ] **Step 4: Run the tests again**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_missing_index_falls_back tests/test_scripts_integration.py::TestExtract::test_corrupted_index_falls_back -v
```

Expected: **PASS**

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design
git add scripts/extract_frontmatter.py tests/test_scripts_integration.py
git commit -m "feat: add _load_page_status_map helper for deleted page filtering"
```

---

### Task 2: Filter `--summarize` and `--all` commands

**Files:**
- Modify: `scripts/extract_frontmatter.py` (`cmd_summarize`, `cmd_all`)
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Write the failing tests**

Add these tests inside `TestExtract`:

```python
    def test_summarize_excludes_deleted_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'deleted.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'deleted', 'converted_path': None, 'knowledge_pages': [{'filename': 'deleted-page.md', 'heading': '# Deleted'}]},
            'active.txt': {'hash': 'b', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'b', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'active-page.md', 'heading': '# Active'}]},
        }}))
        (kb / 'deleted-page.md').write_text('# Deleted\n')
        (kb / 'active-page.md').write_text('# Active\n')

        result = run_script('extract_frontmatter.py', '--summarize', str(kb))
        assert result.returncode == 0
        assert '## Active' in result.stdout
        assert '## Deleted' not in result.stdout

    def test_all_excludes_deleted_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'deleted.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'deleted', 'converted_path': None, 'knowledge_pages': [{'filename': 'deleted-page.md', 'heading': '# Deleted'}]},
            'active.txt': {'hash': 'b', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'b', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'active-page.md', 'heading': '# Active'}]},
        }}))
        (kb / 'deleted-page.md').write_text('# Deleted\n')
        (kb / 'active-page.md').write_text('# Active\n')

        result = run_script('extract_frontmatter.py', '--all', str(kb))
        assert result.returncode == 0
        data = json.loads(result.stdout)
        filenames = [d['filename'] for d in data]
        assert 'active-page.md' in filenames
        assert 'deleted-page.md' not in filenames
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_summarize_excludes_deleted_pages tests/test_scripts_integration.py::TestExtract::test_all_excludes_deleted_pages -v
```

Expected: **FAIL** — deleted page still appears in output.

- [ ] **Step 3: Implement filtering in `cmd_summarize` and `cmd_all`**

Modify `cmd_all` in `scripts/extract_frontmatter.py`:

Replace:
```python
def cmd_all(knowledge_space: str):
    """Extract frontmatter from all knowledge pages (JSON output)."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    results = []

    for md_file in sorted(kb_path.glob('*.md')):
        if md_file.name == 'index.md':
            continue
        result = load_page(kb_path, md_file.name)
        if result:
            summary = {
                'filename': result['filename'],
                'heading': result['heading'],
                'frontmatter': result['frontmatter'],
                'word_count': result['word_count'],
                'has_frontmatter': result['has_frontmatter'],
            }
            results.append(summary)
```

With:
```python
def cmd_all(knowledge_space: str):
    """Extract frontmatter from all knowledge pages (JSON output)."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    results = []

    for result in _iter_visible_pages(kb_path):
        summary = {
            'filename': result['filename'],
            'heading': result['heading'],
            'frontmatter': result['frontmatter'],
            'word_count': result['word_count'],
            'has_frontmatter': result['has_frontmatter'],
        }
        results.append(summary)
```

Modify `cmd_summarize` in `scripts/extract_frontmatter.py`:

Replace:
```python
def cmd_summarize(knowledge_space: str):
    """Print a human-readable summary of all pages for progressive disclosure."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    pages = []

    for md_file in sorted(kb_path.glob('*.md')):
        if md_file.name == 'index.md':
            continue
        result = load_page(kb_path, md_file.name)
        if result:
            pages.append(result)
```

With:
```python
def cmd_summarize(knowledge_space: str):
    """Print a human-readable summary of all pages for progressive disclosure."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    pages = list(_iter_visible_pages(kb_path))
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_summarize_excludes_deleted_pages tests/test_scripts_integration.py::TestExtract::test_all_excludes_deleted_pages -v
```

Expected: **PASS**

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design
git add scripts/extract_frontmatter.py tests/test_scripts_integration.py
git commit -m "feat: filter deleted pages from --summarize and --all commands"
```

---

### Task 3: Filter `--search` command

**Files:**
- Modify: `scripts/extract_frontmatter.py` (`cmd_search`)
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Write the failing test**

Add this test inside `TestExtract`:

```python
    def test_search_excludes_deleted_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'deleted.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'deleted', 'converted_path': None, 'knowledge_pages': [{'filename': 'deleted-page.md', 'heading': '# Deleted'}]},
            'active.txt': {'hash': 'b', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'b', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'active-page.md', 'heading': '# Active'}]},
        }}))
        (kb / 'deleted-page.md').write_text('# Deleted\n')
        (kb / 'active-page.md').write_text('# Active\n')

        result = run_script('extract_frontmatter.py', '--search', 'Deleted', str(kb))
        assert result.returncode == 0
        assert 'No matches found' in result.stdout

        result = run_script('extract_frontmatter.py', '--search', 'Active', str(kb))
        assert result.returncode == 0
        assert 'Active' in result.stdout
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_search_excludes_deleted_pages -v
```

Expected: **FAIL** — search for "Deleted" returns a match.

- [ ] **Step 3: Implement filtering in `cmd_search`**

Modify `cmd_search` in `scripts/extract_frontmatter.py`:

Replace:
```python
def cmd_search(keyword: str, knowledge_space: str):
    """Search for keyword in headings, summaries, and tags."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    keyword = keyword.strip()
    if not keyword:
        print("ERROR: Search keyword cannot be empty.")
        return 1
    keyword_lower = keyword.lower()
    match_func = _make_search_matcher(keyword_lower)
    matches = []

    for md_file in sorted(kb_path.glob('*.md')):
        if md_file.name == 'index.md':
            continue
        result = load_page(kb_path, md_file.name)
        if not result:
            continue
```

With:
```python
def cmd_search(keyword: str, knowledge_space: str):
    """Search for keyword in headings, summaries, and tags."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    keyword = keyword.strip()
    if not keyword:
        print("ERROR: Search keyword cannot be empty.")
        return 1
    keyword_lower = keyword.lower()
    match_func = _make_search_matcher(keyword_lower)
    matches = []

    for result in _iter_visible_pages(kb_path):
```

- [ ] **Step 4: Run test to verify it passes**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_search_excludes_deleted_pages -v
```

Expected: **PASS**

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design
git add scripts/extract_frontmatter.py tests/test_scripts_integration.py
git commit -m "feat: filter deleted pages from --search command"
```

---

### Task 4: Filter `--related` command (BFS filtering)

**Files:**
- Modify: `scripts/extract_frontmatter.py` (`cmd_related`)
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Write the failing tests**

Add these tests inside `TestExtract`:

```python
    def test_related_bfs_excludes_deleted_pages(self, tmp_path):
        """BFS should not traverse to a deleted page via related links."""
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'active.txt': {'hash': 'b', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'b', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'a.md', 'heading': '# A'}]},
            'deleted.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'deleted', 'converted_path': None, 'knowledge_pages': [{'filename': 'b.md', 'heading': '# B'}]},
        }}))
        (kb / 'a.md').write_text('---\nrelated:\n  - b.md\n---\n\n# A\n')
        (kb / 'b.md').write_text('# B\n')

        result = run_script('extract_frontmatter.py', '--related', 'a.md', str(kb))
        assert result.returncode == 0
        assert 'A' in result.stdout
        assert 'B' not in result.stdout

    def test_related_seed_deleted_page_returns_not_found(self, tmp_path):
        """Starting BFS from a deleted page should return exit code 1."""
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'deleted.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'deleted', 'converted_path': None, 'knowledge_pages': [{'filename': 'b.md', 'heading': '# B'}]},
        }}))
        (kb / 'b.md').write_text('# B\n')

        result = run_script('extract_frontmatter.py', '--related', 'b.md', str(kb))
        assert result.returncode == 1
        assert 'No page found' in result.stdout

    def test_related_chain_through_deleted_excludes_transitive(self, tmp_path):
        """A -> B(deleted) -> C(active): C should not be reached."""
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'active-a.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'a.md', 'heading': '# A'}]},
            'deleted-b.txt': {'hash': 'b', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'b', 'status': 'deleted', 'converted_path': None, 'knowledge_pages': [{'filename': 'b.md', 'heading': '# B'}]},
            'active-c.txt': {'hash': 'c', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'c', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'c.md', 'heading': '# C'}]},
        }}))
        (kb / 'a.md').write_text('---\nrelated:\n  - b.md\n---\n\n# A\n')
        (kb / 'b.md').write_text('---\nrelated:\n  - c.md\n---\n\n# B\n')
        (kb / 'c.md').write_text('# C\n')

        result = run_script('extract_frontmatter.py', '--related', 'a.md', str(kb))
        assert result.returncode == 0
        assert 'A' in result.stdout
        assert 'B' not in result.stdout
        assert 'C' not in result.stdout
```

- [ ] **Step 2: Run tests to verify they fail**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_related_bfs_excludes_deleted_pages tests/test_scripts_integration.py::TestExtract::test_related_seed_deleted_page_returns_not_found tests/test_scripts_integration.py::TestExtract::test_related_chain_through_deleted_excludes_transitive -v
```

Expected: **FAIL** — deleted page and its transitive neighbors appear in output.

- [ ] **Step 3: Implement filtering in `cmd_related`**

Replace:
```python
def cmd_related(filename: str, knowledge_space: str):
    """Extract all related pages starting from a page (BFS, max depth 5)."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    visited = set()
    queue = [(filename, 0)]
    results = []

    while queue:
        current, depth = queue.pop(0)
        if current in visited or depth > 5:
            continue
        visited.add(current)

        result = load_page(kb_path, current)
        if not result:
            continue

        results.append({
            'filename': current,
            'heading': result['heading'],
            'summary': result['frontmatter'].get('summary', '') if result['frontmatter'] else '',
            'depth': depth,
        })

        fm = result['frontmatter']
        related = fm.get('related', []) if fm else []
        if isinstance(related, list):
            for r in related:
                if isinstance(r, str) and r not in visited:
                    queue.append((r, depth + 1))

    if not results:
        print(f"No page found: {filename}")
        return 1

    print(f"# Related Pages")
    print(f"\n> Starting from {filename}\n")

    for item in results:
        indent = '  ' * item['depth']
        print(f"{indent}{item['heading']} ({item['filename']})")
        if item['summary']:
            print(f"{indent}  {item['summary']}")

    return 0
```

With:
```python
def cmd_related(filename: str, knowledge_space: str):
    """Extract all related pages starting from a page (BFS, max depth 5)."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    page_status = _load_page_status_map(kb_path)

    # If seed page itself is deleted, treat as not found
    if page_status.get(filename) == 'deleted':
        print(f"No page found: {filename}")
        return 1

    visited = set()
    queue = [(filename, 0)]
    results = []

    while queue:
        current, depth = queue.pop(0)
        if current in visited or depth > 5:
            continue
        visited.add(current)

        result = load_page(kb_path, current)
        if not result:
            continue

        results.append({
            'filename': current,
            'heading': result['heading'],
            'summary': result['frontmatter'].get('summary', '') if result['frontmatter'] else '',
            'depth': depth,
        })

        fm = result['frontmatter']
        related = fm.get('related', []) if fm else []
        if isinstance(related, list):
            for r in related:
                if isinstance(r, str) and r not in visited:
                    # Skip deleted pages when following related links
                    if page_status.get(r) == 'deleted':
                        continue
                    queue.append((r, depth + 1))

    if not results:
        print(f"No page found: {filename}")
        return 1

    print(f"# Related Pages")
    print(f"\n> Starting from {filename}\n")

    for item in results:
        indent = '  ' * item['depth']
        print(f"{indent}{item['heading']} ({item['filename']})")
        if item['summary']:
            print(f"{indent}  {item['summary']}")

    return 0
```

- [ ] **Step 4: Run tests to verify they pass**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_related_bfs_excludes_deleted_pages tests/test_scripts_integration.py::TestExtract::test_related_seed_deleted_page_returns_not_found tests/test_scripts_integration.py::TestExtract::test_related_chain_through_deleted_excludes_transitive -v
```

Expected: **PASS**

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design
git add scripts/extract_frontmatter.py tests/test_scripts_integration.py
git commit -m "feat: filter deleted pages from --related BFS traversal"
```

---

### Task 5: Active and orphan page inclusion verification

> **Note:** This is a regression verification task, not a standalone TDD task. The filtering logic is already implemented in Tasks 1–4. These tests validate that the filtering does not accidentally hide active or orphan pages.

**Files:**
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Write the verification tests**

Add these tests inside `TestExtract`:

```python
    def _setup_kb_with_active_and_orphan(self, kb):
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'active.txt': {'hash': 'b', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'b', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'active-page.md', 'heading': '# Active'}]},
        }}))
        (kb / 'active-page.md').write_text('---\nsummary: active summary\ntags:\n  - active-tag\nrelated:\n  - orphan.md\n---\n\n# Active\n')
        (kb / 'orphan.md').write_text('---\nsummary: orphan summary\n---\n\n# Orphan\n')

    def test_summarize_includes_active_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--summarize', str(kb))
        assert result.returncode == 0
        assert '## Active' in result.stdout

    def test_all_includes_active_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--all', str(kb))
        assert result.returncode == 0
        data = json.loads(result.stdout)
        assert any(d['filename'] == 'active-page.md' for d in data)

    def test_search_includes_active_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--search', 'active-tag', str(kb))
        assert result.returncode == 0
        assert 'Active' in result.stdout

    def test_related_includes_active_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--related', 'active-page.md', str(kb))
        assert result.returncode == 0
        assert 'Active' in result.stdout
        assert 'Orphan' in result.stdout

    def test_summarize_includes_orphan_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--summarize', str(kb))
        assert result.returncode == 0
        assert '## Orphan' in result.stdout

    def test_search_includes_orphan_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--search', 'orphan', str(kb))
        assert result.returncode == 0
        assert 'Orphan' in result.stdout

    def test_all_includes_orphan_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--all', str(kb))
        assert result.returncode == 0
        data = json.loads(result.stdout)
        assert any(d['filename'] == 'orphan.md' for d in data)

    def test_related_includes_orphan_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        self._setup_kb_with_active_and_orphan(kb)
        result = run_script('extract_frontmatter.py', '--related', 'orphan.md', str(kb))
        assert result.returncode == 0
        assert 'Orphan' in result.stdout
```

- [ ] **Step 2: Run tests to verify they pass**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract -k 'includes_active or includes_orphan' -v
```

Expected: **PASS** (orphan pages have no status mapping, so they bypass the filter).

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design
git add tests/test_scripts_integration.py
git commit -m "test: verify active and orphan pages remain included"
```

---

### Task 6: Non-deleted precedence verification

> **Note:** This is a regression verification task. The precedence logic is already implemented in Task 1. This test validates that when multiple source entries reference the same knowledge page, a non-`deleted` status wins over `deleted`.

**Files:**
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Write the verification test**

Add this test inside `TestExtract`:

```python
    def test_status_map_non_deleted_precedence(self, tmp_path):
        """When two source entries reference the same knowledge page, one deleted and one current,
        the non-deleted status wins and the page is still shown."""
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'deleted.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'deleted', 'converted_path': None, 'knowledge_pages': [{'filename': 'shared-page.md', 'heading': '# Shared'}]},
            'current.txt': {'hash': 'b', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'b', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'shared-page.md', 'heading': '# Shared'}]},
        }}))
        (kb / 'shared-page.md').write_text('# Shared\n')

        result = run_script('extract_frontmatter.py', '--summarize', str(kb))
        assert result.returncode == 0
        assert '## Shared' in result.stdout

        result = run_script('extract_frontmatter.py', '--all', str(kb))
        assert result.returncode == 0
        data = json.loads(result.stdout)
        assert any(d['filename'] == 'shared-page.md' for d in data)
```

- [ ] **Step 2: Run test to verify it passes**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract::test_status_map_non_deleted_precedence -v
```

Expected: **PASS** (already handled by `_load_page_status_map` logic).

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design
git add tests/test_scripts_integration.py
git commit -m "test: verify non-deleted status takes precedence over deleted"
```

---

### Task 7: Final verification

**Files:**
- All modified files

- [ ] **Step 1: Run full test suite**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestExtract -v
```

Expected: All **PASS** (19 tests total: 2 existing + 17 new).

- [ ] **Step 2: Run entire project test suite**

```bash
cd llm-wiki-design
pytest -v
```

Expected: All **PASS**.

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design
git add -A
git commit -m "feat: exclude knowledge pages from deleted source files in extract_frontmatter queries"
```

---

## Self-Review Checklist

**1. Spec coverage:**
- ✅ `_load_page_status_map()` helper with entry-level error handling — Task 1
- ✅ `--summarize` filtering — Task 2
- ✅ `--all` filtering — Task 2
- ✅ `--search` filtering — Task 3
- ✅ `--related` filtering (BFS + seed check) — Task 4
- ✅ `--file` exemption (intentionally untouched) — Noted in file structure
- ✅ Orphan pages left untouched — Task 5
- ✅ Non-`deleted` precedence — Task 6
- ✅ Backward compatibility (missing/corrupt index) — Task 1
- ✅ All 11 spec test scenarios covered by 17 concrete test methods — Tasks 1–6

**2. Placeholder scan:** No TBD, TODO, "implement later", "add appropriate", or "similar to Task N" found. All steps contain exact code and commands.

**3. Type consistency:**
- `_load_page_status_map(kb_path: Path) -> dict[str, str]` consistent throughout.
- `page_status.get(md_file.name) == 'deleted'` pattern used consistently.
- `cmd_related` signature unchanged.

---

## Execution Handoff

**Plan complete and saved to `docs/superpowers/plans/2026-05-31-deleted-pages-index-consistency.md`. Two execution options:**

**1. Subagent-Driven (recommended)** - I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** - Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?**
