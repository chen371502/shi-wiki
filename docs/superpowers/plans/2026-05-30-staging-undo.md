# Staging + Undo Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement staging directory for atomic re-ingest, delayed archive cleanup with 7-day retention, and `--undo` CLI command to rollback re-ingest operations.

**Architecture:** Agent writes new knowledge pages to `.staging/<hash>/` during re-ingest; `--complete` atomically moves them to root. Old pages are archived into `.archive/<hash>/<timestamp>/` and retained for 7 days via `.retention` files. `--undo` restores from the latest archive timestamp.

**Tech Stack:** Python 3, `pathlib`, `hashlib`, `shutil`, `json`, `datetime`, `pytest`

---

## File Structure

| File | Responsibility |
|------|---------------|
| `scripts/utils.py` | Add staging/retention/GC APIs; modify `archive_page` for timestamp nesting |
| `scripts/ingest_helper.py` | Modify `delete_pages` (no lock release, save `previous_ingested_hash`); modify `mark_complete` (staging mode detection, retention, no lock release); add `undo_reingest`, `list_staging`, `clear_staging`; enhance `lint`; extend `--suggest-name` with `--to-staging`; wire new CLI commands |
| `scripts/scan.py` | Trigger `gc_expired_archives()` after scan and build-index |
| `tests/test_utils.py` | Unit tests for new utils APIs |
| `tests/test_scripts_integration.py` | Integration tests for staging flow, undo, GC, idempotent complete |
| `SKILL_CN.md` / `SKILL.md` | Update Agent workflow: `--suggest-name --to-staging` for re-ingest |

---

## Task 1: utils.py — Archive Timestamp Nesting + Retention APIs

**Files:**
- Modify: `scripts/utils.py:401-424` (archive_page, cleanup_archive)
- Test: `tests/test_utils.py`

**Context:** Current `archive_page` moves to `.archive/<hash>/filename`. We need timestamp nesting `.archive/<hash>/<timestamp>/filename`. Current `cleanup_archive` removes the entire `<hash>/` dir. We need to support per-timestamp cleanup and retention TTL.

- [ ] **Step 1: Write failing test for timestamped archive**

```python
def test_archive_page_creates_timestamped_subdir(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    page = kb / 'abc.md'
    page.write_text('hello')

    dst = utils.archive_page(kb, 'abc.md', 'src/doc.txt')
    assert dst.exists()
    assert '.archive' in dst.parts
    # Should be nested under a timestamp subdirectory
    assert any(p.name.isdigit() for p in dst.parents if p != kb / '.archive')
    assert not (kb / 'abc.md').exists()
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_archive_page_creates_timestamped_subdir -v
```

Expected: FAIL — `archive_page` currently returns flat `.archive/<hash>/abc.md`, not timestamped.

- [ ] **Step 3: Modify `archive_page` for timestamp nesting**

In `scripts/utils.py`, replace `archive_page` (lines 401-414):

```python
def archive_page(kb_path: Path, filename: str, source_rel_path: str) -> Path:
    """Move a knowledge page to .archive/<hash>/<timestamp>/ instead of deleting."""
    if '/' in filename or '\\' in filename:
        raise ValueError(f"filename must not contain path separators: {filename}")
    src = safe_resolve_path(kb_path, filename)
    if not src.exists():
        raise FileNotFoundError(f"source file does not exist: {src}")
    timestamp = datetime.now().strftime('%Y%m%d-%H%M%S-%f')
    archive_dir = (
        kb_path / '.archive'
        / hashlib.sha256(source_rel_path.encode()).hexdigest()[:16]
        / timestamp
    )
    archive_dir.mkdir(parents=True, exist_ok=True)
    dst = archive_dir / filename
    if dst.exists():
        dst.unlink()
    shutil.move(str(src), str(dst))
    return dst
```

- [ ] **Step 4: Run test to verify it passes**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_archive_page_creates_timestamped_subdir -v
```

Expected: PASS.

- [ ] **Step 5: Write failing test for retention TTL APIs**

```python
def test_write_and_check_retention_ttl(tmp_path):
    archive_dir = tmp_path / 'archive'
    archive_dir.mkdir()
    utils.write_retention_ttl(archive_dir, days=7)
    assert (archive_dir / '.retention').exists()
    assert not utils.is_retention_expired(archive_dir)

def test_retention_expired(tmp_path):
    archive_dir = tmp_path / 'archive'
    archive_dir.mkdir()
    ttl_file = archive_dir / '.retention'
    from datetime import datetime, timedelta
    ttl_file.write_text((datetime.now() - timedelta(days=1)).isoformat())
    assert utils.is_retention_expired(archive_dir)
```

- [ ] **Step 6: Run tests to verify they fail**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_write_and_check_retention_ttl tests/test_utils.py::test_retention_expired -v
```

Expected: FAIL — functions don't exist yet.

- [ ] **Step 7: Implement retention TTL APIs**

In `scripts/utils.py`, after `archive_page`, add:

```python
def write_retention_ttl(archive_dir: Path, days: int = 7) -> None:
    """Write a .retention file marking when this archive dir can be cleaned up."""
    from datetime import datetime, timedelta
    ttl_file = archive_dir / '.retention'
    ttl_file.write_text((datetime.now() + timedelta(days=days)).isoformat())


def is_retention_expired(archive_dir: Path) -> bool:
    """Check if an archive subdir's retention period has expired."""
    from datetime import datetime
    ttl_file = archive_dir / '.retention'
    if not ttl_file.exists():
        return True  # No retention mark = treat as expired
    try:
        expiry = datetime.fromisoformat(ttl_file.read_text().strip())
        return datetime.now() >= expiry
    except (ValueError, OSError):
        return True


def get_latest_archive_subdir(archive_dir: Path) -> Path | None:
    """Return the most recent timestamp subdirectory under archive_dir.
    Timestamp format: YYYYMMDD-HHMMSS-ffffff (22 chars) or YYYYMMDD-HHMMSS (15 chars).
    """
    if not archive_dir.exists():
        return None
    subdirs = [
        d for d in archive_dir.iterdir()
        if d.is_dir() and len(d.name) in (15, 22) and d.name[8] == '-'
    ]
    if not subdirs:
        return None
    return max(subdirs, key=lambda d: d.name)


def gc_expired_archives(kb_path: Path) -> int:
    """Clean up all expired archive subdirectories. Return count cleaned."""
    archive_root = kb_path / '.archive'
    if not archive_root.exists():
        return 0
    cleaned = 0
    for hash_dir in archive_root.iterdir():
        if not hash_dir.is_dir() or hash_dir.is_symlink():
            continue
        for ts_dir in list(hash_dir.iterdir()):
            if not ts_dir.is_dir():
                continue
            if is_retention_expired(ts_dir):
                shutil.rmtree(ts_dir)
                cleaned += 1
        # Clean up empty hash dir
        try:
            hash_dir.rmdir()
        except OSError:
            pass
    return cleaned
```

