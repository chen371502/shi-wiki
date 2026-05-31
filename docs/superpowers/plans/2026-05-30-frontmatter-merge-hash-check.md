# Frontmatter Merge + Hash Check Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add field-level frontmatter preservation on re-ingest (protect user edits) and real-time source hash validation on `--complete` (detect stale content).

**Architecture:** Feature 2 (hash check) runs inside `mark_complete()` before staging move — fail-fast if source was modified since last scan. Feature 1 (frontmatter merge) runs after `move_staging_to_kb()` — reads the latest archive page, merges `summary`/`tags`/`related` into the new page via a new `utils.merge_preserved_frontmatter()` helper. Both features are independent; Feature 2 runs first so hash mismatch exits before any merge attempt.

**Tech Stack:** Python 3, pytest, PyYAML (already used by `extract_frontmatter`), subprocess-based integration tests.

---

## File Structure

| File | Responsibility |
|------|---------------|
| `llm-wiki-design/scripts/utils.py` | Add `merge_preserved_frontmatter()` helper; reconstructs merged frontmatter with YAML dump + `atomic_write_text` |
| `llm-wiki-design/scripts/ingest_helper.py` | Add hash check before staging move; add `_merge_from_archive()` helper and call it after `move_staging_to_kb()` |
| `llm-wiki-design/tests/test_utils.py` | Unit tests for `merge_preserved_frontmatter()` covering all 11 merge rules from spec §4.1 |
| `llm-wiki-design/tests/test_scripts_integration.py` | Integration tests for hash check (match/mismatch/missing-source/empty-hash) and end-to-end re-ingest frontmatter preservation |

---

## Task 1: Feature 2 — Write failing hash-check integration test

**Files:**
- Modify: `llm-wiki-design/tests/test_scripts_integration.py`
- Test: same file

Add these four test methods to the `TestIngest` class (append after existing methods):

```python
    def test_complete_hash_mismatch_exits(self, tmp_path):
        """Feature 2: source modified after scan should abort complete."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Modify source AFTER scan
        (work / 'doc.txt').write_text('hello modified')

        # Set up WIKI_PATH/work_space that mark_complete reads
        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        (kb / 'page.md').write_text('# Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb), env=env)
        assert result.returncode == 1
        assert 'has been modified since last scan' in result.stdout

    def test_complete_hash_match_ok(self, tmp_path):
        """Feature 2: matching hash should allow normal completion."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        (kb / 'page.md').write_text('# Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb), env=env)
        assert result.returncode == 0

    def test_complete_hash_empty_entry_skips(self, tmp_path):
        """Feature 2: empty hash in index entry should skip check."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello modified')

        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': '', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'new', 'converted_path': None, 'knowledge_pages': []}
        }}))
        (kb / 'page.md').write_text('# Page\n')

        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb), env=env)
        assert result.returncode == 0

    def test_complete_hash_source_missing_skips(self, tmp_path):
        """Feature 2: missing source file should skip hash check and complete."""
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a'*64, 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'new', 'converted_path': None, 'knowledge_pages': []}
        }}))
        (kb / 'page.md').write_text('# Page\n')

        # Set WIKI_PATH to a controlled directory that does NOT contain work_space/doc.txt
        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb), env=env)
        assert result.returncode == 0
```

- [ ] **Step 1: Add the four test methods above to `TestIngest` in `test_scripts_integration.py`**

- [ ] **Step 2: Run the failing test**

Run: `cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestIngest::test_complete_hash_mismatch_exits -v`

Expected: **FAIL** — `AssertionError: assert 0 == 1` because hash check is not yet implemented, so complete returns 0 instead of 1.

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design && git add tests/test_scripts_integration.py && git commit -m "test: add failing hash-check integration tests"
```

---

## Task 2: Feature 2 — Implement hash check in `mark_complete()`

**Files:**
- Modify: `llm-wiki-design/scripts/ingest_helper.py:331-333`

Insert the hash validation block immediately after the page-validation `for` loop and before the `# Move staging files to root` comment.

- [ ] **Step 1: Apply the edit**

