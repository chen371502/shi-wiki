# Index Recovery & YAML Type Safety Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement `--recover-index` command to rebuild work-index.json from existing knowledge pages, and add frontmatter field type coercion to prevent AttributeError crashes on malformed YAML.

**Architecture:** Two independent fixes: (1) scan knowledge_space/*.md, extract source frontmatter, reconstruct index mappings with hash-based status derivation; (2) add centralized `coerce_frontmatter_field()` utility and update all consumers in extract_frontmatter.py, ingest_helper.py, and utils.py.

**Tech Stack:** Python 3.10+, PyYAML, pathlib, fcntl (file locking), pytest

---

## File Structure

| File | Responsibility |
|------|---------------|
| `scripts/utils.py` | Add `coerce_frontmatter_field()`, update `merge_preserved_frontmatter()` |
| `scripts/extract_frontmatter.py` | Update all `fm.get()` calls to use coercion |
| `scripts/ingest_helper.py` | Add `recover_index()`, `--recover-index` CLI, update `_extract_summary_from_page()`, `lint_knowledge_space()` |
| `scripts/scan.py` | Remove `knowledge_pages = []` in three `status='new'` branches |
| `tests/test_utils.py` | Unit tests for `coerce_frontmatter_field()` |
| `tests/test_scripts_integration.py` | Integration tests for `--recover-index` and scan compatibility |

---

## Task 1: Add `coerce_frontmatter_field()` to `utils.py`

**Files:**
- Create: none
- Modify: `scripts/utils.py`
- Test: `tests/test_utils.py`

- [ ] **Step 1: Write the failing test**

Add to `tests/test_utils.py`:

```python
def test_coerce_frontmatter_field_str():
    assert utils.coerce_frontmatter_field({'summary': 'hello'}, 'summary', str, '') == 'hello'

def test_coerce_frontmatter_field_str_truncation():
    assert utils.coerce_frontmatter_field({'summary': 'a' * 1000}, 'summary', str, '') == 'a' * 500

def test_coerce_frontmatter_field_str_dict():
    result = utils.coerce_frontmatter_field({'summary': {'key': 'val'}}, 'summary', str, '')
    assert result == "{'key': 'val'}"
    assert len(result) <= 500

def test_coerce_frontmatter_field_list_tags():
    assert utils.coerce_frontmatter_field({'tags': ['a', 'b']}, 'tags', list, []) == ['a', 'b']

def test_coerce_frontmatter_field_list_tags_mixed():
    assert utils.coerce_frontmatter_field({'tags': ['a', 42, None]}, 'tags', list, []) == ['a', '42']

def test_coerce_frontmatter_field_list_related_filter():
    assert utils.coerce_frontmatter_field(
        {'related': ['page.md', 42, None]}, 'related', list, [], filter_strings=True
    ) == ['page.md']

def test_coerce_frontmatter_field_non_dict():
    assert utils.coerce_frontmatter_field(None, 'summary', str, '') == ''
    assert utils.coerce_frontmatter_field([], 'tags', list, []) == []

def test_coerce_frontmatter_field_missing():
    assert utils.coerce_frontmatter_field({}, 'summary', str, '') == ''
    assert utils.coerce_frontmatter_field({}, 'tags', list, []) == []

def test_coerce_frontmatter_field_none_value():
    assert utils.coerce_frontmatter_field({'summary': None}, 'summary', str, '') == ''

def test_coerce_frontmatter_field_empty_string_tags():
    assert utils.coerce_frontmatter_field({'tags': ''}, 'tags', list, []) == []

def test_coerce_frontmatter_field_all_none_list():
    assert utils.coerce_frontmatter_field({'tags': [None, None]}, 'tags', list, []) == []
    assert utils.coerce_frontmatter_field(
        {'related': [None, None]}, 'related', list, [], filter_strings=True
    ) == []

def test_coerce_frontmatter_field_bool_summary():
    assert utils.coerce_frontmatter_field({'summary': True}, 'summary', str, '') == 'True'

def test_coerce_frontmatter_field_float_summary():
    assert utils.coerce_frontmatter_field({'summary': 3.14}, 'summary', str, '') == '3.14'

def test_coerce_frontmatter_field_str_tags():
    assert utils.coerce_frontmatter_field({'tags': 'python'}, 'tags', list, []) == ['python']
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/test_utils.py::test_coerce_frontmatter_field_str -v`
Expected: FAIL with "function not defined"

- [ ] **Step 3: Write minimal implementation**

Add to `scripts/utils.py` (after `merge_preserved_frontmatter` or at end):

```python
def coerce_frontmatter_field(fm, field, expected_type, default=None, filter_strings=False):
    """Safely extract and coerce a frontmatter field to the expected type.

    Returns `default` if the field is missing or cannot be coerced.
    For `list` type:
      - By default, filters out None and casts remaining items to strings.
      - If `filter_strings=True`, filters to `isinstance(item, str)` only.
    For `str` type, truncates to 500 characters.
    """
    if not isinstance(fm, dict):
        return default
    value = fm.get(field, default)
    if value is None:
        return default

    if expected_type is str:
        if isinstance(value, str):
            return value[:500]
        result = str(value)
        return result[:500]

    if expected_type is list:
        if isinstance(value, list):
            if filter_strings:
                return [item for item in value if isinstance(item, str) and item.strip()]
            return [str(item) for item in value if item is not None and str(item).strip()]
        if isinstance(value, str):
            if value.strip():
                return [value]
            return []
        return default

    return default
```

- [ ] **Step 4: Run tests to verify they pass**

Run: `pytest tests/test_utils.py -k coerce_frontmatter_field -v`
Expected: PASS (11 tests)

- [ ] **Step 5: Commit**

```bash
git add tests/test_utils.py scripts/utils.py
git commit -m "feat(utils): add coerce_frontmatter_field with type coercion and truncation"
```

---

## Task 2: Update `extract_frontmatter.py` consumers

**Files:**
- Modify: `scripts/extract_frontmatter.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Write failing test for dict summary crash**

Add to `tests/test_scripts_integration.py`:

```python
def test_search_dict_summary_no_crash(tmp_path):
    """A dict-valued summary should not crash --search."""
    kb = tmp_path / 'kb'
    kb.mkdir()
    page = kb / 'bad-summary.md'
    page.write_text("---\nsummary:\n  key: value\n---\n\n# Heading\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/extract_frontmatter.py', '--search', 'heading', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    assert 'Heading' in result.stdout
```

Run: `pytest tests/test_scripts_integration.py::test_search_dict_summary_no_crash -v`
Expected: FAIL (AttributeError)

- [ ] **Step 2: Update `cmd_summarize()`**

In `scripts/extract_frontmatter.py`, lines 185-189:

```python
# Before:
if fm and not fm.get('_parse_error'):
    summary_text = fm.get('summary', '')
    tags = fm.get('tags', [])
elif fm.get('_parse_error'):
    summary_text = f"[YAML parse error: {fm['_parse_error']}]"

# After:
if fm and not fm.get('_parse_error'):
    summary_text = utils.coerce_frontmatter_field(fm, 'summary', str, default='')
    tags = utils.coerce_frontmatter_field(fm, 'tags', list, default=[])
elif fm.get('_parse_error'):
    summary_text = f"[YAML parse error: {fm['_parse_error']}]"
```

- [ ] **Step 3: Update `cmd_search()`**

In `scripts/extract_frontmatter.py`:

```python
# Line 236-237 (summary search):
# Before:
summary = fm.get('summary', '').lower()
# After:
summary = utils.coerce_frontmatter_field(fm, 'summary', str, default='').lower()

# Line 241-242 (tags search):
# Before:
tags = [t.lower() for t in fm.get('tags', [])]
# After:
tags = [t.lower() for t in utils.coerce_frontmatter_field(fm, 'tags', list, default=[])]

# Line 246-247 (related search):
# Before:
related = [r.lower() for r in fm.get('related', [])]
# After:
related = [r.lower() for r in utils.coerce_frontmatter_field(fm, 'related', list, default=[], filter_strings=True)]

# Line 258 (match dict summary):
# Before:
'summary': fm.get('summary', '') if fm else '',
# After:
'summary': utils.coerce_frontmatter_field(fm, 'summary', str, default=''),
```

- [ ] **Step 4: Update `cmd_related()`**

In `scripts/extract_frontmatter.py`:

```python
# Line 307 (summary in related output):
# Before:
'summary': result['frontmatter'].get('summary', '') if result['frontmatter'] else '',
# After:
'summary': utils.coerce_frontmatter_field(
    result['frontmatter'], 'summary', str, default=''
),

# Line 312 (related links):
# Before:
related = fm.get('related', []) if fm else []
# ... later: if isinstance(related, list):
# After:
related = utils.coerce_frontmatter_field(fm, 'related', list, default=[], filter_strings=True)
# Remove the now-redundant `if isinstance(related, list):` guard
# Also remove any inner `if isinstance(r, str):` check inside the loop
# since filter_strings=True guarantees all items are strings
```

- [ ] **Step 5: Run tests**

Run: `pytest tests/test_scripts_integration.py::test_search_dict_summary_no_crash -v`
Expected: PASS

Run full test suite: `pytest tests/ -v`
Expected: All existing tests still pass

- [ ] **Step 6: Commit**

```bash
git add scripts/extract_frontmatter.py tests/test_scripts_integration.py
git commit -m "fix(extract_frontmatter): coerce frontmatter fields to prevent AttributeError crashes"
```

---

## Task 3: Update `ingest_helper.py` consumers

**Files:**
- Modify: `scripts/ingest_helper.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Update `_extract_summary_from_page()`**

In `scripts/ingest_helper.py`, lines 438-444:

```python
# Before:
if fm and isinstance(fm, dict):
    summary = fm.get('summary', '')
    if isinstance(summary, str):
        summary = summary.strip().replace('\n', ' ')
        if len(summary) > 60:
            summary = summary[:57].rsplit(' ', 1)[0] + '...'
        return summary

# After:
if fm and isinstance(fm, dict):
    summary = utils.coerce_frontmatter_field(fm, 'summary', str, default='')
    if summary:
        summary = summary.strip().replace('\n', ' ')
        if len(summary) > 60:
            summary = summary[:57].rsplit(' ', 1)[0] + '...'
        return summary
```

- [ ] **Step 2: Update `lint_knowledge_space()`**

In `scripts/ingest_helper.py`, line 588:

```python
# Before:
if fm and isinstance(fm, dict):
    related = fm.get('related', [])
    if isinstance(related, list):
        for r in related:
            ...

# After:
if fm and isinstance(fm, dict):
    related = utils.coerce_frontmatter_field(fm, 'related', list, default=[], filter_strings=True)
    for r in related:
        ...
```

- [ ] **Step 3: Run tests**

Run: `pytest tests/test_scripts_integration.py -k lint -v`
Expected: PASS

- [ ] **Step 4: Commit**

```bash
git add scripts/ingest_helper.py
git commit -m "fix(ingest_helper): use coerce_frontmatter_field in summary extraction and lint"
```

---

## Task 4: Update `merge_preserved_frontmatter()` in `utils.py`

**Files:**
- Modify: `scripts/utils.py`
- Test: `tests/test_utils.py`

- [ ] **Step 1: Write failing test for null summary merge**

Add to `tests/test_utils.py`:

```python
def test_merge_preserved_frontmatter_drops_null_summary(tmp_path):
    old = tmp_path / 'old.md'
    new = tmp_path / 'new.md'
    old.write_text("---\nsummary: null\n---\n\n# Old\n", encoding='utf-8')
    new.write_text("---\n---\n\n# New\n", encoding='utf-8')
    assert utils.merge_preserved_frontmatter(old, new) == False
    content = new.read_text(encoding='utf-8')
    assert 'summary' not in content
```

Run: `pytest tests/test_utils.py::test_merge_preserved_frontmatter_drops_null_summary -v`
Expected: FAIL (null summary copied verbatim)

- [ ] **Step 2: Update `merge_preserved_frontmatter()`**

In `scripts/utils.py`, lines 731-735:

```python
# Before:
for field in preserved_fields:
    if field in old_fm:
        if field not in new_fm or old_fm[field] != new_fm.get(field):
            new_fm[field] = old_fm[field]
            merged = True

# After:
for field in preserved_fields:
    if field == 'summary':
        # Preserve string summaries as-is during merge; non-string values are coerced and truncated
        value = old_fm.get(field)
        if isinstance(value, str):
            coerced = value
        else:
            coerced = coerce_frontmatter_field(old_fm, field, str, default=None)
    else:
        coerced = coerce_frontmatter_field(old_fm, field, list, default=None)
    if coerced is not None:
        if field not in new_fm or coerced != new_fm.get(field):
            new_fm[field] = coerced
            merged = True
```

- [ ] **Step 3: Run tests**

Run: `pytest tests/test_utils.py::test_merge_preserved_frontmatter_drops_null_summary -v`
Expected: PASS

Run: `pytest tests/test_utils.py -k merge_preserved -v`
Expected: All merge tests pass

- [ ] **Step 4: Commit**

```bash
git add scripts/utils.py tests/test_utils.py
git commit -m "fix(utils): coerce preserved frontmatter fields during merge to prevent type pollution"
```

---

## Task 5: Modify `scan.py` to preserve `knowledge_pages`

**Files:**
- Modify: `scripts/scan.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Write failing test for scan clearing recovered pages**

Add to `tests/test_scripts_integration.py`:

```python
def test_scan_preserves_recovered_knowledge_pages(tmp_path):
    """scan.py must not clear knowledge_pages when setting status='new'."""
    work = tmp_path / 'work'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    index = {
        'version': 2,
        'files': {
            'doc.txt': {
                'hash': '', 'size': 0, 'last_modified': '',
                'ingested_at': None, 'ingested_hash': None,
                'status': 'deleted', 'converted_path': None,
                'knowledge_pages': [{'filename': 'abc-doc.md', 'heading': 'Doc'}]
            }
        }
    }
    (kb / 'work-index.json').write_text(json.dumps(index), encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/scan.py', str(work), str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    final_index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    entry = final_index['files']['doc.txt']
    assert entry['knowledge_pages'] == [{'filename': 'abc-doc.md', 'heading': 'Doc'}]
```

Run: `pytest tests/test_scripts_integration.py::test_scan_preserves_recovered_knowledge_pages -v`
Expected: FAIL (knowledge_pages cleared)

- [ ] **Step 2: Remove `knowledge_pages = []` in three branches**

In `scripts/scan.py`, find all three places where `entry['knowledge_pages'] = []` is set alongside `entry['status'] = 'new'` and remove only the `knowledge_pages = []` line (keep status, ingested_at, ingested_hash changes).

Search for pattern: `entry['knowledge_pages'] = []` in `status='new'` branches.

Approximate locations:
- ~line 287-291: deleted-restore hash-match else branch
- ~line 295-298: hash-mismatch branch
- ~line 305-309: hash-match deleted-restore else branch

In each, change:
```python
entry['status'] = 'new'
entry['knowledge_pages'] = []   # REMOVE THIS LINE
entry['ingested_at'] = None
entry['ingested_hash'] = None
```

- [ ] **Step 3: Run tests**

Run: `pytest tests/test_scripts_integration.py::test_scan_preserves_recovered_knowledge_pages -v`
Expected: PASS

Run full test suite: `pytest tests/ -v`
Expected: All existing tests still pass

- [ ] **Step 4: Commit**

```bash
git add scripts/scan.py tests/test_scripts_integration.py
git commit -m "fix(scan): preserve knowledge_pages when resetting status to 'new'"
```

---

## Task 6: Implement `--recover-index` command

**Files:**
- Modify: `scripts/ingest_helper.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Add `import glob` and verify existing imports**

At the top of `scripts/ingest_helper.py`, add:
```python
import glob
```

Verify these imports are already present (they should be at the top of the file):
- `import os`
- `import json`
- `import re`
- `from datetime import datetime`

If any are missing, add them.

- [ ] **Step 2: Add `recover_index()` function**

Add to `scripts/ingest_helper.py` (before `main()`):

```python
def recover_index(knowledge_space: str) -> int:
    """Recover work-index.json by scanning existing knowledge pages.
    Returns 0 on success, 1 on error.
    """
    wiki_root = Path(os.environ.get('WIKI_PATH', str(Path.home() / 'wiki')))
    kb_path = Path(knowledge_space).expanduser().resolve()
    kb_path.mkdir(parents=True, exist_ok=True)
    work_path = wiki_root / 'work_space'
    index_path = kb_path / 'work-index.json'

    if not work_path.exists() or not work_path.is_dir():
        print(f"ERROR: work_space not found or not a directory: {work_path}")
        return 1

    # Pre-check index validity (non-dict JSON like [] or "string")
    if index_path.exists():
        try:
            with open(index_path, 'r', encoding='utf-8') as f:
                pre_check = json.load(f)
            if not isinstance(pre_check, dict):
                print("WARNING: work-index.json is not a dict. Starting fresh recovery.")
                try:
                    index_path.unlink()
                except OSError as e:
                    print(f"ERROR: Cannot remove corrupted index: {e}")
                    return 1
        except (json.JSONDecodeError, OSError):
            pass

    # Step 1: Scan all .md files in knowledge_space (in memory, no index touch)
    recovered = {}   # original_source -> list of page dicts (preserves md-cache/ prefix)
    unlinked = []    # pages with no valid source field
    skipped = []     # pages skipped due to path traversal or parse errors

    for md_file in kb_path.glob('*.md'):
        if md_file.name == 'index.md' or md_file.name.startswith('.'):
            continue

        if not utils.is_safe_file(md_file, expected_dir=kb_path):
            skipped.append({'filename': md_file.name, 'reason': 'unsafe_file'})
            continue

        try:
            content = md_file.read_text(encoding='utf-8')
        except (OSError, UnicodeDecodeError) as e:
            skipped.append({'filename': md_file.name, 'reason': f'read_error: {e}'})
            continue

        fm, body, fm_error = utils.extract_frontmatter(content)

        if fm_error or not isinstance(fm, dict):
            skipped.append({'filename': md_file.name, 'reason': 'frontmatter_parse_error'})
            continue

        # Strict type check for source: dict/int must be rejected, not coerced to string
        original_source = fm.get('source', '')
        if isinstance(original_source, str):
            original_source = original_source.strip()
        if not isinstance(original_source, str) or not original_source:
            unlinked.append({'filename': md_file.name, 'reason': 'no_source'})
            continue

        # Derive work_rel_path from source (strip md-cache/ prefix if present)
        work_rel_path = original_source
        if work_rel_path.startswith('md-cache/'):
            work_rel_path = work_rel_path[len('md-cache/'):]
        if not work_rel_path:
            unlinked.append({'filename': md_file.name, 'reason': 'empty_source'})
            continue

        # Normalize path components (e.g., subdir/../doc.md → doc.md)
        work_rel_path = os.path.normpath(work_rel_path)
        if work_rel_path.startswith('..') or work_rel_path.startswith('/'):
            skipped.append({'filename': md_file.name, 'reason': 'invalid_source_path'})
            continue

        # Path traversal guard
        try:
            utils.safe_resolve_path(work_path, work_rel_path)
        except ValueError:
            skipped.append({'filename': md_file.name, 'reason': 'invalid_source_path'})
            continue

        heading = ''
        match = re.search(r'^#\s+(.+?)(?:\s+#*)?$', body, re.MULTILINE)
        if match:
            heading = match.group(1).strip()
        if not heading:
            heading = md_file.name

        if original_source not in recovered:
            recovered[original_source] = []
        recovered[original_source].append({
            'filename': md_file.name,
            'heading': heading,
        })

    # Step 2: Resolve converted-file extensions (e.g., .docx → .md in md-cache)
    # Build a map of source_rel_path -> (pages, src_file, src_exists, original_source)
    resolved = {}
    for original_source, pages in recovered.items():
        work_rel_path = original_source
        if work_rel_path.startswith('md-cache/'):
            work_rel_path = work_rel_path[len('md-cache/'):]

        src_file = work_path / work_rel_path
        src_exists = src_file.exists() and src_file.is_file()

        if not src_exists:
            stem = Path(work_rel_path).stem
            parent = Path(work_rel_path).parent
            candidates = [
                c for c in (work_path / parent).glob(f'{glob.escape(stem)}.*')
                if c.suffix.lower() in {'.md', '.txt', '.docx', '.pdf', '.html', '.htm', '.rst', '.org'}
            ]
            if len(candidates) == 1:
                src_file = candidates[0]
                work_rel_path = src_file.relative_to(work_path).as_posix()
                src_exists = True
            elif len(candidates) > 1:
                print(f"  ⚠ Warning: ambiguous source for {work_rel_path}: {len(candidates)} candidates, skipping")
                source_filename = pages[0]['filename'] if pages else 'unknown'
                skipped.append({'filename': source_filename, 'reason': f'ambiguous_source: {work_rel_path}'})
                continue

        if work_rel_path in resolved:
            existing_pages, _, _, _ = resolved[work_rel_path]
            resolved[work_rel_path] = (existing_pages + pages, src_file, src_exists, original_source)
        else:
            resolved[work_rel_path] = (pages, src_file, src_exists, original_source)

    # Step 3 & 4: Atomically apply recovery using index_transaction
    def _apply_recovery(index: dict) -> None:
        index['version'] = 2
        if not isinstance(index.get('files'), dict):
            index['files'] = {}

        for source_rel_path, (pages, src_file, src_exists, original_source) in resolved.items():
            # Determine converted_path
            if original_source.startswith('md-cache/'):
                converted_path = original_source
            else:
                converted_path = f"md-cache/{Path(source_rel_path).with_suffix('.md').as_posix()}"

            if source_rel_path in index['files']:
                entry = index['files'][source_rel_path]
                entry['knowledge_pages'] = pages
                if not entry.get('converted_path') and converted_path:
                    entry['converted_path'] = converted_path
                if src_exists:
                    try:
                        current_hash = utils.compute_hash_stable(src_file)
                        entry['hash'] = current_hash
                        entry['size'] = src_file.stat().st_size
                        entry['last_modified'] = datetime.fromtimestamp(
                            src_file.stat().st_mtime
                        ).isoformat()
                        ingested_hash = entry.get('ingested_hash')
                        if ingested_hash and current_hash == ingested_hash:
                            entry['status'] = 'current'
                        else:
                            entry['status'] = 'stale'
                    except OSError as e:
                        print(f"  ⚠ Warning: could not read {source_rel_path}: {e}")
                        entry['status'] = 'stale'
                else:
                    entry['status'] = 'deleted'
            else:
                if src_exists:
                    try:
                        current_hash = utils.compute_hash_stable(src_file)
                        file_size = src_file.stat().st_size
                        file_mtime = datetime.fromtimestamp(
                            src_file.stat().st_mtime
                        ).isoformat()
                    except OSError as e:
                        print(f"  ⚠ Warning: could not read {source_rel_path}: {e}")
                        current_hash = ''
                        file_size = 0
                        file_mtime = ''
                    index['files'][source_rel_path] = {
                        'hash': current_hash,
                        'size': file_size,
                        'last_modified': file_mtime,
                        'ingested_at': None,
                        'ingested_hash': None,
                        'status': 'new' if current_hash else 'stale',
                        'converted_path': converted_path,
                        'knowledge_pages': pages,
                    }
                else:
                    index['files'][source_rel_path] = {
                        'hash': '',
                        'size': 0,
                        'last_modified': '',
                        'ingested_at': None,
                        'ingested_hash': None,
                        'status': 'deleted',
                        'converted_path': converted_path if converted_path else None,
                        'knowledge_pages': pages,
                    }

    try:
        with utils.index_transaction(index_path) as index:
            _apply_recovery(index)
    except json.JSONDecodeError:
        print("WARNING: work-index.json is corrupted. Starting fresh recovery.")
        try:
            index_path.unlink()
        except OSError:
            pass
        with utils.index_transaction(index_path) as index:
            _apply_recovery(index)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except OSError as e:
        print(f"ERROR: Failed to write work-index.json: {e}")
        return 1

    # Step 5: Report
    total_pages = sum(len(p) for p, _, _, _ in resolved.values())
    print(f"Recovery complete.")
    print(f"  Recovered: {len(resolved)} source file(s), {total_pages} knowledge page(s)")
    if unlinked:
        print(f"  Unlinked:  {len(unlinked)} page(s) with no valid source field")
    if skipped:
        print(f"  Skipped:   {len(skipped)} page(s) due to errors")
    print(f'\nNext step: run "python ingest_helper.py --build-index {knowledge_space}" to regenerate index.md')
    return 0
```

- [ ] **Step 3: Add `--recover-index` CLI handler**

Update `main()` in `scripts/ingest_helper.py`:

```python
# In the docstring, add:
#     # Recover work-index.json from existing knowledge pages
#     python ingest_helper.py --recover-index [knowledge_space]

# In main(), add before the final else:
elif cmd == '--recover-index':
    if len(sys.argv) > 2:
        knowledge_space = sys.argv[2]
    return recover_index(knowledge_space)
```

- [ ] **Step 4: Write integration test for recovery**

Add to `tests/test_scripts_integration.py`:

```python
def test_recover_index_from_missing_index(tmp_path):
    """--recover-index creates a fresh index from existing knowledge pages."""
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello world", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    entry = index['files']['doc.txt']
    assert entry['status'] == 'new'
    assert entry['knowledge_pages'] == [{'filename': 'abc-doc.md', 'heading': 'Doc'}]
    assert 'Recovery complete' in result.stdout
```

- [ ] **Step 5: Run tests**

Run: `pytest tests/test_scripts_integration.py::test_recover_index_from_missing_index -v`
Expected: PASS

Run full test suite: `pytest tests/ -v`
Expected: All existing tests still pass

- [ ] **Step 6: Commit**

```bash
git add scripts/ingest_helper.py tests/test_scripts_integration.py
git commit -m "feat(ingest_helper): add --recover-index command to rebuild index from knowledge pages"
```

---

## Task 7: Add core recovery integration tests

**Files:**
- Modify: `tests/test_scripts_integration.py`

- [ ] **Step 1: Add core recovery tests**

Add to `tests/test_scripts_integration.py`:

```python
def test_recover_index_corrupted_index(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    (kb / 'work-index.json').write_text("not json {", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert index['files']['doc.txt']['knowledge_pages']

def test_recover_index_deleted_source(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    entry = index['files']['doc.txt']
    assert entry['status'] == 'deleted'
    assert entry['hash'] == ''
    assert entry['size'] == 0

def test_recover_index_unlinked_no_source(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    page = kb / 'orphan.md'
    page.write_text("---\n---\n\n# Orphan\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    assert 'Unlinked' in result.stdout

def test_recover_index_path_traversal(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    page = kb / 'bad.md'
    page.write_text("---\nsource: ../../../etc/passwd\n---\n\n# Bad\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    assert 'Skipped' in result.stdout

def test_recover_index_multiple_pages_per_source(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    (kb / 'p1.md').write_text("---\nsource: md-cache/doc.txt\n---\n\n# P1\n", encoding='utf-8')
    (kb / 'p2.md').write_text("---\nsource: md-cache/doc.txt\n---\n\n# P2\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert len(index['files']['doc.txt']['knowledge_pages']) == 2

def test_recover_index_hash_mismatch(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    (kb / 'page.md').write_text("---\nsource: md-cache/doc.txt\n---\n\n# Page\n", encoding='utf-8')
    # Pre-create index with different hash
    index = {'version': 2, 'files': {'doc.txt': {
        'hash': 'different', 'size': 99, 'last_modified': '2024-01-01T00:00:00',
        'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'different',
        'status': 'current', 'converted_path': None, 'knowledge_pages': []
    }}}
    (kb / 'work-index.json').write_text(json.dumps(index), encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    final = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert final['files']['doc.txt']['status'] == 'stale'
```

- [ ] **Step 2: Run core recovery tests**

Run: `pytest tests/test_scripts_integration.py -k "recover_index" -v`
Expected: PASS

- [ ] **Step 3: Commit**

```bash
git add tests/test_scripts_integration.py
git commit -m "test(integration): add core --recover-index integration tests"
```

---

## Task 8: Add edge-case recovery integration tests

**Files:**
- Modify: `tests/test_scripts_integration.py`

- [ ] **Step 1: Add edge-case recovery tests**

Add to `tests/test_scripts_integration.py`:

```python
def test_recover_index_no_md_cache_prefix(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    (kb / 'page.md').write_text("---\nsource: doc.txt\n---\n\n# Page\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert index['files']['doc.txt']['status'] == 'new'

def test_recover_index_frontmatter_parse_error(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    (kb / 'bad.md').write_text("---\ninvalid: [\n---\n\n# Bad\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    assert 'Skipped' in result.stdout

def test_recover_index_no_frontmatter_skipped(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    (kb / 'nofm.md').write_text("# Heading\n\nNo frontmatter here.\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    assert 'Skipped' in result.stdout

def test_recover_index_converted_docx(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'report.docx'
    src.write_text("fake docx", encoding='utf-8')
    (kb / 'page.md').write_text("---\nsource: md-cache/report.md\n---\n\n# Report\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert index['files']['report.docx']['status'] == 'new'
    assert index['files']['report.docx']['converted_path'] == 'md-cache/report.md'

def test_recover_index_ambiguous_extension(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    (work / 'report.docx').write_text("fake", encoding='utf-8')
    (work / 'report.pdf').write_text("fake", encoding='utf-8')
    (kb / 'page.md').write_text("---\nsource: md-cache/report.md\n---\n\n# Report\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    assert 'ambiguous' in result.stdout.lower() or 'Skipped' in result.stdout

def test_recover_index_work_space_missing(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 1
    assert 'work_space not found' in result.stdout

def test_recover_index_valid_json_not_dict(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    (kb / 'page.md').write_text("---\nsource: md-cache/doc.txt\n---\n\n# Page\n", encoding='utf-8')
    (kb / 'work-index.json').write_text("[]", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert isinstance(index, dict)
    assert index['files']['doc.txt']['status'] == 'new'

def test_recover_index_unsafe_symlink_skipped(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    bad = kb / 'bad.md'
    bad.symlink_to('/etc/passwd')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    assert 'unsafe_file' in result.stdout or 'Skipped' in result.stdout

def test_recover_index_hash_failure_new_source_becomes_stale(tmp_path):
    """When compute_hash_stable fails for a new source, status should be stale."""
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    # Make source unreadable to trigger OSError in compute_hash_stable
    src.chmod(0o000)
    try:
        result = subprocess.run(
            [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
            capture_output=True, text=True, cwd=Path(__file__).parent.parent,
            env={**os.environ, 'WIKI_PATH': str(tmp_path)}
        )
        assert result.returncode == 0, result.stderr
        final = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
        entry = final['files']['doc.txt']
        assert entry['status'] == 'stale'
        assert entry['hash'] == ''
        assert entry['size'] == 0
        assert entry['last_modified'] == ''
    finally:
        src.chmod(0o644)

def test_recover_index_empty_whitespace_nonstring_source(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    (kb / 'empty.md').write_text("---\nsource: ''\n---\n\n# Empty\n", encoding='utf-8')
    (kb / 'space.md').write_text("---\nsource: '   '\n---\n\n# Space\n", encoding='utf-8')
    (kb / 'dict.md').write_text("---\nsource:\n  a: 1\n---\n\n# Dict\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    assert 'Unlinked' in result.stdout

def test_recover_index_deleted_entry_hash_match_to_current(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    # Pre-create deleted entry with matching hash
    current_hash = utils.compute_hash_stable(src)
    index = {'version': 2, 'files': {'doc.txt': {
        'hash': 'old', 'size': 99, 'last_modified': '2024-01-01T00:00:00',
        'ingested_at': None, 'ingested_hash': current_hash,
        'status': 'deleted', 'converted_path': None,
        'knowledge_pages': []
    }}}
    (kb / 'work-index.json').write_text(json.dumps(index), encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    final = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert final['files']['doc.txt']['status'] == 'current'

def test_recover_index_existing_none_ingested_hash_becomes_stale(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    # Pre-create entry with ingested_hash=None but source exists
    index = {'version': 2, 'files': {'doc.txt': {
        'hash': 'old', 'size': 99, 'last_modified': '2024-01-01T00:00:00',
        'ingested_at': None, 'ingested_hash': None,
        'status': 'new', 'converted_path': None,
        'knowledge_pages': []
    }}}
    (kb / 'work-index.json').write_text(json.dumps(index), encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    final = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert final['files']['doc.txt']['status'] == 'stale'

def test_recover_index_then_scan_source_deleted_after_recovery(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0
    # Delete source and run scan
    src.unlink()
    result = subprocess.run(
        [sys.executable, 'scripts/scan.py', str(work), str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    final = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert final['files']['doc.txt']['status'] == 'deleted'

def test_recover_index_then_scan_ingested_hash_none_stays_stale(tmp_path):
    """Recovery of deleted entry with ingested_hash=None followed by scan stays stale."""
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    # Pre-create deleted entry with ingested_hash=None
    index = {'version': 2, 'files': {'doc.txt': {
        'hash': 'old', 'size': 99, 'last_modified': '2024-01-01T00:00:00',
        'ingested_at': None, 'ingested_hash': None,
        'status': 'deleted', 'converted_path': None,
        'knowledge_pages': []
    }}}
    (kb / 'work-index.json').write_text(json.dumps(index), encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0
    result = subprocess.run(
        [sys.executable, 'scripts/scan.py', str(work), str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    final = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    assert final['files']['doc.txt']['status'] == 'stale'
    assert final['files']['doc.txt']['knowledge_pages']

def test_recover_index_duplicate_original_source_same_work_rel(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    # Two pages with same original_source (one with md-cache/ prefix, one without)
    (kb / 'p1.md').write_text("---\nsource: md-cache/doc.txt\n---\n\n# P1\n", encoding='utf-8')
    (kb / 'p2.md').write_text("---\nsource: doc.txt\n---\n\n# P2\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0, result.stderr
    final = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    # Both should resolve to same work_rel_path, pages merged
    assert len(final['files']['doc.txt']['knowledge_pages']) == 2
```

- [ ] **Step 2: Run edge-case tests**

Run: `pytest tests/test_scripts_integration.py -k "recover_index" -v`
Expected: PASS

- [ ] **Step 3: Commit**

```bash
git add tests/test_scripts_integration.py
git commit -m "test(integration): add edge-case --recover-index integration tests"
```

---

## Task 9: Add scan compatibility and coercion integration tests

**Files:**
- Modify: `tests/test_scripts_integration.py`

- [ ] **Step 1: Add scan compatibility tests**

Add to `tests/test_scripts_integration.py`:

```python
def test_scan_preserves_recovered_knowledge_pages_on_hash_change(tmp_path):
    work = tmp_path / 'work_space'
    kb = tmp_path / 'kb'
    work.mkdir()
    kb.mkdir()
    src = work / 'doc.txt'
    src.write_text("hello", encoding='utf-8')
    page = kb / 'abc-doc.md'
    page.write_text("---\nsource: md-cache/doc.txt\n---\n\n# Doc\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--recover-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent,
        env={**os.environ, 'WIKI_PATH': str(tmp_path)}
    )
    assert result.returncode == 0
    # Modify source
    src.write_text("hello world", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/scan.py', str(work), str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    index = json.loads((kb / 'work-index.json').read_text(encoding='utf-8'))
    entry = index['files']['doc.txt']
    assert entry['knowledge_pages'] == [{'filename': 'abc-doc.md', 'heading': 'Doc'}]

def test_build_index_with_dict_summary_no_crash(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    (kb / 'page.md').write_text("---\nsummary:\n  key: value\n---\n\n# Page\n", encoding='utf-8')
    # Create minimal index entry so build-index sees the page
    index = {'version': 2, 'files': {'doc.txt': {
        'hash': 'a', 'size': 1, 'last_modified': '2024-01-01T00:00:00',
        'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a',
        'status': 'current', 'converted_path': None,
        'knowledge_pages': [{'filename': 'page.md', 'heading': 'Page'}]
    }}}
    (kb / 'work-index.json').write_text(json.dumps(index), encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--build-index', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    assert 'index.md rebuilt' in result.stdout

def test_lint_with_mixed_type_related_no_crash(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    (kb / 'page.md').write_text("---\nrelated: [other.md, 42]\n---\n\n# Page\n", encoding='utf-8')
    (kb / 'other.md').write_text("# Other\n", encoding='utf-8')
    index = {'version': 2, 'files': {'doc.txt': {
        'hash': 'a', 'size': 1, 'last_modified': '2024-01-01T00:00:00',
        'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a',
        'status': 'current', 'converted_path': None,
        'knowledge_pages': [{'filename': 'page.md', 'heading': 'Page'}]
    }}}
    (kb / 'work-index.json').write_text(json.dumps(index), encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/ingest_helper.py', '--lint', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr

def test_search_with_dict_tags_no_crash(tmp_path):
    """A dict-valued tags field should not crash --search."""
    kb = tmp_path / 'kb'
    kb.mkdir()
    page = kb / 'bad-tags.md'
    page.write_text("---\ntags:\n  a: 1\n---\n\n# Heading\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/extract_frontmatter.py', '--search', 'heading', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    assert 'Heading' in result.stdout

def test_summarize_with_int_summary_no_crash(tmp_path):
    """An int-valued summary field should not crash --summarize."""
    kb = tmp_path / 'kb'
    kb.mkdir()
    page = kb / 'bad-summary.md'
    page.write_text("---\nsummary: 42\n---\n\n# Heading\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/extract_frontmatter.py', '--summarize', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    assert '42' in result.stdout

def test_related_with_string_related_no_crash(tmp_path):
    """A string-valued related field should not crash --related."""
    kb = tmp_path / 'kb'
    kb.mkdir()
    page = kb / 'bad-related.md'
    page.write_text("---\nrelated: other.md\n---\n\n# Heading\n", encoding='utf-8')
    (kb / 'other.md').write_text("# Other\n", encoding='utf-8')
    result = subprocess.run(
        [sys.executable, 'scripts/extract_frontmatter.py', '--related', str(kb)],
        capture_output=True, text=True, cwd=Path(__file__).parent.parent
    )
    assert result.returncode == 0, result.stderr
    assert 'Other' in result.stdout
```

- [ ] **Step 2: Run tests**

Run: `pytest tests/test_scripts_integration.py -k "scan_preserves or build_index_with_dict or lint_with_mixed" -v`
Expected: PASS

- [ ] **Step 3: Commit**

```bash
git add tests/test_scripts_integration.py
git commit -m "test(integration): add scan compatibility and coercion integration tests"
```

---

## Task 10: Add merge_preserved_frontmatter coercion tests

**Files:**
- Modify: `tests/test_utils.py`

- [ ] **Step 1: Add merge coercion tests**

Add to `tests/test_utils.py`:

```python
def test_merge_preserved_frontmatter_coerces_malformed_tags(tmp_path):
    old = tmp_path / 'old.md'
    new = tmp_path / 'new.md'
    old.write_text("---\ntags:\n  a: 1\n---\n\n# Old\n", encoding='utf-8')
    new.write_text("---\n---\n\n# New\n", encoding='utf-8')
    # Dict-valued tags cannot be coerced to list, so they are dropped
    assert utils.merge_preserved_frontmatter(old, new) == False
    content = new.read_text(encoding='utf-8')
    import yaml
    fm, _, _ = utils.extract_frontmatter(content)
    assert 'tags' not in fm
```

- [ ] **Step 2: Run tests**

Run: `pytest tests/test_utils.py -k merge_preserved -v`
Expected: PASS

- [ ] **Step 3: Commit**

```bash
git add tests/test_utils.py
git commit -m "test(utils): add merge_preserved_frontmatter coercion tests"
```

---

## Task 11: Final verification

- [ ] **Step 1: Run full test suite**

Run: `pytest tests/ -v`
Expected: All tests pass (existing + new)

- [ ] **Step 2: Verify spec compliance**

Checklist:
- [ ] `coerce_frontmatter_field()` exists in `utils.py`
- [ ] All `fm.get('summary', '')` calls in `extract_frontmatter.py` use coercion
- [ ] All `fm.get('tags', [])` calls in `extract_frontmatter.py` use coercion
- [ ] All `fm.get('related', [])` calls in `extract_frontmatter.py` use coercion with `filter_strings=True`
- [ ] `_extract_summary_from_page()` in `ingest_helper.py` uses coercion
- [ ] `lint_knowledge_space()` in `ingest_helper.py` uses coercion for `related`
- [ ] `merge_preserved_frontmatter()` in `utils.py` uses coercion
- [ ] `scan.py` does not clear `knowledge_pages` in any `status='new'` branch
- [ ] `--recover-index` CLI handler exists in `ingest_helper.py`
- [ ] `recover_index()` handles all documented edge cases

- [ ] **Step 3: Commit**

```bash
git commit -m "chore: final verification for index recovery and YAML type safety"
```

---

## Self-Review Checklist

- [ ] **Spec coverage:** Every requirement in the spec has a corresponding task.
- [ ] **Placeholder scan:** No "TBD", "TODO", or "implement later" in the plan.
- [ ] **Type consistency:** `coerce_frontmatter_field` signature matches in all call sites.
- [ ] **Path consistency:** All file paths use the correct relative paths.