- [ ] **Step 7b: Modify `acquire_op_lock` to support `allow_overwrite_completed`**

In `scripts/utils.py`, replace `acquire_op_lock`:

```python
def acquire_op_lock(kb_path: Path, rel_path: str, op: str, pages: list = None, allow_overwrite_completed: bool = False) -> Path:
    """Create an operation lock file. Raises if one already exists (unless allow_overwrite_completed and existing is completed/undone)."""
    lock_file = kb_path / '.locks' / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    lock_file.parent.mkdir(parents=True, exist_ok=True)

    if lock_file.exists():
        try:
            existing = json.loads(lock_file.read_text())
        except (json.JSONDecodeError, UnicodeDecodeError):
            raise RuntimeError(f"Lock file for '{rel_path}' is corrupted. Clear it manually: {lock_file}")
        steps = existing.get('steps_completed', [])
        if allow_overwrite_completed and ('complete' in steps or 'undo' in steps):
            # Overwrite allowed — previous operation is finished
            pass
        elif existing.get('op') != op:
            raise RuntimeError(
                f"Operation '{existing['op']}' on '{rel_path}' is already in progress "
                f"(started at {existing['started_at']}). Finish or clear it first."
            )
        else:
            raise RuntimeError(
                f"Operation '{op}' on '{rel_path}' is already in progress "
                f"(started at {existing['started_at']}). Finish or clear it first."
            )

    lock_data = {
        'op': op,
        'rel_path': rel_path,
        'started_at': datetime.now().isoformat(),
        'pid': os.getpid(),
    }
    if pages is not None:
        lock_data['pages'] = pages
    with open(lock_file, 'w', encoding='utf-8') as f:
        json.dump(lock_data, f, indent=2)
    return lock_file
```

- [ ] **Step 8: Run tests to verify they pass**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_write_and_check_retention_ttl tests/test_utils.py::test_retention_expired -v
```

Expected: PASS.

- [ ] **Step 9: Write failing test for `get_latest_archive_subdir`**

```python
def test_get_latest_archive_subdir(tmp_path):
    archive_dir = tmp_path / 'archive'
    archive_dir.mkdir()
    (archive_dir / '20260529-100000').mkdir()
    (archive_dir / '20260530-120000').mkdir()
    latest = utils.get_latest_archive_subdir(archive_dir)
    assert latest is not None
    assert latest.name == '20260530-120000'
```

- [ ] **Step 10: Run test to verify it passes**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_get_latest_archive_subdir -v
```

Expected: PASS (function was already implemented in Step 7).

- [ ] **Step 11: Modify `cleanup_archive` to support per-timestamp cleanup**

In `scripts/utils.py`, replace `cleanup_archive` (lines 417-424):

```python
def cleanup_archive(kb_path: Path, source_rel_path: str, target: str = "latest") -> int:
    """Remove archived pages for a source file.
    target='latest': clean only the most recent timestamp subdir.
    target='expired': clean all expired timestamp subdirs.
    """
    archive_dir = kb_path / '.archive' / hashlib.sha256(source_rel_path.encode()).hexdigest()[:16]
    if not archive_dir.is_dir() or archive_dir.is_symlink():
        return 0
    cleaned = 0
    if target == "latest":
        latest = get_latest_archive_subdir(archive_dir)
        if latest and is_retention_expired(latest):
            shutil.rmtree(latest)
            cleaned += 1
    elif target == "expired":
        for ts_dir in list(archive_dir.iterdir()):
            if not ts_dir.is_dir():
                continue
            if is_retention_expired(ts_dir):
                shutil.rmtree(ts_dir)
                cleaned += 1
    # Clean up empty hash dir
    try:
        archive_dir.rmdir()
    except OSError:
        pass
    return cleaned
```

- [ ] **Step 12: Write test for updated `cleanup_archive`**

```python
def test_cleanup_archive_target_latest(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    archive_dir = kb / '.archive' / hashlib.sha256(b'src/doc.txt').hexdigest()[:16]
    ts_dir = archive_dir / '20260529-100000'
    ts_dir.mkdir(parents=True)
    (ts_dir / 'abc.md').write_text('backup')
    # Write expired retention
    from datetime import datetime, timedelta
    (ts_dir / '.retention').write_text((datetime.now() - timedelta(days=1)).isoformat())

    count = utils.cleanup_archive(kb, 'src/doc.txt', target='latest')
    assert count == 1
    assert not ts_dir.exists()
```