Replace this exact block in `ingest_helper.py`:

```python
                    print(f"ERROR: Knowledge page frontmatter parse error: {p['filename']} ({fm_error})")
                    return 1

            # Move staging files to root (staging mode)
```

With:

```python
                    print(f"ERROR: Knowledge page frontmatter parse error: {p['filename']} ({fm_error})")
                    return 1

            # Feature 2: real-time hash validation
            work_path = Path(os.environ.get('WIKI_PATH', str(Path.home() / 'wiki'))) / 'work_space'
            src = work_path / rel_path
            if src.exists():
                stored_hash = entry.get('hash', '') or ''
                if stored_hash:
                    try:
                        current_hash = utils.compute_hash_stable(src)
                        if current_hash != stored_hash:
                            print(f"ERROR: Source file {rel_path} has been modified since last scan.")
                            print("       Current hash differs from work-index. Run scan.py first.")
                            return 1
                    except OSError as e:
                        print(f"  ⚠ Warning: could not compute hash for {rel_path}: {e}")

            # Move staging files to root (staging mode)
```

- [ ] **Step 2: Run the hash-check tests**

Run: `cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestIngest::test_complete_hash_mismatch_exits tests/test_scripts_integration.py::TestIngest::test_complete_hash_match_ok tests/test_scripts_integration.py::TestIngest::test_complete_hash_empty_entry_skips tests/test_scripts_integration.py::TestIngest::test_complete_hash_source_missing_skips -v`

Expected: **PASS** — all four tests pass.

- [ ] **Step 3: Run the full test suite to confirm no regressions**

Run: `cd llm-wiki-design && pytest tests/ -v`