- [ ] **Step 13: Run test to verify it passes**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_cleanup_archive_target_latest -v
```

Expected: PASS.

- [ ] **Step 14: Commit**

```bash
cd llm-wiki-design
git add scripts/utils.py tests/test_utils.py
git commit -m "feat(utils): timestamp-nested archive, retention TTL, GC APIs"
```

---

## Task 2: utils.py — Staging API

**Files:**
- Modify: `scripts/utils.py`
- Test: `tests/test_utils.py`

- [ ] **Step 1: Write failing test for `get_staging_dir`**

```python
def test_get_staging_dir(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    import hashlib
    expected = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
    result = utils.get_staging_dir(kb, 'doc.txt')
    assert result == expected
```

- [ ] **Step 2: Run test to verify it fails**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_get_staging_dir -v
```

Expected: FAIL — function doesn't exist.

- [ ] **Step 3: Implement `get_staging_dir` and `move_staging_to_kb`**

In `scripts/utils.py`, after `gc_expired_archives`, add:

```python
def get_staging_dir(kb_path: Path, rel_path: str) -> Path:
    """Return the staging directory path for a source file."""
    return kb_path / '.staging' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]


def move_staging_to_kb(kb_path: Path, rel_path: str, pages: list) -> tuple[int, list[str]]:
    """Move staged files to knowledge_space root.
    Returns (moved_count, skipped_list).
    Idempotent: skips files already in root with matching hash.
    """
    staging_dir = get_staging_dir(kb_path, rel_path)
    moved = 0
    skipped = []
    for p in pages:
        filename = p['filename']
        src = staging_dir / filename
        dst = kb_path / filename
        if not src.exists():
            # File may already be in root from a previous partial complete
            if dst.exists():
                skipped.append(filename)
                continue
            raise FileNotFoundError(f"Staging file missing and not in root: {filename}")
        if dst.exists():
            try:
                if compute_hash_stable(src) == compute_hash_stable(dst):
                    skipped.append(filename)
                    continue
            except OSError:
                pass
            dst.unlink()
        shutil.move(str(src), str(dst))
        moved += 1
    return moved, skipped
```

- [ ] **Step 4: Run test to verify `get_staging_dir` passes**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_get_staging_dir -v
```

Expected: PASS.

- [ ] **Step 5: Write failing test for `move_staging_to_kb`**

```python
def test_move_staging_to_kb_moves_files(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    staging = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
    staging.mkdir(parents=True)
    (staging / 'page.md').write_text('# Page\n')
    moved, skipped = utils.move_staging_to_kb(kb, 'doc.txt', [{'filename': 'page.md'}])
    assert moved == 1
    assert len(skipped) == 0
    assert (kb / 'page.md').exists()
    assert not (staging / 'page.md').exists()

def test_move_staging_to_kb_idempotent(tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    staging = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
    staging.mkdir(parents=True)
    (staging / 'page.md').write_text('# Page\n')
    # Pre-populate root with same content
    (kb / 'page.md').write_text('# Page\n')
    moved, skipped = utils.move_staging_to_kb(kb, 'doc.txt', [{'filename': 'page.md'}])
    assert moved == 0
    assert 'page.md' in skipped
```

- [ ] **Step 6: Run tests to verify they pass**

```bash
cd llm-wiki-design
pytest tests/test_utils.py::test_move_staging_to_kb_moves_files tests/test_utils.py::test_move_staging_to_kb_idempotent -v
```

Expected: PASS.

- [ ] **Step 7: Commit**

```bash
cd llm-wiki-design
git add scripts/utils.py tests/test_utils.py
git commit -m "feat(utils): add get_staging_dir and move_staging_to_kb"
```

---

## Task 3: ingest_helper.py — `delete_pages` Lock Lifecycle + Timestamped Archive

**Files:**
- Modify: `scripts/ingest_helper.py:573-631`
- Test: `tests/test_scripts_integration.py`

**Context:** Current `delete_pages` calls `utils.release_op_lock` in `finally`. We must NOT release the lock — it must persist for `mark_complete` to read and for `--undo` to use. We also need to save `previous_ingested_hash` to the lock file and use timestamped `archive_page`.

- [ ] **Step 1: Modify `delete_pages`**

In `scripts/ingest_helper.py`, replace the entire `delete_pages` function (lines 573-631):

```python
def delete_pages(rel_path: str, knowledge_space: str):
    """Delete knowledge pages associated with a source file for stale re-ingest.
    Archives pages instead of deleting. Preserves lock file for undo.
    """
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'

    if not index_path.exists():
        print("ERROR: work-index.json not found.")
        return 1

    deleted = 0
    try:
        with utils.index_transaction(index_path, timeout=30.0) as index:
            if rel_path not in index['files']:
                print(f"ERROR: '{rel_path}' not found in work-index.")
                return 1

            entry = index['files'][rel_path]
            old_pages = entry.get('knowledge_pages', [])
            previous_ingested_hash = entry.get('ingested_hash')

            # Acquire operation lock (allows overwrite of completed/undone locks)
            lock_file = utils.acquire_op_lock(
                kb_path, rel_path, 'reingest',
                pages=[p['filename'] for p in old_pages],
                allow_overwrite_completed=True
            )

            # Update lock with extra fields
            lock_data = json.loads(lock_file.read_text())
            lock_data['steps_completed'] = ['delete-pages']
            lock_data['staging_dir'] = str(utils.get_staging_dir(kb_path, rel_path))
            lock_data['previous_ingested_hash'] = previous_ingested_hash
            with open(lock_file, 'w', encoding='utf-8') as f:
                json.dump(lock_data, f, indent=2)

            # Reset ingest state
            entry['knowledge_pages'] = []
            entry['status'] = 'new'
            entry['ingested_at'] = None
            entry['ingested_hash'] = None

            if not old_pages:
                print(f"No knowledge pages to delete for: {rel_path}")
                return 0

            for p in old_pages:
                try:
                    page_path = utils.safe_resolve_path(kb_path, p['filename'])
                except ValueError:
                    print(f"  ⚠ Invalid path: {p['filename']}")
                    continue
                if page_path.exists():
                    utils.archive_page(kb_path, p['filename'], rel_path)
                    print(f"  ✓ Archived: {p['filename']}")
                    deleted += 1
                else:
                    print(f"  ⚠ Already gone: {p['filename']}")
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1
    except RuntimeError as e:
        print(f"ERROR: {e}")
        return 1

    print(f"Archived {deleted} page(s) for {rel_path}. Ready for re-ingest.")
    return 0
```

- [ ] **Step 2: Run integration test for delete_pages with lock persistence**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest::test_delete_pages_prevents_duplicate_op -v
```

Expected: PASS (lock file should now persist after delete-pages, so the test's simulated lock still works; but we need to verify the lock file is NOT deleted).

- [ ] **Step 3: Write quick verification that lock persists**

```bash
cd llm-wiki-design
python -c "
import subprocess, sys, json, hashlib, tempfile, os
from pathlib import Path
tmp = Path(tempfile.mkdtemp())
kb = tmp / 'kb'
kb.mkdir()
(kb / 'work-index.json').write_text(json.dumps({'version':2,'files':{'doc.txt':{'hash':'a','size':1,'last_modified':'2024-01-01','ingested_at':'2024-01-01','ingested_hash':'a','status':'current','converted_path':None,'knowledge_pages':[{'filename':'abc.md','heading':'# Doc'}]}}}))
(kb / 'abc.md').write_text('# Doc')
result = subprocess.run([sys.executable, 'scripts/ingest_helper.py', '--delete-pages', 'doc.txt', str(kb)], capture_output=True, text=True, cwd='.')
lock_file = kb / '.locks' / f\"{hashlib.sha256(b'doc.txt').hexdigest()[:16]}.json\"
print('Lock exists:', lock_file.exists())
if lock_file.exists():
    data = json.loads(lock_file.read_text())
    print('steps_completed:', data.get('steps_completed'))
    print('previous_ingested_hash:', data.get('previous_ingested_hash'))
"
```

Expected: `Lock exists: True`, `steps_completed: ['delete-pages']`, `previous_ingested_hash: a`.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py
git commit -m "feat(ingest_helper): delete_pages keeps lock, saves previous_ingested_hash, uses timestamped archive"
```

---

## Task 4: ingest_helper.py — `mark_complete` Staging Mode Detection + Retention

**Files:**
- Modify: `scripts/ingest_helper.py:231-343`
- Test: `tests/test_scripts_integration.py`

**Context:** Current `mark_complete` verifies files in root dir, updates index, releases lock, then calls `cleanup_archive`. We need to:
1. Detect if `.staging/<hash>/` exists → staging mode; otherwise fallback to root verification
2. Move staging files to root (staging mode) or verify root files (fallback)
3. Write `.retention` instead of calling `cleanup_archive`
4. Update lock file with `"complete"` in `steps_completed`
5. Do NOT release lock

- [ ] **Step 1: Modify `mark_complete`**

In `scripts/ingest_helper.py`, replace the entire `mark_complete` function (lines 231-343):

```python
def mark_complete(rel_path: str, pages_json: str, knowledge_space: str):
    """Mark a file as successfully ingested with its knowledge pages.
    Supports staging mode (re-ingest) and fallback mode (first-time ingest).
    """
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'

    if not index_path.exists():
        print("ERROR: work-index.json not found.")
        return 1

    # Support @file.json syntax
    raw_pages_json = pages_json
    if pages_json.startswith('@'):
        file_path = Path(pages_json[1:])
        if not file_path.exists():
            print(f"ERROR: Pages file not found: {file_path}")
            return 1
        with open(file_path, 'r', encoding='utf-8') as f:
            raw_pages_json = f.read()

    try:
        pages = json.loads(raw_pages_json)
        if not isinstance(pages, list):
            raise ValueError("pages must be a JSON array")
        filenames = []
        for p in pages:
            if not isinstance(p, dict):
                raise ValueError("Each page must be a JSON object")
            if 'filename' not in p or 'heading' not in p:
                raise ValueError("Each page must have 'filename' and 'heading'")
            filenames.append(p['filename'])
        if len(filenames) != len(set(filenames)):
            raise ValueError("Duplicate filenames in pages list")
    except (json.JSONDecodeError, ValueError, TypeError) as e:
        print(f"ERROR: Invalid pages JSON: {e}")
        return 1

    # Detect staging mode
    staging_dir = utils.get_staging_dir(kb_path, rel_path)
    use_staging = staging_dir.exists() and any(staging_dir.iterdir())

    try:
        with utils.index_transaction(index_path, timeout=30.0) as index:
            if rel_path not in index['files']:
                print(f"ERROR: '{rel_path}' not found in work-index.")
                return 1

            entry = index['files'][rel_path]
            if entry.get('status') == 'deleted':
                print(f"ERROR: Cannot mark deleted file as ingested: {rel_path}")
                return 1

            # Verify knowledge pages exist and are valid
            for p in pages:
                try:
                    if use_staging:
                        safe_path = staging_dir / p['filename']
                    else:
                        safe_path = utils.safe_resolve_path(kb_path, p['filename'])
                except ValueError as e:
                    print(f"ERROR: Invalid filename (path traversal): {p['filename']} ({e})")
                    return 1

                if not safe_path.exists():
                    # In staging mode, file may already be in root from partial complete
                    if use_staging:
                        root_path = kb_path / p['filename']
                        if root_path.exists():
                            continue
                    print(f"ERROR: Knowledge page missing on disk: {p['filename']}")
                    return 1

                try:
                    with open(safe_path, 'r', encoding='utf-8') as f:
                        page_content = f.read()
                except Exception as e:
                    print(f"ERROR: Cannot read {p['filename']}: {e}")
                    return 1

                if not page_content.strip():
                    print(f"ERROR: Knowledge page is empty: {p['filename']}")
                    return 1

                headings = utils.extract_headings(page_content)
                h1_headings = [h for h in headings if h['level'] == 1]
                if not h1_headings:
                    print(f"ERROR: Knowledge page has no H1 heading: {p['filename']}")
                    return 1

                fm, _, fm_error = utils.extract_frontmatter(page_content)
                if fm_error:
                    print(f"ERROR: Knowledge page frontmatter parse error: {p['filename']} ({fm_error})")
                    return 1

            # Move staging files to root (staging mode)
            if use_staging:
                try:
                    moved, skipped = utils.move_staging_to_kb(kb_path, rel_path, pages)
                    if moved:
                        print(f"  Moved {moved} page(s) from staging")
                    if skipped:
                        print(f"  Skipped {len(skipped)} page(s) already in root")
                except FileNotFoundError as e:
                    print(f"ERROR: {e}")
                    return 1
                # Clean up empty staging directory
                if staging_dir.exists() and not any(staging_dir.iterdir()):
                    staging_dir.rmdir()

            entry['ingested_at'] = datetime.now().isoformat()
            entry['ingested_hash'] = entry.get('hash', '')
            entry['status'] = 'current'
            entry['knowledge_pages'] = pages
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    # Update lock file with "complete" step
    lock_file = kb_path / '.locks' / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    if lock_file.exists():
        try:
            lock_data = json.loads(lock_file.read_text())
            if 'complete' not in lock_data.get('steps_completed', []):
                lock_data.setdefault('steps_completed', []).append('complete')
                lock_data['completed_at'] = datetime.now().isoformat()
                with open(lock_file, 'w', encoding='utf-8') as f:
                    json.dump(lock_data, f, indent=2)
        except (json.JSONDecodeError, OSError):
            pass

    # Write retention TTL instead of immediate cleanup
    archive_dir = kb_path / '.archive' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]
    latest_ts = utils.get_latest_archive_subdir(archive_dir)
    if latest_ts:
        utils.write_retention_ttl(latest_ts)
        print(f"  Archive retained for 7 days (undo window)")

    print(f"Marked as ingested: {rel_path}")
    print(f"  Knowledge pages: {len(pages)}")
    for p in pages:
        print(f"    - {p['heading']} → {p['filename']}")
    return 0
```

- [ ] **Step 2: Update integration test `test_complete_cleans_archive`**

Find the test `test_complete_cleans_archive` in `tests/test_scripts_integration.py` and replace it entirely with:

```python
def test_complete_retains_archive(self, tmp_path):
    kb = tmp_path / 'kb'
    kb.mkdir()
    import hashlib
    # Pre-populate a timestamped archive
    archive_dir = kb / '.archive' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
    ts_dir = archive_dir / '20260530-120000'
    ts_dir.mkdir(parents=True)
    (ts_dir / 'old-page.md').write_text('# Old\n')
    (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
        'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'old-page.md', 'heading': '# Old'}]}
    }}))
    (kb / 'page.md').write_text('---\nsummary: test\n---\n\n# Page\n')

    result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                        '[{"filename":"page.md","heading":"# Page"}]', str(kb))
    assert result.returncode == 0
    # Archive should still exist with .retention
    assert ts_dir.exists()
    assert (ts_dir / '.retention').exists()
```

- [ ] **Step 3: Run integration tests**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest -v
```

Expected: All tests PASS. Note: `test_complete_cleans_archive` will FAIL until Step 2 is done.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py tests/test_scripts_integration.py
git commit -m "feat(ingest_helper): mark_complete supports staging mode, writes retention, preserves lock"
```

---

## Task 5: ingest_helper.py — Undo + Staging Management Commands

**Files:**
- Modify: `scripts/ingest_helper.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Implement `undo_reingest`**

Add before `main()` in `scripts/ingest_helper.py`:

```python
def undo_reingest(rel_path: str, knowledge_space: str):
    """Undo the most recent re-ingest for a source file.
    Restores old pages from archive and reverts index state.
    """
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'

    if not index_path.exists():
        print("ERROR: work-index.json not found.")
        return 1

    lock_file = kb_path / '.locks' / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    if not lock_file.exists():
        print(f"ERROR: No re-ingest record found for: {rel_path}")
        return 1

    try:
        lock_data = json.loads(lock_file.read_text())
    except (json.JSONDecodeError, OSError):
        print(f"ERROR: Lock file is corrupted: {lock_file}")
        return 1

    if lock_data.get('op') != 'reingest':
        print(f"ERROR: Last operation was not a re-ingest for: {rel_path}")
        return 1

    if 'complete' not in lock_data.get('steps_completed', []):
        print(f"ERROR: No completed re-ingest to undo for: {rel_path}")
        return 1

    # Find latest archive timestamp
    archive_dir = kb_path / '.archive' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]
    latest_ts = utils.get_latest_archive_subdir(archive_dir)
    if not latest_ts:
        print(f"ERROR: Undo window expired (archive cleaned up) for: {rel_path}")
        return 1

    old_pages = lock_data.get('pages', [])
    previous_ingested_hash = lock_data.get('previous_ingested_hash')

    try:
        with utils.index_transaction(index_path, timeout=30.0) as index:
            if rel_path not in index['files']:
                print(f"ERROR: '{rel_path}' not found in work-index.")
                return 1

            entry = index['files'][rel_path]

            # Delete current knowledge pages from root
            current_pages = entry.get('knowledge_pages', [])
            for p in current_pages:
                try:
                    page_path = utils.safe_resolve_path(kb_path, p['filename'])
                except ValueError:
                    continue
                if page_path.exists():
                    page_path.unlink()
                    print(f"  ✓ Removed: {p['filename']}")

            # Restore old pages from archive (copy, don't move, to preserve archive)
            restored = 0
            for filename in old_pages:
                src = latest_ts / filename
                if src.exists():
                    dst = kb_path / filename
                    if dst.exists():
                        dst.unlink()
                    shutil.copy2(str(src), str(dst))
                    print(f"  ✓ Restored: {filename}")
                    restored += 1
                else:
                    print(f"  ⚠ Not found in archive: {filename}")

            # Determine status based on hash match
            current_hash = entry.get('hash', '')
            if previous_ingested_hash and current_hash == previous_ingested_hash:
                entry['status'] = 'current'
                entry['ingested_hash'] = previous_ingested_hash
            else:
                entry['status'] = 'stale'
                entry['ingested_hash'] = previous_ingested_hash

            entry['knowledge_pages'] = [{'filename': f, 'heading': ''} for f in old_pages]
            entry['ingested_at'] = datetime.now().isoformat()
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    # Update lock file
    lock_data.setdefault('steps_completed', []).append('undo')
    lock_data['undone_at'] = datetime.now().isoformat()
    with open(lock_file, 'w', encoding='utf-8') as f:
        json.dump(lock_data, f, indent=2)

    # Extend retention on the archive we just restored from (undo-the-undo window)
    utils.write_retention_ttl(latest_ts)

    # Clean up staging if exists
    staging_dir = utils.get_staging_dir(kb_path, rel_path)
    if staging_dir.exists():
        shutil.rmtree(staging_dir)

    print(f"Undone re-ingest for {rel_path}. Restored {restored} page(s).")
    return 0
```