Expected: All existing tests still pass.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design && git add scripts/ingest_helper.py && git commit -m "feat: add real-time source hash check in mark_complete"
```

---

## Task 3: Feature 1 — Write failing unit tests for `merge_preserved_frontmatter()`

**Files:**
- Modify: `llm-wiki-design/tests/test_utils.py`
- Test: same file

Append this test class to `test_utils.py` (after the last existing class):

```python
class TestMergePreservedFrontmatter:
    def test_preserves_summary(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\nsummary: old summary\n---\n\n# Old\n')
        new.write_text('---\nsummary: new summary\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is True
        fm, body, _ = utils.extract_frontmatter(new.read_text())
        assert fm['summary'] == 'old summary'
        assert body == '# New'

    def test_preserves_tags(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\ntags:\n  - a\n  - b\n---\n\n# Old\n')
        new.write_text('---\ntags:\n  - c\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is True
        fm, _, _ = utils.extract_frontmatter(new.read_text())
        assert fm['tags'] == ['a', 'b']

    def test_preserves_related(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\nrelated:\n  - a.md\n  - b.md\n---\n\n# Old\n')
        new.write_text('---\nrelated:\n  - c.md\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is True
        fm, _, _ = utils.extract_frontmatter(new.read_text())
        assert fm['related'] == ['a.md', 'b.md']

    def test_no_old_frontmatter_skips(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('# Old\n')
        new.write_text('---\nsummary: new\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is False
        fm, _, _ = utils.extract_frontmatter(new.read_text())
        assert fm['summary'] == 'new'

    def test_old_missing_field_uses_new(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\n---\n\n# Old\n')
        new.write_text('---\nsummary: new summary\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is False
        fm, _, _ = utils.extract_frontmatter(new.read_text())
        assert fm['summary'] == 'new summary'

    def test_old_empty_string_preserved(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\nsummary: ""\n---\n\n# Old\n')
        new.write_text('---\nsummary: new summary\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is True
        fm, _, _ = utils.extract_frontmatter(new.read_text())
        assert fm['summary'] == ''

    def test_new_missing_field_appends_old(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\nsummary: old summary\ntags:\n  - a\n---\n\n# Old\n')
        new.write_text('---\nsummary: new summary\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is True
        fm, _, _ = utils.extract_frontmatter(new.read_text())
        assert fm['summary'] == 'old summary'
        assert fm['tags'] == ['a']

    def test_old_parse_error_warns_and_skips(self, tmp_path, capsys):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\n[bad yaml\n---\n\n# Old\n')
        new.write_text('---\nsummary: new\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is False
        captured = capsys.readouterr()
        assert 'could not parse old page frontmatter' in captured.out

    def test_new_no_frontmatter_skips(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\nsummary: old\n---\n\n# Old\n')
        new.write_text('# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is False
        assert new.read_text() == '# New\n'

    def test_same_value_no_write(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'new.md'
        old.write_text('---\nsummary: same\n---\n\n# Old\n')
        new.write_text('---\nsummary: same\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is False

    def test_missing_old_file_returns_false(self, tmp_path):
        old = tmp_path / 'nonexistent.md'
        new = tmp_path / 'new.md'
        new.write_text('---\nsummary: new\n---\n\n# New\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is False

    def test_missing_new_file_returns_false(self, tmp_path):
        old = tmp_path / 'old.md'
        new = tmp_path / 'nonexistent.md'
        old.write_text('---\nsummary: old\n---\n\n# Old\n')
        result = utils.merge_preserved_frontmatter(old, new)
        assert result is False
```

- [ ] **Step 1: Append the test class above to `test_utils.py`**

- [ ] **Step 2: Run the failing tests**

Run: `cd llm-wiki-design && pytest tests/test_utils.py::TestMergePreservedFrontmatter -v`

Expected: **FAIL** — `AttributeError: module 'utils' has no attribute 'merge_preserved_frontmatter'`

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design && git add tests/test_utils.py && git commit -m "test: add failing merge_preserved_frontmatter unit tests"
```

---

## Task 4: Feature 1 — Implement `merge_preserved_frontmatter()` in `utils.py`

**Files:**
- Modify: `llm-wiki-design/scripts/utils.py`
- Test: `llm-wiki-design/tests/test_utils.py`

Add the new function at the end of `utils.py`, immediately after `atomic_write_text()` (after line 686).

- [ ] **Step 1: Append the function to `utils.py`**

Insert this block at the very end of `utils.py`:

```python

def merge_preserved_frontmatter(
    old_path: Path,
    new_path: Path,
    preserved_fields: list[str] = None
) -> bool:
    """Merge specified frontmatter fields from old page into new page.

    Returns True if merge was performed, False if skipped.
    Skipped when: old file missing, old parse error, new file missing.
    """
    if preserved_fields is None:
        preserved_fields = ['summary', 'tags', 'related']

    if not old_path.exists():
        return False
    if not new_path.exists():
        return False

    try:
        old_content = old_path.read_text(encoding='utf-8')
    except (OSError, UnicodeDecodeError):
        return False

    old_fm, old_body, old_err = extract_frontmatter(old_content)
    if old_err:
        print(f"  ⚠ Warning: could not parse old page frontmatter: {old_path.name}")
        return False
    if old_fm is None:
        return False

    try:
        new_content = new_path.read_text(encoding='utf-8')
    except (OSError, UnicodeDecodeError):
        return False

    new_fm, new_body, new_err = extract_frontmatter(new_content)
    if new_err:
        return False
    if new_fm is None:
        return False

    merged = False
    for field in preserved_fields:
        if field in old_fm:
            if field not in new_fm or old_fm[field] != new_fm.get(field):
                new_fm[field] = old_fm[field]
                merged = True

    if not merged:
        return False

    try:
        import yaml
        fm_yaml = yaml.dump(
            new_fm,
            allow_unicode=True,
            sort_keys=False,
            default_flow_style=False,
        ).rstrip()
        merged_content = f'---\n{fm_yaml}\n---\n\n{new_body}'
        atomic_write_text(new_path, merged_content)
        return True
    except Exception as e:
        print(f"  ⚠ Warning: frontmatter merge failed for {old_path.name}: {e}")
        return False
```

- [ ] **Step 2: Run the unit tests**

Run: `cd llm-wiki-design && pytest tests/test_utils.py::TestMergePreservedFrontmatter -v`

Expected: **PASS** — all 12 tests pass.

- [ ] **Step 3: Run full test suite to confirm no regressions**

Run: `cd llm-wiki-design && pytest tests/ -v`

Expected: All existing tests still pass.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design && git add scripts/utils.py && git commit -m "feat: add merge_preserved_frontmatter helper"
```

---

## Task 5: Feature 1 — Write failing integration tests for frontmatter merge

**Files:**
- Modify: `llm-wiki-design/tests/test_scripts_integration.py`
- Test: same file

Add these six test methods to the `TestIngest` class (append after the hash-check tests from Task 1):

```python
    def test_reingest_preserves_summary(self, tmp_path):
        """Feature 1: re-ingest should preserve user-edited summary."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Set up WIKI_PATH/work_space for hash check hermeticity
        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        # Fake an ingested state with old page that has user-edited summary
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'page.md', 'heading': '# Old'}]
        (kb / 'page.md').write_text('---\nsummary: User edited summary\n---\n\n# Old\n')
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Delete old pages to initiate re-ingest
        result = run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))
        assert result.returncode == 0

        # Simulate Agent writing new page to staging (same filename as old)
        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'page.md').write_text('---\nsummary: Agent generated summary\n---\n\n# New Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        # Complete should merge frontmatter
        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# New Page"}]', str(kb), env=env)
        assert result.returncode == 0

        # Verify old summary is preserved, body is new
        content = (kb / 'page.md').read_text()
        fm, body, _ = utils.extract_frontmatter(content)
        assert fm['summary'] == 'User edited summary'
        assert '# New Page' in body

    def test_reingest_preserves_tags(self, tmp_path):
        """Feature 1: re-ingest should preserve user-edited tags."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'page.md', 'heading': '# Old'}]
        (kb / 'page.md').write_text('---\ntags:\n  - user-tag\n---\n\n# Old\n')
        (kb / 'work-index.json').write_text(json.dumps(index))

        run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))

        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'page.md').write_text('---\ntags:\n  - agent-tag\n---\n\n# New Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# New Page"}]', str(kb), env=env)
        assert result.returncode == 0

        content = (kb / 'page.md').read_text()
        fm, _, _ = utils.extract_frontmatter(content)
        assert fm['tags'] == ['user-tag']

    def test_reingest_no_old_frontmatter_no_merge(self, tmp_path):
        """Feature 1: if old page has no frontmatter, don't merge."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'page.md', 'heading': '# Old'}]
        (kb / 'page.md').write_text('# Old\nno frontmatter')
        (kb / 'work-index.json').write_text(json.dumps(index))

        run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))

        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'page.md').write_text('---\nsummary: new\n---\n\n# New Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# New Page"}]', str(kb), env=env)
        assert result.returncode == 0

        content = (kb / 'page.md').read_text()
        fm, _, _ = utils.extract_frontmatter(content)
        assert fm['summary'] == 'new'

    def test_reingest_hash_check_then_merge(self, tmp_path):
        """Feature 2 + 1: hash match then frontmatter merge."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Set up matching source in work_space for hash check
        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        # Fake ingested state with user-edited frontmatter
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'page.md', 'heading': '# Old'}]
        (kb / 'page.md').write_text('---\nsummary: user summary\n---\n\n# Old\n')
        (kb / 'work-index.json').write_text(json.dumps(index))

        run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))

        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'page.md').write_text('---\nsummary: agent summary\n---\n\n# New Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# New Page"}]', str(kb), env=env)
        assert result.returncode == 0

        content = (kb / 'page.md').read_text()
        fm, _, _ = utils.extract_frontmatter(content)
        assert fm['summary'] == 'user summary'

    def test_reingest_agent_changed_filename_skips_merge(self, tmp_path):
        """Feature 1: if Agent changed filename, archive lookup misses and merge is skipped."""
        import shutil
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'old-page.md', 'heading': '# Old'}]
        (kb / 'old-page.md').write_text('---\nsummary: user summary\n---\n\n# Old\n')
        (kb / 'work-index.json').write_text(json.dumps(index))

        run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))

        # Agent writes a page with a DIFFERENT filename
        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'new-page.md').write_text('---\nsummary: agent summary\n---\n\n# New Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"new-page.md","heading":"# New Page"}]', str(kb), env=env)
        assert result.returncode == 0

        # Merge should be skipped because archive has old-page.md, not new-page.md
        content = (kb / 'new-page.md').read_text()
        fm, _, _ = utils.extract_frontmatter(content)
        assert fm['summary'] == 'agent summary'

    def test_reingest_archive_expired_skips_merge(self, tmp_path):
        """Feature 1: if archive was cleaned up, merge is skipped gracefully."""
        import shutil
        from datetime import datetime, timedelta
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        wiki_root = tmp_path / 'wiki'
        wiki_root.mkdir()
        work_space = wiki_root / 'work_space'
        work_space.mkdir()
        shutil.copy(str(work / 'doc.txt'), str(work_space / 'doc.txt'))

        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'page.md', 'heading': '# Old'}]
        (kb / 'page.md').write_text('---\nsummary: user summary\n---\n\n# Old\n')
        (kb / 'work-index.json').write_text(json.dumps(index))

        run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))

        # Expire and clean up the archive before complete
        archive_dir = kb / '.archive' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        for ts_dir in archive_dir.iterdir():
            if ts_dir.is_dir():
                (ts_dir / '.retention').write_text((datetime.now() - timedelta(days=8)).isoformat())
        utils.gc_expired_archives(kb)

        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'page.md').write_text('---\nsummary: agent summary\n---\n\n# New Page\n')

        env = os.environ.copy()
        env['WIKI_PATH'] = str(wiki_root)

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# New Page"}]', str(kb), env=env)
        assert result.returncode == 0

        # Merge skipped because archive is gone
        content = (kb / 'page.md').read_text()
        fm, _, _ = utils.extract_frontmatter(content)
        assert fm['summary'] == 'agent summary'
```

- [ ] **Step 1: Append the six test methods above to `TestIngest` in `test_scripts_integration.py`**

- [ ] **Step 2: Run the failing integration test**

Run: `cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestIngest::test_reingest_preserves_summary -v`

Expected: **FAIL** — `AssertionError: assert fm['summary'] == 'User edited summary'` because frontmatter merge is not yet wired into `mark_complete()`.

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design && git add tests/test_scripts_integration.py && git commit -m "test: add failing frontmatter-merge integration tests"
```

---

## Task 6: Feature 1 — Wire frontmatter merge into `mark_complete()`

**Files:**
- Modify: `llm-wiki-design/scripts/ingest_helper.py`

Two edits needed:
1. Add `_merge_from_archive()` helper function before `mark_complete()`
2. Call it inside `mark_complete()` after `move_staging_to_kb()`

- [ ] **Step 1: Add `_merge_from_archive()` helper**

Insert this function immediately before `mark_complete()` in `ingest_helper.py` (before line 236).

Replace this line:

```python
def mark_complete(rel_path: str, pages_json: str, knowledge_space: str):
```

With:

```python
def _merge_from_archive(kb_path: Path, rel_path: str, filename: str) -> bool:
    """Merge preserved frontmatter from the latest archive into the knowledge page."""
    archive_dir = kb_path / '.archive' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]
    latest_ts = utils.get_latest_archive_subdir(archive_dir)
    if not latest_ts:
        return False
    old_path = latest_ts / filename
    new_path = kb_path / filename
    return utils.merge_preserved_frontmatter(old_path, new_path)


def mark_complete(rel_path: str, pages_json: str, knowledge_space: str):
```

- [ ] **Step 2: Call `_merge_from_archive()` after `move_staging_to_kb()`**

In `mark_complete()`, inside the `if use_staging:` block, insert the merge call after `move_staging_to_kb()` and before the staging cleanup.

Replace this block:

```python
                except (FileNotFoundError, ValueError) as e:
                    print(f"ERROR: {e}")
                    return 1
                # Clean up empty staging directory
                if staging_dir.exists() and not any(staging_dir.iterdir()):
```

With:

```python
                except (FileNotFoundError, ValueError) as e:
                    print(f"ERROR: {e}")
                    return 1

                # Feature 1: merge preserved frontmatter from archive
                for p in pages:
                    _merge_from_archive(kb_path, rel_path, p['filename'])

                # Clean up empty staging directory
                if staging_dir.exists() and not any(staging_dir.iterdir()):
```

- [ ] **Step 3: Run the frontmatter-merge integration tests**

Run: `cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestIngest::test_reingest_preserves_summary tests/test_scripts_integration.py::TestIngest::test_reingest_preserves_tags tests/test_scripts_integration.py::TestIngest::test_reingest_no_old_frontmatter_no_merge tests/test_scripts_integration.py::TestIngest::test_reingest_hash_check_then_merge tests/test_scripts_integration.py::TestIngest::test_reingest_agent_changed_filename_skips_merge tests/test_scripts_integration.py::TestIngest::test_reingest_archive_expired_skips_merge -v`

Expected: **PASS** — all six tests pass.

- [ ] **Step 4: Run full test suite to confirm no regressions**

Run: `cd llm-wiki-design && pytest tests/ -v`

Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design && git add scripts/ingest_helper.py && git commit -m "feat: wire frontmatter merge from archive into mark_complete"
```

---

## Self-Review Checklist

### 1. Spec coverage

| Spec Requirement | Task |
|------------------|------|
| Feature 2: hash check before staging move | Task 2 |
| Feature 2: strict exit on mismatch (return 1) | Task 2 + `test_complete_hash_mismatch_exits` |
| Feature 2: skip if source missing | `test_complete_hash_source_missing_skips` + code check `if src.exists()` |
| Feature 2: skip if entry hash empty/None | `test_complete_hash_empty_entry_skips` + code check `if stored_hash` |
| Feature 2: skip + warn on OSError | code has `except OSError` with warning print |
| Feature 1: merge `summary`/`tags`/`related` | Task 4 + Task 6 |
| Feature 1: skip if old no frontmatter | `test_no_old_frontmatter_skips` |
| Feature 1: skip if old field missing | `test_old_missing_field_uses_new` |
| Feature 1: preserve empty string | `test_old_empty_string_preserved` |
| Feature 1: append old value if new missing field | `test_new_missing_field_appends_old` |
| Feature 1: skip on old parse error + warn | `test_old_parse_error_warns_and_skips` |
| Feature 1: skip if new no frontmatter | `test_new_no_frontmatter_skips` |
| Feature 1: skip if archive missing / expired | `test_reingest_archive_expired_skips_merge` + `_merge_from_archive` returns False |
| Feature 1: skip if Agent changed filename | `test_reingest_agent_changed_filename_skips_merge` |
| Feature 1: use `atomic_write_text` | Task 4 implementation uses `atomic_write_text` |
| Feature 1 + 2 ordering: hash check first | Feature 2 code is before Feature 1 code in `mark_complete()` |
| Backward compat: first ingest (no archive) | archive lookup returns None, merge skipped silently |
| Backward compat: no CLI changes | No new CLI arguments or flags |

### 2. Placeholder scan

- No "TBD", "TODO", "implement later", "fill in details" found.
- No "Add appropriate error handling" without code.
- No "Write tests for the above" without test code.
- No "Similar to Task N" shortcuts.
- Every step shows exact code, exact commands, exact expected output.

### 3. Type consistency

- `merge_preserved_frontmatter(old_path: Path, new_path: Path, preserved_fields: list[str] = None) -> bool` is consistent across Task 3 tests and Task 4 implementation.
- `_merge_from_archive(kb_path: Path, rel_path: str, filename: str) -> bool` matches its call site in Task 6.
- `entry.get('hash', '') or ''` pattern is consistent.
- `hashlib.sha256(rel_path.encode()).hexdigest()[:16]` archive path calculation matches existing code in `archive_page()`, `cleanup_archive()`, etc.

---

## Execution Handoff

**Plan complete and saved to `docs/superpowers/plans/2026-05-30-frontmatter-merge-hash-check.md`.**

**Two execution options:**

**1. Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration.

**2. Inline Execution** — Execute tasks in this session using executing-plans, batch execution with checkpoints for review.

**Which approach?**