- [ ] **Step 2: Implement `list_staging` and `clear_staging`**

Add before `main()`:

```python
def list_staging(knowledge_space: str):
    """List all incomplete staging directories."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    staging_root = kb_path / '.staging'
    if not staging_root.exists():
        print("No staging directories found.")
        return 0

    found = False
    for staging_dir in staging_root.iterdir():
        if not staging_dir.is_dir():
            continue
        files = list(staging_dir.iterdir())
        if files:
            found = True
            print(f"  {staging_dir.name}: {len(files)} file(s)")
            for f in files:
                print(f"    - {f.name}")

    if not found:
        print("No incomplete staging directories found.")
    return 0


def clear_staging(rel_path: str, knowledge_space: str):
    """Force-clear a staging directory."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    staging_dir = utils.get_staging_dir(kb_path, rel_path)
    if not staging_dir.exists():
        print(f"No staging directory for: {rel_path}")
        return 0
    shutil.rmtree(staging_dir)
    print(f"Cleared staging for: {rel_path}")
    return 0
```

- [ ] **Step 3: Update existing `restore_archive` for timestamped archives + retention**

In `scripts/ingest_helper.py`, update the existing `restore_archive` function:

```python
def restore_archive(rel_path: str, knowledge_space: str):
    """Restore archived knowledge pages for a source file from the latest timestamp."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    archive_dir = kb_path / '.archive' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]
    latest_ts = utils.get_latest_archive_subdir(archive_dir)
    if not latest_ts:
        print(f"ERROR: No archive found for: {rel_path}")
        return 1

    # If .retention exists, refuse to delete archive and warn
    if (latest_ts / '.retention').exists():
        print(f"Warning: Archive for {rel_path} has active retention. Copying instead of moving.")
        use_copy = True
    else:
        use_copy = False

    restored = 0
    for src in latest_ts.iterdir():
        if src.name.startswith('.'):
            continue  # Skip .retention and other hidden files
        if src.is_dir():
            continue
        dst = kb_path / src.name
        if dst.exists():
            dst.unlink()
        if use_copy:
            shutil.copy2(str(src), str(dst))
        else:
            shutil.move(str(src), str(dst))
        restored += 1
        print(f"  ✓ Restored: {src.name}")

    if not use_copy:
        # Clean up empty timestamp dir
        try:
            latest_ts.rmdir()
        except OSError:
            pass

    print(f"Restored {restored} page(s) for {rel_path}.")
    return 0
```

- [ ] **Step 4: Modify `clear_lock` to support completed locks**

Current `clear_lock` (lines 654-666) should already work for any lock file. Verify it deletes the lock file regardless of state. If the current implementation doesn't check lock state, it's fine. But we should make sure it warns the user that clearing a completed lock forfeits the undo window.

Update `clear_lock`:

```python
def clear_lock(rel_path: str, knowledge_space: str):
    """Clear a stale or completed operation lock manually."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    lock_file = kb_path / '.locks' / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    if not lock_file.exists():
        print(f"No lock found for: {rel_path}")
        return 0
    try:
        data = json.loads(lock_file.read_text())
        if 'complete' in data.get('steps_completed', []):
            print(f"Warning: Clearing a completed re-ingest lock forfeits the undo window for: {rel_path}")
    except (json.JSONDecodeError, OSError):
        pass
    utils.release_op_lock(kb_path, rel_path)
    if lock_file.exists():
        print(f"ERROR: Could not clear lock for: {rel_path}")
        return 1
    print(f"Cleared lock for: {rel_path}")
    return 0
```

- [ ] **Step 5: Wire new commands into `main()`**

In `scripts/ingest_helper.py`, in `main()`, add new `elif` branches before the final `else` (after `--restore-archive`):

```python
    elif cmd == '--undo':
        if len(sys.argv) < 3:
            print("Usage: python ingest_helper.py --undo <relative-path> [knowledge_space]")
            return 1
        rel_path = sys.argv[2]
        if len(sys.argv) > 3:
            knowledge_space = sys.argv[3]
        return undo_reingest(rel_path, knowledge_space)

    elif cmd == '--list-staging':
        if len(sys.argv) > 2:
            knowledge_space = sys.argv[2]
        return list_staging(knowledge_space)

    elif cmd == '--clear-staging':
        if len(sys.argv) < 3:
            print("Usage: python ingest_helper.py --clear-staging <relative-path> [knowledge_space]")
            return 1
        rel_path = sys.argv[2]
        if len(sys.argv) > 3:
            knowledge_space = sys.argv[3]
        return clear_staging(rel_path, knowledge_space)
```

- [ ] **Step 6: Update docstring**

Update the module docstring at the top of `ingest_helper.py` to include the new commands (as specified in the spec §5.3).

- [ ] **Step 7: Run integration tests**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest -v
```

Expected: All tests PASS.

- [ ] **Step 8: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py tests/test_scripts_integration.py
git commit -m "feat(ingest_helper): add --undo, --list-staging, --clear-staging"
```

---

## Task 6: ingest_helper.py — Lint Enhancements + `--suggest-name --to-staging`

**Files:**
- Modify: `scripts/ingest_helper.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Add `INCOMPLETE_STAGING` and `STALE_ARCHIVE` to lint**

In `scripts/ingest_helper.py`, in `lint_knowledge_space()`, after the stale lock check and before the duplicate headings check, add:

```python
    # 2c. Check for incomplete staging directories
    staging_root = kb_path / '.staging'
    if staging_root.exists():
        for staging_dir in staging_root.iterdir():
            if not staging_dir.is_dir():
                continue
            files = list(staging_dir.iterdir())
            if files:
                issues.append(
                    f"INCOMPLETE_STAGING: {staging_dir.name} has {len(files)} file(s) "
                    f"in staging but no matching current entry"
                )

    # 2d. Check for stale archives (retention expired)
    archive_root = kb_path / '.archive'
    if archive_root.exists():
        for hash_dir in archive_root.iterdir():
            if not hash_dir.is_dir() or hash_dir.is_symlink():
                continue
            for ts_dir in hash_dir.iterdir():
                if not ts_dir.is_dir():
                    continue
                if utils.is_retention_expired(ts_dir):
                    issues.append(
                        f"STALE_ARCHIVE: {ts_dir} retention expired"
                    )

    # Also run GC
    try:
        cleaned = utils.gc_expired_archives(kb_path)
        if cleaned:
            print(f"  Cleaned up {cleaned} expired archive(s)")
    except Exception as e:
        print(f"  ⚠ Warning: archive cleanup failed: {e}")
```

- [ ] **Step 2: Extend `--suggest-name` with `--to-staging`**

In `scripts/ingest_helper.py`, modify `suggest_name`:

```python
def suggest_name(heading: str, source_path: str, knowledge_space: str, to_staging_rel_path: str = None):
    """Suggest a filename for a given heading.
    If to_staging_rel_path is set, returns the path inside .staging/<hash>/.
    """
    kb_path = Path(knowledge_space).expanduser().resolve()
    target_dir = kb_path
    if to_staging_rel_path:
        target_dir = utils.get_staging_dir(kb_path, to_staging_rel_path)
        target_dir.mkdir(parents=True, exist_ok=True)
    filename = utils.suggest_filename(heading, source_path, target_dir=target_dir)
    if to_staging_rel_path:
        print(f".staging/{hashlib.sha256(to_staging_rel_path.encode()).hexdigest()[:16]}/{filename}")
    else:
        print(filename)
    return 0
```

And modify the `main()` `--suggest-name` argument parsing to handle `--to-staging`:

```python
    elif cmd == '--suggest-name':
        heading = ''
        source_path = ''
        to_staging_rel_path = ''
        i = 2
        while i < len(sys.argv):
            if sys.argv[i] == '--heading' and i + 1 < len(sys.argv):
                heading = sys.argv[i + 1]
                i += 2
            elif sys.argv[i] == '--source' and i + 1 < len(sys.argv):
                source_path = sys.argv[i + 1]
                i += 2
            elif sys.argv[i] == '--knowledge-space' and i + 1 < len(sys.argv):
                knowledge_space = sys.argv[i + 1]
                i += 2
            elif sys.argv[i] == '--to-staging' and i + 1 < len(sys.argv):
                to_staging_rel_path = sys.argv[i + 1]
                i += 2
            else:
                if not heading:
                    heading = sys.argv[i]
                elif not source_path:
                    source_path = sys.argv[i]
                else:
                    knowledge_space = sys.argv[i]
                i += 1
        if not heading:
            print("Usage: python ingest_helper.py --suggest-name --heading '<heading>' [--source <path>] [--knowledge-space <path>] [--to-staging <rel-path>]")
            return 1
        return suggest_name(heading, source_path, knowledge_space, to_staging_rel_path)
```

- [ ] **Step 3: Run integration tests**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest -v
```

Expected: All tests PASS.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py tests/test_scripts_integration.py
git commit -m "feat(ingest_helper): lint INCOMPLETE_STAGING/STALE_ARCHIVE, --suggest-name --to-staging"
```

---

## Task 7: scan.py — Trigger GC

**Files:**
- Modify: `scripts/scan.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: Add `gc_expired_archives` call to scan.py**

In `scripts/scan.py`, at the end of the main scan function (after stats are returned), add:

```python
    # Clean up expired archives
    try:
        cleaned = utils.gc_expired_archives(kb_path)
        if cleaned:
            print(f"  Cleaned up {cleaned} expired archive(s)")
    except Exception as e:
        print(f"  ⚠ Warning: archive cleanup failed: {e}")
```

- [ ] **Step 2: Add `gc_expired_archives` call to build_index**

In `scripts/ingest_helper.py`, at the end of `build_index()`, before the return, add:

```python
    # Clean up expired archives
    try:
        cleaned = utils.gc_expired_archives(kb_path)
        if cleaned:
            print(f"  Cleaned up {cleaned} expired archive(s)")
    except Exception as e:
        print(f"  ⚠ Warning: archive cleanup failed: {e}")
```

- [ ] **Step 3: Run tests**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py -v
```

Expected: All tests PASS.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design
git add scripts/scan.py scripts/ingest_helper.py
git commit -m "feat(scan,ingest_helper): trigger gc_expired_archives after scan and build-index"
```

---

## Task 8: Integration Tests

**Files:**
- Modify: `tests/test_scripts_integration.py`

- [ ] **Step 1: Add integration tests**

Append to `TestIngest`:

```python
    def test_reingest_with_staging(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello world updated')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Fake an ingested state
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'old-page.md', 'heading': '# Old'}]
        (kb / 'old-page.md').write_text('# Old\n')
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Run delete-pages
        result = run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))
        assert result.returncode == 0

        # Simulate Agent writing to staging
        import hashlib
        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'new-page.md').write_text('---\nsummary: test\n---\n\n# New Page\n')

        # Complete should move from staging to root
        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"new-page.md","heading":"# New Page"}]', str(kb))
        assert result.returncode == 0
        assert (kb / 'new-page.md').exists()
        assert not (kb / 'old-page.md').exists()

    def test_complete_idempotent(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'new', 'converted_path': None, 'knowledge_pages': []}
        }}))
        (kb / 'page.md').write_text('---\nsummary: test\n---\n\n# Page\n')

        # First complete
        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb))
        assert result.returncode == 0

        # Second complete (idempotent)
        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb))
        assert result.returncode == 0
        assert (kb / 'page.md').exists()

    def test_undo_restores_old_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'old-page.md', 'heading': '# Old'}]}
        }}))
        (kb / 'old-page.md').write_text('# Old\nold content')

        # Delete-pages archives old page
        result = run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))
        assert result.returncode == 0

        # Write new page directly to root (simulate first-time ingest fallback)
        (kb / 'new-page.md').write_text('---\nsummary: test\n---\n\n# New\n')

        # Complete (fallback mode, no staging)
        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"new-page.md","heading":"# New"}]', str(kb))
        assert result.returncode == 0

        # Undo should restore old page
        result = run_script('ingest_helper.py', '--undo', 'doc.txt', str(kb))
        assert result.returncode == 0
        assert (kb / 'old-page.md').exists()
        assert not (kb / 'new-page.md').exists()

        # Index should be current (hash matches previous_ingested_hash)
        index = json.loads((kb / 'work-index.json').read_text())
        assert index['files']['doc.txt']['status'] == 'current'
        assert index['files']['doc.txt']['knowledge_pages'][0]['filename'] == 'old-page.md'

    def test_undo_expired_fails(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': '2024-01-01T00:00:00', 'ingested_hash': 'a', 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'old-page.md', 'heading': '# Old'}]}
        }}))
        (kb / 'old-page.md').write_text('# Old\n')

        run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))

        # Manually expire the retention
        import hashlib, datetime
        archive_dir = kb / '.archive' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        ts_dirs = [d for d in archive_dir.iterdir() if d.is_dir()]
        for d in ts_dirs:
            (d / '.retention').write_text((datetime.datetime.now() - datetime.timedelta(days=8)).isoformat())

        # Write new page and complete
        (kb / 'new-page.md').write_text('# New\n')
        run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                   '[{"filename":"new-page.md","heading":"# New"}]', str(kb))

        # GC should clean expired archive
        utils.gc_expired_archives(kb)

        # Undo should fail
        result = run_script('ingest_helper.py', '--undo', 'doc.txt', str(kb))
        assert result.returncode == 1
        assert 'Undo window expired' in result.stdout or 'Undo window expired' in result.stderr

    def test_complete_first_time_ingest_no_staging(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'new', 'converted_path': None, 'knowledge_pages': []}
        }}))
        (kb / 'page.md').write_text('---\nsummary: test\n---\n\n# Page\n')

        # No staging directory — should use fallback mode
        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb))
        assert result.returncode == 0
        assert (kb / 'page.md').exists()

    def test_lint_detects_incomplete_staging(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'new', 'converted_path': None, 'knowledge_pages': []}
        }}))

        # Create staging directory with a file but status is not current
        import hashlib
        staging_dir = kb / '.staging' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        staging_dir.mkdir(parents=True)
        (staging_dir / 'page.md').write_text('# Page\n')

        result = run_script('ingest_helper.py', '--lint', str(kb))
        assert result.returncode == 1
        assert 'INCOMPLETE_STAGING' in result.stdout

    def test_gc_cleans_expired_archive(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        import hashlib, datetime
        archive_dir = kb / '.archive' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        ts_dir = archive_dir / '20260529-100000'
        ts_dir.mkdir(parents=True)
        (ts_dir / 'page.md').write_text('# Old\n')
        (ts_dir / '.retention').write_text((datetime.datetime.now() - datetime.timedelta(days=8)).isoformat())

        cleaned = utils.gc_expired_archives(kb)
        assert cleaned == 1
        assert not ts_dir.exists()
```

- [ ] **Step 2: Run all integration tests**

```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest -v
```

Expected: All tests PASS.

- [ ] **Step 3: Run full test suite**

```bash
cd llm-wiki-design
pytest tests/ -v
```

Expected: All tests PASS.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design
git add tests/test_scripts_integration.py
git commit -m "test(integration): add staging, undo, GC, fallback mode tests"
```

---

## Task 9: SKILL.md Update

**Files:**
- Modify: `SKILL_CN.md`, `SKILL.md`

- [ ] **Step 1: Update SKILL_CN.md §6 (沉淀步骤)**

In `SKILL_CN.md`, update the "Agent 转写每个知识页面" section for stale files:

```markdown
6. **Agent 转写每个知识页面**：
   - 使用以下命令获取文件名：
     ```bash
     # 首次 ingest（new 文件）
     python ingest_helper.py --suggest-name --heading "<heading>" [--source <path>]
     
     # 重新沉淀（stale 文件）
     python ingest_helper.py --suggest-name --heading "<heading>" --to-staging <rel-path> [--source <path>]
     ```
   - **首次 ingest**：写入 `knowledge_space/` 根目录
   - **重新沉淀（stale）**：写入 `.staging/<hash>/`（暂存区），等待 `--complete` 原子移动
   - 确保有且仅有一个 `#` 标题
   - 调整子标题以保持相对深度
   - **写入 YAML frontmatter**，至少包含 `summary` 字段
   - 在有用时添加可选的 wikilinks 交叉引用
   - 移除工作区特有的噪音
```

- [ ] **Step 2: Update SKILL.md with English equivalent**

Make the same change to `SKILL.md`.

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design
git add SKILL_CN.md SKILL.md
git commit -m "docs(SKILL): update Agent workflow for --suggest-name --to-staging"
```

---

## Self-Review Checklist

**1. Spec coverage:**
- ✅ Staging directory API (`get_staging_dir`, `move_staging_to_kb`)
- ✅ Timestamped archive nesting + retention TTL
- ✅ `delete_pages` lock lifecycle change
- ✅ `mark_complete` staging mode detection
- ✅ `--undo` command
- ✅ `--list-staging` / `--clear-staging`
- ✅ Lint `INCOMPLETE_STAGING` / `STALE_ARCHIVE`
- ✅ `--suggest-name --to-staging`
- ✅ GC triggered in scan/build-index
- ✅ SKILL.md update

**2. Placeholder scan:** No TBD/TODO/"implement later"/"add validation" found.

**3. Type consistency:**
- `archive_page` returns `Path` (timestamped subdir)
- `cleanup_archive` signature updated with `target` param
- `move_staging_to_kb` returns `tuple[int, list[str]]`
- Lock file schema: `steps_completed`, `previous_ingested_hash`, `staging_dir`

**4. Gap check:** None identified.
