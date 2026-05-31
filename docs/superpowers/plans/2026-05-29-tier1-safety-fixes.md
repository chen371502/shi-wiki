# Tier-1 Safety Fixes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement three orthogonal safety mechanisms (file locking, `.archive/` backup, operation lock files) to prevent data loss and enable workflow recovery in the llm-wiki system.

**Architecture:** Add `fcntl`-based file locking to `atomic_write_json` and introduce `read_index_locked` for safe concurrent index access. Add `.archive/` and `.locks/` directory APIs to `utils.py`. Integrate all three mechanisms into `ingest_helper.py` state-mutating operations (`--delete-pages`, `--complete`). Expose human-facing recovery CLI commands.

**Tech Stack:** Python 3, `fcntl` (Unix file locking), `pytest`, `pathlib`, `hashlib`, `shutil`, `json`, `multiprocessing` (for tests)

---

## File Structure

| File | Role |
|------|------|
| `llm-wiki-design/scripts/utils.py` | Add `_acquire_lock`, update `atomic_write_json` with exclusive locking, add `read_index_locked` (shared lock), add `archive_page` / `cleanup_archive`, add `acquire_op_lock` / `release_op_lock` / `list_stale_locks` |
| `llm-wiki-design/scripts/scan.py` | Replace direct `json.load` of `work-index.json` with `read_index_locked` |
| `llm-wiki-design/scripts/convert.py` | Replace direct `json.load` of `work-index.json` with `read_index_locked` |
| `llm-wiki-design/scripts/ingest_helper.py` | Replace all direct `json.load` of `work-index.json` with `read_index_locked`; integrate `archive_page` into `delete_pages`; integrate `cleanup_archive` into `mark_complete`; integrate `acquire_op_lock` / `release_op_lock` into `delete_pages` and `mark_complete`; add stale-lock reporting to `lint_knowledge_space`; add recovery CLI commands (`--list-locks`, `--clear-lock`, `--list-archive`, `--restore-archive`) |
| `llm-wiki-design/tests/test_safety_locks.py` | New test file covering file locks, archive, and op-locks |

---

## Prerequisites

All work happens inside `llm-wiki-design/`. The test runner is `pytest`. Run tests from the `llm-wiki-design/` directory:

```bash
cd llm-wiki-design
pytest tests/ -v
```

---

### Task 1: Add File Lock APIs to `utils.py`

**Files:**
- Modify: `llm-wiki-design/scripts/utils.py`
- Test: `llm-wiki-design/tests/test_safety_locks.py`

**Context:** `atomic_write_json` currently writes atomically via tmp-file + `os.replace`, but has no concurrency control. Multiple processes can read the old index, modify it, and write back — last writer wins. We add `fcntl` exclusive locking during writes and a new `read_index_locked` with shared locking for readers.

- [ ] **Step 1: Write failing tests for file locks**

Create `llm-wiki-design/tests/test_safety_locks.py` with:

```python
import json
import multiprocessing
import time
from pathlib import Path

import pytest
import utils


# Module-level targets for multiprocessing (macOS uses spawn, which cannot pickle nested functions)

def _writer_worker(path_str):
    path = Path(path_str)
    for _ in range(5):
        data = utils.read_index_locked(path, timeout=5.0)
        data['counter'] += 1
        utils.atomic_write_json(path, data, timeout=5.0)


def _reader_worker(path_str):
    path = Path(path_str)
    data = utils.read_index_locked(path, timeout=5.0)
    assert data['key'] == 'value'


def _hold_lock_worker(lock_path_str, ready_event):
    import fcntl
    with open(lock_path_str, 'a') as f:
        fcntl.flock(f.fileno(), fcntl.LOCK_EX)
        ready_event.set()
        time.sleep(5)


@pytest.mark.skipif(getattr(utils, 'fcntl', None) is None, reason='fcntl not available on this platform')
class TestFileLock:
    def test_atomic_write_json_never_corrupts_file(self, tmp_path):
        """Concurrent writes should never produce invalid JSON."""
        path = tmp_path / 'data.json'
        utils.atomic_write_json(path, {'version': 1, 'counter': 0})

        p1 = multiprocessing.Process(target=_writer_worker, args=(str(path),))
        p2 = multiprocessing.Process(target=_writer_worker, args=(str(path),))
        p1.start()
        p2.start()
        p1.join(timeout=30)
        p2.join(timeout=30)

        assert p1.exitcode == 0
        assert p2.exitcode == 0
        # File must still be valid JSON (no partial writes or corruption)
        final = json.loads(path.read_text())
        assert 'counter' in final
        assert isinstance(final['counter'], int)

    def test_read_index_locked_shared_access(self, tmp_path):
        """Multiple readers should be able to read simultaneously."""
        path = tmp_path / 'data.json'
        utils.atomic_write_json(path, {'key': 'value'})

        p1 = multiprocessing.Process(target=_reader_worker, args=(str(path),))
        p2 = multiprocessing.Process(target=_reader_worker, args=(str(path),))
        p1.start()
        p2.start()
        p1.join(timeout=10)
        p2.join(timeout=10)
        assert p1.exitcode == 0
        assert p2.exitcode == 0

    def test_atomic_write_json_timeout(self, tmp_path):
        """Should raise TimeoutError when lock is held too long."""
        path = tmp_path / 'data.json'
        utils.atomic_write_json(path, {'key': 'value'})

        lock_file = str(path.with_suffix('.json.lock'))
        ready = multiprocessing.Event()
        holder = multiprocessing.Process(target=_hold_lock_worker, args=(lock_file, ready))
        holder.start()
        assert ready.wait(timeout=10), "Holder failed to acquire lock"

        with pytest.raises(TimeoutError):
            utils.atomic_write_json(path, {'key': 'new'}, timeout=0.5)

        holder.join(timeout=10)
        assert holder.exitcode == 0

    def test_read_index_locked_blocks_during_write(self, tmp_path):
        """A shared-lock reader should block while an exclusive-lock writer holds the lock."""
        path = tmp_path / 'data.json'
        utils.atomic_write_json(path, {'key': 'value'})

        lock_file = str(path.with_suffix('.json.lock'))
        ready = multiprocessing.Event()
        holder = multiprocessing.Process(target=_hold_lock_worker, args=(lock_file, ready))
        holder.start()
        assert ready.wait(timeout=10), "Holder failed to acquire lock"

        with pytest.raises(TimeoutError):
            utils.read_index_locked(path, timeout=0.5)

        holder.join(timeout=10)
        assert holder.exitcode == 0
```

- [ ] **Step 2: Run tests to verify they fail**

Run:
```bash
cd llm-wiki-design
pytest tests/test_safety_locks.py::TestFileLock -v
```

Expected: FAIL with `AttributeError: module 'utils' has no attribute 'read_index_locked'` and tests using `_acquire_lock` behavior will fail.

- [ ] **Step 3: Implement `_acquire_lock`, update `atomic_write_json`, add `read_index_locked`**

In `llm-wiki-design/scripts/utils.py`, add imports at the top (after existing imports):

```python
from contextlib import contextmanager

try:
    import fcntl
except ImportError:
    fcntl = None  # Windows fallback

import time
```

Add the helpers after the existing `safe_resolve_path` function:

```python
def _lock_path(path: Path) -> Path:
    """Return the companion lock file path for a given data file."""
    return path.with_suffix('.json.lock')


def _acquire_lock(fd: int, lock_type: int, timeout: float = 30.0) -> None:
    """Acquire a file lock with timeout using non-blocking polling."""
    start = time.time()
    while True:
        try:
            fcntl.flock(fd, lock_type | fcntl.LOCK_NB)
            return
        except BlockingIOError:
            if time.time() - start >= timeout:
                raise TimeoutError(
                    "Another process is holding the work-index lock. Try again later."
                )
            time.sleep(0.05)
```

Replace the existing `atomic_write_json` function with:

```python
def atomic_write_json(path: Path, data: dict, timeout: float = 30.0) -> None:
    """Atomically write JSON with exclusive file locking and tmp cleanup.
    
    Locking uses a companion .lock file so os.replace of the data file
    does not invalidate the lock (fcntl locks are inode-bound).
    Falls back to non-locking behaviour on Windows where fcntl is unavailable.
    """
    tmp_path = path.with_suffix('.json.tmp')
    if fcntl is not None:
        lock_file = _lock_path(path)
        try:
            with open(lock_file, 'a') as lock_f:
                _acquire_lock(lock_f.fileno(), fcntl.LOCK_EX, timeout)
                try:
                    with open(tmp_path, 'w', encoding='utf-8') as f:
                        json.dump(data, f, indent=2, ensure_ascii=False)
                    os.replace(str(tmp_path), str(path))
                finally:
                    try:
                        fcntl.flock(lock_f.fileno(), fcntl.LOCK_UN)
                    except OSError:
                        pass
        except Exception:
            try:
                if tmp_path.exists():
                    tmp_path.unlink()
            except OSError:
                pass
            raise
    else:
        # Windows fallback: no locking
        try:
            with open(tmp_path, 'w', encoding='utf-8') as f:
                json.dump(data, f, indent=2, ensure_ascii=False)
            os.replace(str(tmp_path), str(path))
        except Exception:
            try:
                if tmp_path.exists():
                    tmp_path.unlink()
            except OSError:
                pass
            raise
```

Add after `atomic_write_json`:

```python
def read_index_locked(path: Path, timeout: float = 30.0) -> dict:
    """Read work-index.json with shared lock via a companion .lock file.
    Falls back to plain read on Windows where fcntl is unavailable.
    """
    if fcntl is not None:
        lock_file = _lock_path(path)
        with open(lock_file, 'a') as lock_f:
            _acquire_lock(lock_f.fileno(), fcntl.LOCK_SH, timeout)
            try:
                with open(path, 'r', encoding='utf-8') as f:
                    return json.load(f)
            finally:
                try:
                    fcntl.flock(lock_f.fileno(), fcntl.LOCK_UN)
                except OSError:
                    pass
    else:
        # Windows fallback: no locking
        with open(path, 'r', encoding='utf-8') as f:
            return json.load(f)


@contextmanager
def index_transaction(path: Path, timeout: float = 30.0):
    """Context manager for atomic read-modify-write of a JSON index file.
    
    Acquires an exclusive lock on the companion .lock file, yields the
    loaded dict, then atomically writes it back when the context exits.
    On Windows (fcntl unavailable) falls back to plain read + atomic write.
    If the file does not exist, yields an empty dict and writes it on exit.
    If the file is corrupted (invalid JSON), raises json.JSONDecodeError
    so the caller can decide whether to abort or recover.
    """
    tmp_path = path.with_suffix('.json.tmp')
    if fcntl is not None:
        lock_file = _lock_path(path)
        with open(lock_file, 'a') as lock_f:
            _acquire_lock(lock_f.fileno(), fcntl.LOCK_EX, timeout)
            try:
                try:
                    with open(path, 'r', encoding='utf-8') as f:
                        data = json.load(f)
                except FileNotFoundError:
                    data = {}
                yield data
                with open(tmp_path, 'w', encoding='utf-8') as f:
                    json.dump(data, f, indent=2, ensure_ascii=False)
                os.replace(str(tmp_path), str(path))
            except Exception:
                try:
                    if tmp_path.exists():
                        tmp_path.unlink()
                except OSError:
                    pass
                raise
            finally:
                try:
                    fcntl.flock(lock_f.fileno(), fcntl.LOCK_UN)
                except OSError:
                    pass
    else:
        # Windows fallback: no locking
        try:
            with open(path, 'r', encoding='utf-8') as f:
                data = json.load(f)
        except FileNotFoundError:
            data = {}
        yield data
        try:
            with open(tmp_path, 'w', encoding='utf-8') as f:
                json.dump(data, f, indent=2, ensure_ascii=False)
            os.replace(str(tmp_path), str(path))
        except Exception:
            try:
                if tmp_path.exists():
                    tmp_path.unlink()
            except OSError:
                pass
            raise
```

- [ ] **Step 4: Run tests to verify they pass**

Run:
```bash
cd llm-wiki-design
pytest tests/test_safety_locks.py::TestFileLock -v
```

Expected: 4 tests PASS.

- [ ] **Step 5: Run full test suite to ensure no regressions**

Run:
```bash
cd llm-wiki-design
pytest tests/ -v
```

Expected: All existing tests still pass (backward-compatible change — `atomic_write_json` gained a default parameter).

- [ ] **Step 6: Commit**

```bash
cd llm-wiki-design
git add scripts/utils.py tests/test_safety_locks.py
git commit -m "feat(utils): add fcntl-based file locking to atomic_write_json and read_index_locked"
```

---

### Task 2: Update `scan.py` and `convert.py` to Use Locked Index I/O

**Files:**
- Modify: `llm-wiki-design/scripts/scan.py`
- Modify: `llm-wiki-design/scripts/convert.py`
- Test: `llm-wiki-design/tests/test_scripts_integration.py`

**Context:** Both scripts currently read `work-index.json` via direct `json.load`. After Task 1, `atomic_write_json` already locks on write, so only the reads need updating.

- [ ] **Step 1: Update `scan.py` to use `read_index_locked`**

In `llm-wiki-design/scripts/scan.py`, find the index read block (~lines 71-78):

```python
    if index_path.exists():
        try:
            with open(index_path, 'r', encoding='utf-8') as f:
                index = json.load(f)
        except json.JSONDecodeError as e:
            print(f"ERROR: work-index.json is corrupted: {e}")
            print("       Creating a fresh index. Previous ingest history will be lost.")
            index = {'version': INDEX_VERSION, 'files': {}}
        index = migrate_index(index)
    else:
        index = {'version': INDEX_VERSION, 'files': {}}
```

In `llm-wiki-design/scripts/scan.py`, wrap the index read-modify-write in `index_transaction`. Replace the index-loading and modification block (~lines 58-199) with:

```python
    kb_path.mkdir(parents=True, exist_ok=True)

    def _scan_into(index: dict) -> dict:
        if 'version' not in index or 'files' not in index:
            index.setdefault('version', INDEX_VERSION)
            index.setdefault('files', {})
        migrate_index(index)

        current_files = set()
        errored_files = {}
        stats = {'new': 0, 'current': 0, 'stale': 0, 'deleted': 0, 'scanned': 0}

        # Scan work_space (follow_symlinks=False for safety)
        for filepath in work_path.rglob('*'):
            if filepath.is_symlink():
                continue
            if not filepath.is_file():
                continue
            if not should_include(filepath, work_path):
                continue

            try:
                resolved = filepath.resolve()
                if not resolved.is_relative_to(work_path.resolve()):
                    print(f"  ⚠ Skipping {filepath.name}: resolves outside work_space")
                    continue
            except OSError:
                continue

            if not utils.is_safe_file(filepath, expected_dir=work_path):
                print(f"  ⚠ Skipping {filepath.name}: failed safety check")
                continue

            rel_path = filepath.relative_to(work_path).as_posix()

            try:
                file_stat = filepath.stat()
            except OSError as e:
                print(f"  ⚠ Skipping {rel_path}: {e}")
                errored_files[rel_path] = type(e).__name__
                continue

            if file_stat.st_size > MAX_FILE_SIZE:
                print(f"  ⚠ Skipping {rel_path}: file too large ({file_stat.st_size} bytes)")
                continue

            current_files.add(rel_path)
            stats['scanned'] += 1

            mtime = datetime.fromtimestamp(file_stat.st_mtime).isoformat()

            try:
                file_hash = utils.compute_hash_stable(filepath)
            except OSError as e:
                print(f"  ⚠ Skipping {rel_path}: {e}")
                current_files.discard(rel_path)
                stats['scanned'] -= 1
                errored_files[rel_path] = type(e).__name__
                continue

            if rel_path not in index['files']:
                index['files'][rel_path] = {
                    'hash': file_hash,
                    'size': file_stat.st_size,
                    'last_modified': mtime,
                    'ingested_at': None,
                    'ingested_hash': None,
                    'status': 'new',
                    'converted_path': None,
                    'knowledge_pages': [],
                }
            else:
                entry = index['files'][rel_path]
                old_status = entry.get('status')
                if entry['hash'] != file_hash:
                    entry['hash'] = file_hash
                    entry['size'] = file_stat.st_size
                    entry['last_modified'] = mtime
                    if old_status == 'deleted':
                        if entry.get('ingested_hash') is not None and file_hash != entry['ingested_hash']:
                            entry['status'] = 'stale'
                        elif file_hash == entry['ingested_hash']:
                            entry['status'] = 'current'
                        else:
                            entry['status'] = 'new'
                            entry['knowledge_pages'] = []
                            entry['ingested_at'] = None
                            entry['ingested_hash'] = None
                    elif entry['ingested_at'] is not None:
                        entry['status'] = 'current' if file_hash == entry.get('ingested_hash') else 'stale'
                    else:
                        entry['status'] = 'new'
                        entry['knowledge_pages'] = []
                        entry['ingested_at'] = None
                        entry['ingested_hash'] = None
                else:
                    if entry['ingested_at'] is not None and entry.get('ingested_hash') == file_hash:
                        entry['status'] = 'current'
                    elif old_status == 'deleted':
                        if entry.get('ingested_hash') is not None and file_hash == entry['ingested_hash']:
                            entry['status'] = 'current'
                        else:
                            entry['status'] = 'new'
                            entry['knowledge_pages'] = []
                            entry['ingested_at'] = None
                            entry['ingested_hash'] = None

        # Mark deleted files
        for rel_path in list(index['files'].keys()):
            if rel_path not in current_files:
                if rel_path in errored_files:
                    continue
                entry = index['files'][rel_path]
                if entry['status'] != 'deleted':
                    entry['status'] = 'deleted'

        # Compute final stats
        for entry in index['files'].values():
            stats[entry['status']] += 1
        return stats

    try:
        with utils.index_transaction(index_path, timeout=30.0) as index:
            stats = _scan_into(index)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return {'new': 0, 'current': 0, 'stale': 0, 'deleted': 0, 'scanned': 0}
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        print("       Creating a fresh index. Previous ingest history will be lost.")
        try:
            index_path.unlink()
        except OSError:
            pass
        try:
            with utils.index_transaction(index_path, timeout=30.0) as index:
                stats = _scan_into(index)
        except Exception:
            return {'new': 0, 'current': 0, 'stale': 0, 'deleted': 0, 'scanned': 0}

    return stats
```

- [ ] **Step 2: Update `convert.py` to use `read_index_locked`**

In `llm-wiki-design/scripts/convert.py`, find the index read block (~lines 343-352):

```python
    if not index_path.exists():
        print("No work-index.json found. Run scan.py first.")
        return 1

    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1
```

Replace with:

```python
    if not index_path.exists():
        print("No work-index.json found. Run scan.py first.")
        return 1

    try:
        with utils.index_transaction(index_path, timeout=30.0) as index:
            # ... existing convert_all logic that modifies index goes here ...
            pass
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1
```

Then move the existing conversion loop and index-modification code inside the `with` block, and **remove** the final `utils.atomic_write_json(index_path, index)` call (the context manager writes automatically).

The refactored `convert_all` body becomes:

```python
    work_path = Path(work_space).expanduser().resolve()
    if not work_path.is_dir():
        raise NotADirectoryError(f"work_space is not a directory: {work_path}")
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'
    cache_path = kb_path / 'md-cache'

    if not index_path.exists():
        print("No work-index.json found. Run scan.py first.")
        return 1

    try:
        with utils.index_transaction(index_path, timeout=30.0) as index:
            converted = 0
            failed = 0
            skipped = 0

            for rel_path, entry in list(index['files'].items()):
                if entry['status'] == 'deleted':
                    continue

                src = work_path / rel_path
                if not src.exists():
                    continue

                if not utils.is_safe_file(src, expected_dir=work_path):
                    print(f"  ✗ {rel_path}: failed safety check")
                    failed += 1
                    continue

                cache_rel = Path(rel_path)
                if src.suffix.lower() not in {'.md', '.txt'}:
                    cache_rel = cache_rel.with_suffix('.md')
                dst = cache_path / cache_rel

                if entry.get('status') == 'current' and entry.get('converted_path') and dst.exists():
                    try:
                        current_hash = utils.compute_hash(src)
                        if current_hash != entry.get('hash'):
                            print(f"  ⚠ {rel_path}: hash mismatch, forcing re-conversion")
                        else:
                            skipped += 1
                            continue
                    except OSError:
                        pass

                success, method = convert_file(src, dst, work_path)

                if success:
                    entry['converted_path'] = f"md-cache/{cache_rel.as_posix()}"
                    entry.pop('conversion_error', None)
                    entry.pop('conversion_error_at', None)
                    print(f"  ✓ {rel_path} ({method})")
                    converted += 1
                else:
                    print(f"  ✗ {rel_path}: {method}")
                    entry['converted_path'] = None
                    entry['conversion_error'] = method
                    entry['conversion_error_at'] = datetime.now().isoformat()
                    failed += 1

            print(f"\nSummary: converted={converted}, failed={failed}, skipped={skipped}")
            return 0 if failed == 0 else 1
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1
```

- [ ] **Step 3: Run integration tests**

Run:
```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py -v
```

Expected: All tests PASS.

- [ ] **Step 4: Commit**

```bash
cd llm-wiki-design
git add scripts/scan.py scripts/convert.py
git commit -m "feat(scan,convert): use index_transaction for atomic read-modify-write of work-index.json"
```

---

### Task 3: Update `ingest_helper.py` Index Reads to Use Locked I/O

**Files:**
- Modify: `llm-wiki-design/scripts/ingest_helper.py`
- Test: `llm-wiki-design/tests/test_scripts_integration.py`

**Context:** `ingest_helper.py` has 6 places that read `work-index.json` directly. All must use `read_index_locked`. Writes already call `atomic_write_json` (now with locking from Task 1).

- [ ] **Step 1: Add missing import and replace direct index reads in read-only functions**

First, add `import shutil` at the top of `llm-wiki-design/scripts/ingest_helper.py` (after `import re`):

```python
import shutil
```

Then, update the **read-only** functions that load `work-index.json` (`report_file`, `report_all`, `build_index`, `lint_knowledge_space`). The mutating functions (`mark_complete`, `delete_pages`) will be refactored to use `index_transaction` in Tasks 5 and 7.

**Location 1** — `report_file` (~lines 88-93):

Old:
```python
    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
```

New:
```python
    try:
        index = utils.read_index_locked(index_path, timeout=30.0)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
```

**Location 2** — `report_all` (~lines 172-177):

Old:
```python
    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
```

New:
```python
    try:
        index = utils.read_index_locked(index_path, timeout=30.0)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
```

**Location 3** — `build_index` (~lines 353-358):

Old:
```python
    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
```

New:
```python
    try:
        index = utils.read_index_locked(index_path, timeout=30.0)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
```

**Location 4** — `lint_knowledge_space` (~lines 417-422):

Old:
```python
    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
```

New:
```python
    try:
        index = utils.read_index_locked(index_path, timeout=30.0)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
```

- [ ] **Step 2: Run integration tests**

Run:
```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py -v
```

Expected: All tests PASS.

- [ ] **Step 3: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py
git commit -m "feat(ingest_helper): use read_index_locked for read-only index access"
```

---

### Task 4: Add `.archive/` Backup APIs to `utils.py`

**Files:**
- Modify: `llm-wiki-design/scripts/utils.py`
- Test: `llm-wiki-design/tests/test_safety_locks.py`

**Context:** Instead of physically deleting knowledge pages during `--delete-pages`, we move them to `knowledge_space/.archive/{hash}/` for recovery. `cleanup_archive` removes the archive after a successful `--complete`.

- [ ] **Step 1: Write failing tests for archive APIs**

Append to `llm-wiki-design/tests/test_safety_locks.py`:

```python
class TestArchive:
    def test_archive_page_moves_file(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        page = kb / 'abc-doc.md'
        page.write_text('# Hello')

        dst = utils.archive_page(kb, 'abc-doc.md', 'src/doc.txt')
        assert not page.exists()
        assert dst.exists()
        assert dst.name == 'abc-doc.md'
        assert '.archive' in dst.parts

    def test_archive_page_overwrites_existing(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        page = kb / 'abc-doc.md'
        page.write_text('v2')

        # Pre-populate archive with old version
        archive_dir = kb / '.archive' / hashlib.sha256(b'src/doc.txt').hexdigest()[:16]
        archive_dir.mkdir(parents=True)
        (archive_dir / 'abc-doc.md').write_text('v1')

        dst = utils.archive_page(kb, 'abc-doc.md', 'src/doc.txt')
        assert dst.read_text() == 'v2'

    def test_cleanup_archive_removes_files(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        archive_dir = kb / '.archive' / hashlib.sha256(b'src/doc.txt').hexdigest()[:16]
        archive_dir.mkdir(parents=True)
        (archive_dir / 'abc-doc.md').write_text('backup')

        count = utils.cleanup_archive(kb, 'src/doc.txt')
        assert count == 1
        assert not archive_dir.exists()

    def test_cleanup_archive_missing_returns_zero(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        count = utils.cleanup_archive(kb, 'src/doc.txt')
        assert count == 0
```

Add `import hashlib` at the top of `test_safety_locks.py` if not already present.

Run:
```bash
cd llm-wiki-design
pytest tests/test_safety_locks.py::TestArchive -v
```

Expected: FAIL with `AttributeError: module 'utils' has no attribute 'archive_page'`.

- [ ] **Step 2: Implement `archive_page` and `cleanup_archive` in `utils.py`**

In `llm-wiki-design/scripts/utils.py`, add after `read_index_locked`:

```python
def archive_page(kb_path: Path, filename: str, source_rel_path: str) -> Path:
    """Move a knowledge page to .archive/ instead of deleting."""
    src = safe_resolve_path(kb_path, filename)
    archive_dir = kb_path / '.archive' / hashlib.sha256(source_rel_path.encode()).hexdigest()[:16]
    archive_dir.mkdir(parents=True, exist_ok=True)
    dst = archive_dir / filename
    if dst.exists():
        dst.unlink()
    shutil.move(str(src), str(dst))
    return dst


def cleanup_archive(kb_path: Path, source_rel_path: str) -> int:
    """Remove archived pages for a source file after successful re-ingest."""
    archive_dir = kb_path / '.archive' / hashlib.sha256(source_rel_path.encode()).hexdigest()[:16]
    if not archive_dir.exists():
        return 0
    count = 0
    for f in archive_dir.iterdir():
        f.unlink()
        count += 1
    archive_dir.rmdir()
    return count
```

- [ ] **Step 3: Run tests**

Run:
```bash
cd llm-wiki-design
pytest tests/test_safety_locks.py::TestArchive -v
```

Expected: 4 tests PASS.

- [ ] **Step 4: Run full test suite**

Run:
```bash
cd llm-wiki-design
pytest tests/ -v
```

Expected: All tests PASS.

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design
git add scripts/utils.py tests/test_safety_locks.py
git commit -m "feat(utils): add archive_page and cleanup_archive for .archive/ backup"
```

---

### Task 5: Integrate `.archive/` Backup into `--delete-pages` and `--complete`

**Files:**
- Modify: `llm-wiki-design/scripts/ingest_helper.py`
- Test: `llm-wiki-design/tests/test_scripts_integration.py`

**Context:** Replace `page_path.unlink()` with `utils.archive_page()` in `delete_pages()`. Call `utils.cleanup_archive()` in `mark_complete()` after successful validation and index update.

- [ ] **Step 1: Refactor `delete_pages` to use `index_transaction` and archive instead of unlink**

Replace the entire `delete_pages()` function body in `llm-wiki-design/scripts/ingest_helper.py` with:

```python
def delete_pages(rel_path: str, knowledge_space: str):
    """Delete knowledge pages associated with a source file for stale re-ingest."""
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

            # Always reset ingest state (idempotent)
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

    print(f"Archived {deleted} page(s) for {rel_path}. Ready for re-ingest.")
    return 0
```

- [ ] **Step 2: Modify `mark_complete` to clean up archive**

In `llm-wiki-design/scripts/ingest_helper.py`, in `mark_complete()`, after the index write (`utils.atomic_write_json(index_path, index)`) and before the return, add:

```python
    # Clean up archived pages for this source file
    try:
        cleaned = utils.cleanup_archive(kb_path, rel_path)
        if cleaned:
            print(f"  Cleaned up {cleaned} archived page(s)")
    except Exception as e:
        print(f"  ⚠ Warning: failed to clean up archive: {e}")
```

- [ ] **Step 3: Update existing integration test assertion**

In `llm-wiki-design/tests/test_scripts_integration.py`, the test `test_ingest_path_traversal_delete_pages` (line 130) currently expects returncode 0. It does not assert on deletion method, so no change needed.

The test `test_ingest_delete_pages_resets_status` (line 91) also only checks status, not deletion method — no change needed.

Add a new integration test at the end of `TestIngest`:

```python
    def test_delete_pages_archives_instead_of_deleting(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Fake an ingested state
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'abc-doc.md', 'heading': '# Doc'}]
        (kb / 'abc-doc.md').write_text('# Doc\n\ncontent')
        (kb / 'work-index.json').write_text(json.dumps(index))

        result = run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))
        assert result.returncode == 0

        # Page should be archived, not deleted
        assert not (kb / 'abc-doc.md').exists()
        archive_dir = kb / '.archive'
        assert archive_dir.exists()
        archived = list(archive_dir.rglob('abc-doc.md'))
        assert len(archived) == 1
        assert archived[0].read_text() == '# Doc\n\ncontent'

    def test_complete_cleans_archive(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Fake an ingested state
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'new'
        index['files']['doc.txt']['ingested_at'] = None
        index['files']['doc.txt']['ingested_hash'] = None
        index['files']['doc.txt']['knowledge_pages'] = []
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Pre-populate archive
        import hashlib
        archive_dir = kb / '.archive' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        archive_dir.mkdir(parents=True)
        (archive_dir / 'old-page.md').write_text('# Old\n')

        # Create a new knowledge page and complete
        (kb / 'new-page.md').write_text('---\nsummary: test\n---\n\n# New Page\n')
        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"new-page.md","heading":"# New Page"}]', str(kb))
        assert result.returncode == 0
        assert not archive_dir.exists()
        assert (kb / 'new-page.md').exists()
```

- [ ] **Step 4: Run integration tests**

Run:
```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest -v
```

Expected: All tests PASS, including the new archive test.

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py tests/test_scripts_integration.py
git commit -m "feat(ingest_helper): archive pages on --delete-pages, cleanup on --complete"
```

---

### Task 6: Add Operation Lock File APIs to `utils.py`

**Files:**
- Modify: `llm-wiki-design/scripts/utils.py`
- Test: `llm-wiki-design/tests/test_safety_locks.py`

**Context:** Lightweight JSON lock files in `knowledge_space/.locks/` indicate an in-progress operation. If the process crashes, the lock remains, signaling an interrupted operation. `list_stale_locks` checks whether the stored PID is still alive.

- [ ] **Step 1: Write failing tests for op-lock APIs**

Append to `llm-wiki-design/tests/test_safety_locks.py`:

```python
class TestOpLock:
    def test_acquire_op_lock_creates_file(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        lock_file = utils.acquire_op_lock(kb, 'doc.txt', 'delete-pages', pages=['a.md'])
        assert lock_file.exists()
        data = json.loads(lock_file.read_text())
        assert data['op'] == 'delete-pages'
        assert data['rel_path'] == 'doc.txt'
        assert data['pages'] == ['a.md']
        assert 'pid' in data

    def test_acquire_duplicate_raises(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        utils.acquire_op_lock(kb, 'doc.txt', 'delete-pages')
        with pytest.raises(RuntimeError, match='already in progress'):
            utils.acquire_op_lock(kb, 'doc.txt', 'complete')

    def test_release_op_lock_removes_file(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        utils.acquire_op_lock(kb, 'doc.txt', 'delete-pages')
        utils.release_op_lock(kb, 'doc.txt')
        lock_dir = kb / '.locks'
        assert len(list(lock_dir.glob('*.json'))) == 0

    def test_list_stale_locks_detects_dead_pid(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        lock_file = utils.acquire_op_lock(kb, 'doc.txt', 'delete-pages')
        # Simulate dead PID by editing the lock file
        data = json.loads(lock_file.read_text())
        data['pid'] = 999999  # unlikely to exist
        lock_file.write_text(json.dumps(data))

        locks = utils.list_stale_locks(kb)
        assert len(locks) == 1
        assert locks[0]['process_alive'] is False
        assert locks[0]['op'] == 'delete-pages'

    def test_list_stale_locks_empty_when_none(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        assert utils.list_stale_locks(kb) == []
```

Run:
```bash
cd llm-wiki-design
pytest tests/test_safety_locks.py::TestOpLock -v
```

Expected: FAIL with `AttributeError: module 'utils' has no attribute 'acquire_op_lock'`.

- [ ] **Step 2: Implement op-lock APIs in `utils.py`**

In `llm-wiki-design/scripts/utils.py`, add after `cleanup_archive`:

```python
def acquire_op_lock(kb_path: Path, rel_path: str, op: str, pages: list = None) -> Path:
    """Create an operation lock file. Raises if one already exists."""
    lock_dir = kb_path / '.locks'
    lock_dir.mkdir(parents=True, exist_ok=True)
    lock_file = lock_dir / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    if lock_file.exists():
        try:
            existing = json.loads(lock_file.read_text())
        except (json.JSONDecodeError, UnicodeDecodeError):
            raise RuntimeError(
                f"Lock file for '{rel_path}' is corrupted. "
                f"Clear it manually: {lock_file}"
            )
        raise RuntimeError(
            f"Operation '{existing['op']}' on '{rel_path}' is already in progress "
            f"(started at {existing['started_at']}). Finish or clear it first."
        )
    lock_data = {
        'op': op,
        'rel_path': rel_path,
        'started_at': datetime.now().isoformat(),
        'pid': os.getpid(),
        'pages': pages or [],
    }
    with open(lock_file, 'w', encoding='utf-8') as f:
        json.dump(lock_data, f, indent=2)
    return lock_file


def release_op_lock(kb_path: Path, rel_path: str) -> None:
    """Delete the operation lock file."""
    lock_file = kb_path / '.locks' / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    try:
        if lock_file.exists():
            lock_file.unlink()
    except OSError:
        pass


def list_stale_locks(kb_path: Path) -> list:
    """Return lock files for operations that may have been interrupted."""
    lock_dir = kb_path / '.locks'
    if not lock_dir.exists():
        return []
    locks = []
    for f in lock_dir.glob('*.json'):
        try:
            data = json.loads(f.read_text())
        except (json.JSONDecodeError, UnicodeDecodeError, OSError):
            continue
        pid = data.get('pid')
        if pid is None:
            data['process_alive'] = False
        else:
            try:
                os.kill(pid, 0)
                data['process_alive'] = True
            except PermissionError:
                data['process_alive'] = True
            except (OSError, ProcessLookupError):
                data['process_alive'] = False
        locks.append(data)
    return locks
```

Also add `from datetime import datetime` to the imports at the top of `utils.py` if not already present. It is already imported in `ingest_helper.py` but not in `utils.py`.

- [ ] **Step 3: Run tests**

Run:
```bash
cd llm-wiki-design
pytest tests/test_safety_locks.py::TestOpLock -v
```

Expected: 5 tests PASS.

- [ ] **Step 4: Run full test suite**

Run:
```bash
cd llm-wiki-design
pytest tests/ -v
```

Expected: All tests PASS.

- [ ] **Step 5: Commit**

```bash
cd llm-wiki-design
git add scripts/utils.py tests/test_safety_locks.py
git commit -m "feat(utils): add acquire_op_lock, release_op_lock, list_stale_locks"
```

---

### Task 7: Integrate Op-Locks into State-Mutating Operations

**Files:**
- Modify: `llm-wiki-design/scripts/ingest_helper.py`
- Test: `llm-wiki-design/tests/test_scripts_integration.py`

**Context:** `delete_pages` and `mark_complete` must acquire an op-lock at the start and release it at the end (success or failure). `lint_knowledge_space` must report stale locks (dead PID) as `STALE_LOCK` issues.

- [ ] **Step 1: Add op-locks to `delete_pages`**

`delete_pages` was already refactored to use `index_transaction` in Task 5. Now add op-lock acquisition/release inside the transaction.

Replace the `delete_pages()` function body in `llm-wiki-design/scripts/ingest_helper.py` with:

```python
def delete_pages(rel_path: str, knowledge_space: str):
    """Delete knowledge pages associated with a source file for stale re-ingest."""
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

            # Acquire operation lock first (before any mutations)
            try:
                utils.acquire_op_lock(
                    kb_path, rel_path, 'delete-pages',
                    pages=[p['filename'] for p in old_pages]
                )
            except RuntimeError as e:
                print(f"ERROR: {e}")
                return 1

            try:
                # Reset ingest state (idempotent)
                entry['knowledge_pages'] = []
                entry['status'] = 'new'
                entry['ingested_at'] = None
                entry['ingested_hash'] = None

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
            finally:
                utils.release_op_lock(kb_path, rel_path)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    print(f"Archived {deleted} page(s) for {rel_path}. Ready for re-ingest.")
    return 0
```

- [ ] **Step 2: Refactor `mark_complete` to use `index_transaction` and acquire/release op-lock**

Replace the entire `mark_complete()` function body in `llm-wiki-design/scripts/ingest_helper.py` with:

```python
def mark_complete(rel_path: str, pages_json: str, knowledge_space: str):
    """Mark a file as successfully ingested with its knowledge pages."""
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

    try:
        with utils.index_transaction(index_path, timeout=30.0) as index:
            if rel_path not in index['files']:
                print(f"ERROR: '{rel_path}' not found in work-index.")
                return 1

            entry = index['files'][rel_path]
            if entry.get('status') == 'deleted':
                print(f"ERROR: Cannot mark deleted file as ingested: {rel_path}")
                return 1

            # Acquire operation lock
            try:
                utils.acquire_op_lock(
                    kb_path, rel_path, 'complete',
                    pages=[p['filename'] for p in pages]
                )
            except RuntimeError as e:
                print(f"ERROR: {e}")
                return 1

            try:
                # Verify knowledge pages exist and are valid
                for p in pages:
                    try:
                        safe_path = utils.safe_resolve_path(kb_path, p['filename'])
                    except ValueError as e:
                        print(f"ERROR: Invalid filename (path traversal): {p['filename']} ({e})")
                        return 1

                    if not safe_path.exists():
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

                entry['ingested_at'] = datetime.now().isoformat()
                entry['ingested_hash'] = entry.get('hash', '')
                entry['status'] = 'current'
                entry['knowledge_pages'] = pages
            finally:
                utils.release_op_lock(kb_path, rel_path)
    except TimeoutError as e:
        print(f"ERROR: {e}")
        return 1
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    # Clean up archived pages for this source file (outside transaction)
    try:
        cleaned = utils.cleanup_archive(kb_path, rel_path)
        if cleaned:
            print(f"  Cleaned up {cleaned} archived page(s)")
    except Exception as e:
        print(f"  ⚠ Warning: failed to clean up archive: {e}")

    print(f"Marked as ingested: {rel_path}")
    print(f"  Knowledge pages: {len(pages)}")
    for p in pages:
        print(f"    - {p['heading']} → {p['filename']}")
    return 0
```

- [ ] **Step 3: Add stale lock detection to `lint_knowledge_space`**

In `llm-wiki-design/scripts/ingest_helper.py`, in `lint_knowledge_space()`, after the orphan-pages check and before the duplicate-headings check, add:

```python
    # 2b. Check for stale operation locks
    for lock in utils.list_stale_locks(kb_path):
        if not lock.get('process_alive', True):
            issues.append(
                f"STALE_LOCK: {lock['op']} on {lock['rel_path']} "
                f"(started at {lock['started_at']}, pid {lock['pid']})"
            )
```

- [ ] **Step 4: Add integration tests for op-locks**

Append to `llm-wiki-design/tests/test_scripts_integration.py` inside `TestIngest`:

```python
    def test_delete_pages_prevents_duplicate_op(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Fake an ingested state
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'abc-doc.md', 'heading': '# Doc'}]
        (kb / 'abc-doc.md').write_text('# Doc\n\ncontent')
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Manually create a lock file to simulate in-progress operation
        lock_dir = kb / '.locks'
        lock_dir.mkdir()
        import hashlib
        lock_file = lock_dir / f"{hashlib.sha256(b'doc.txt').hexdigest()[:16]}.json"
        lock_file.write_text(json.dumps({
            'op': 'complete',
            'rel_path': 'doc.txt',
            'started_at': '2024-01-01T00:00:00',
            'pid': 999999,
            'pages': []
        }))

        result = run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))
        assert result.returncode == 1
        assert 'already in progress' in result.stdout

    def test_complete_releases_lock(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'new', 'converted_path': None, 'knowledge_pages': []}
        }}))
        (kb / 'page.md').write_text('---\nsummary: test\n---\n\n# Page\n')

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"page.md","heading":"# Page"}]', str(kb))
        assert result.returncode == 0

        # Lock file should be gone
        lock_dir = kb / '.locks'
        assert not any(lock_dir.glob('*.json')) if lock_dir.exists() else True

    def test_lint_reports_stale_lock(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {}}))

        # Create a stale lock file with dead PID
        lock_dir = kb / '.locks'
        lock_dir.mkdir()
        import hashlib
        lock_file = lock_dir / f"{hashlib.sha256(b'doc.txt').hexdigest()[:16]}.json"
        lock_file.write_text(json.dumps({
            'op': 'delete-pages',
            'rel_path': 'doc.txt',
            'started_at': '2024-01-01T00:00:00',
            'pid': 999999,
            'pages': []
        }))

        result = run_script('ingest_helper.py', '--lint', str(kb))
        assert result.returncode == 1
        assert 'STALE_LOCK' in result.stdout
        assert 'delete-pages' in result.stdout
```

- [ ] **Step 5: Run integration tests**

Run:
```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest -v
```

Expected: All tests PASS.

- [ ] **Step 6: Run full test suite**

Run:
```bash
cd llm-wiki-design
pytest tests/ -v
```

Expected: All tests PASS.

- [ ] **Step 7: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py tests/test_scripts_integration.py
git commit -m "feat(ingest_helper): integrate op-locks into delete-pages, complete, and lint"
```

---

### Task 8: Add Recovery CLI Commands

**Files:**
- Modify: `llm-wiki-design/scripts/ingest_helper.py`
- Test: `llm-wiki-design/tests/test_scripts_integration.py`

**Context:** Human-facing recovery commands to list/clear stale locks and list/restore archived pages. These are not part of normal Agent workflow.

- [ ] **Step 1: Add recovery functions to `ingest_helper.py`**

Add these functions before `main()` in `llm-wiki-design/scripts/ingest_helper.py`:

```python
def list_locks(knowledge_space: str):
    """List all operation locks, marking stale ones."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    locks = utils.list_stale_locks(kb_path)
    if not locks:
        print("No operation locks found.")
        return 0
    print(f"{'='*60}")
    print(f"OPERATION LOCKS: {knowledge_space}")
    print(f"{'='*60}")
    for lock in locks:
        status = 'STALE' if not lock.get('process_alive') else 'ACTIVE'
        print(f"  [{status}] {lock['op']} on {lock['rel_path']}")
        print(f"           started: {lock['started_at']}  pid: {lock['pid']}")
        if lock.get('pages'):
            print(f"           pages: {', '.join(lock['pages'])}")
    print(f"{'='*60}")
    return 0


def clear_lock(rel_path: str, knowledge_space: str):
    """Clear a stale operation lock manually."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    lock_file = kb_path / '.locks' / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    if not lock_file.exists():
        print(f"No lock found for: {rel_path}")
        return 0
    utils.release_op_lock(kb_path, rel_path)
    if lock_file.exists():
        print(f"ERROR: Could not clear lock for: {rel_path}")
        return 1
    print(f"Cleared lock for: {rel_path}")
    return 0


def list_archive(rel_path: str, knowledge_space: str):
    """List archived pages for a source file."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    import hashlib
    archive_dir = kb_path / '.archive' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]
    if not archive_dir.exists():
        print(f"No archive found for: {rel_path}")
        return 0
    files = list(archive_dir.iterdir())
    print(f"Archived pages for {rel_path}:")
    for f in files:
        print(f"  - {f.name}")
    return 0


def restore_archive(rel_path: str, knowledge_space: str):
    """Restore archived pages for a source file back to knowledge_space."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    import hashlib
    archive_dir = kb_path / '.archive' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]
    if not archive_dir.exists():
        print(f"No archive found for: {rel_path}")
        return 1
    restored = 0
    for f in archive_dir.iterdir():
        dst = kb_path / f.name
        if dst.exists():
            dst.unlink()
        shutil.move(str(f), str(dst))
        restored += 1
    archive_dir.rmdir()
    print(f"Restored {restored} page(s) for: {rel_path}")
    return 0
```

- [ ] **Step 2: Wire recovery commands into `main()`**

In `llm-wiki-design/scripts/ingest_helper.py`, in `main()`, add new `elif` branches before the final `else`:

After the `--delete-pages` block and before the final `else`:

```python
    elif cmd == '--list-locks':
        if len(sys.argv) > 2:
            knowledge_space = sys.argv[2]
        return list_locks(knowledge_space)

    elif cmd == '--clear-lock':
        if len(sys.argv) < 3:
            print("Usage: python ingest_helper.py --clear-lock <relative-path> [knowledge_space]")
            return 1
        rel_path = sys.argv[2]
        if len(sys.argv) > 3:
            knowledge_space = sys.argv[3]
        return clear_lock(rel_path, knowledge_space)

    elif cmd == '--list-archive':
        if len(sys.argv) < 3:
            print("Usage: python ingest_helper.py --list-archive <relative-path> [knowledge_space]")
            return 1
        rel_path = sys.argv[2]
        if len(sys.argv) > 3:
            knowledge_space = sys.argv[3]
        return list_archive(rel_path, knowledge_space)

    elif cmd == '--restore-archive':
        if len(sys.argv) < 3:
            print("Usage: python ingest_helper.py --restore-archive <relative-path> [knowledge_space]")
            return 1
        rel_path = sys.argv[2]
        if len(sys.argv) > 3:
            knowledge_space = sys.argv[3]
        return restore_archive(rel_path, knowledge_space)
```

Also update the module docstring to include the new commands. Replace the docstring at the top of the file:

Old docstring (lines 1-25):
```python
"""Helper for the ingest workflow in simplified flat architecture.

Usage:
    # Generate report for a specific file (heading structure + stats)
    python ingest_helper.py --report <relative-path> <knowledge_space>

    # Generate report for all new/stale files
    python ingest_helper.py --report-all <knowledge_space>

    # Mark a file as ingested after Agent completes promotion
    python ingest_helper.py --complete <relative-path> --pages '<json>' <knowledge_space>
    python ingest_helper.py --complete <relative-path> --pages @pages.json <knowledge_space>

    # Rebuild index.md from work-index.json
    python ingest_helper.py --build-index <knowledge_space>

    # Lint knowledge_space
    python ingest_helper.py --lint <knowledge_space>

    # Suggest a filename for a heading
    python ingest_helper.py --suggest-name --heading '<heading>' [--source <path>] [--knowledge-space <path>]

    # Delete old knowledge pages for a source file (stale re-ingest)
    python ingest_helper.py --delete-pages <relative-path> <knowledge_space>
"""
```

New docstring:
```python
"""Helper for the ingest workflow in simplified flat architecture.

Usage:
    # Generate report for a specific file (heading structure + stats)
    python ingest_helper.py --report <relative-path> <knowledge_space>

    # Generate report for all new/stale files
    python ingest_helper.py --report-all <knowledge_space>

    # Mark a file as ingested after Agent completes promotion
    python ingest_helper.py --complete <relative-path> --pages '<json>' <knowledge_space>
    python ingest_helper.py --complete <relative-path> --pages @pages.json <knowledge_space>

    # Rebuild index.md from work-index.json
    python ingest_helper.py --build-index <knowledge_space>

    # Lint knowledge_space
    python ingest_helper.py --lint <knowledge_space>

    # Suggest a filename for a heading
    python ingest_helper.py --suggest-name --heading '<heading>' [--source <path>] [--knowledge-space <path>]

    # Delete old knowledge pages for a source file (stale re-ingest)
    python ingest_helper.py --delete-pages <relative-path> <knowledge_space>

    # Recovery commands
    python ingest_helper.py --list-locks [knowledge_space]
    python ingest_helper.py --clear-lock <relative-path> [knowledge_space]
    python ingest_helper.py --list-archive <relative-path> [knowledge_space]
    python ingest_helper.py --restore-archive <relative-path> [knowledge_space]
"""
```

- [ ] **Step 3: Add integration tests for recovery commands**

Append to `llm-wiki-design/tests/test_scripts_integration.py` inside `TestIngest`:

```python
    def test_list_locks_shows_stale_lock(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        lock_dir = kb / '.locks'
        lock_dir.mkdir()
        import hashlib
        lock_file = lock_dir / f"{hashlib.sha256(b'doc.txt').hexdigest()[:16]}.json"
        lock_file.write_text(json.dumps({
            'op': 'delete-pages',
            'rel_path': 'doc.txt',
            'started_at': '2024-01-01T00:00:00',
            'pid': 999999,
            'pages': ['a.md']
        }))

        result = run_script('ingest_helper.py', '--list-locks', str(kb))
        assert result.returncode == 0
        assert 'STALE' in result.stdout
        assert 'delete-pages' in result.stdout

    def test_clear_lock_removes_lock_file(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        lock_dir = kb / '.locks'
        lock_dir.mkdir()
        import hashlib
        lock_file = lock_dir / f"{hashlib.sha256(b'doc.txt').hexdigest()[:16]}.json"
        lock_file.write_text(json.dumps({
            'op': 'delete-pages',
            'rel_path': 'doc.txt',
            'started_at': '2024-01-01T00:00:00',
            'pid': 999999,
            'pages': []
        }))

        result = run_script('ingest_helper.py', '--clear-lock', 'doc.txt', str(kb))
        assert result.returncode == 0
        assert not lock_file.exists()

    def test_restore_archive_moves_files_back(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        import hashlib
        archive_dir = kb / '.archive' / hashlib.sha256(b'doc.txt').hexdigest()[:16]
        archive_dir.mkdir(parents=True)
        (archive_dir / 'abc-doc.md').write_text('# Doc\n')

        result = run_script('ingest_helper.py', '--restore-archive', 'doc.txt', str(kb))
        assert result.returncode == 0
        assert (kb / 'abc-doc.md').exists()
        assert not archive_dir.exists()
```

- [ ] **Step 4: Run integration tests**

Run:
```bash
cd llm-wiki-design
pytest tests/test_scripts_integration.py::TestIngest -v
```

Expected: All tests PASS.

- [ ] **Step 5: Run full test suite**

Run:
```bash
cd llm-wiki-design
pytest tests/ -v
```

Expected: All tests PASS.

- [ ] **Step 6: Commit**

```bash
cd llm-wiki-design
git add scripts/ingest_helper.py tests/test_scripts_integration.py
git commit -m "feat(ingest_helper): add recovery CLI commands --list-locks, --clear-lock, --list-archive, --restore-archive"
```

---

## Self-Review Checklist

**1. Spec coverage:**
- Issue 3.4 (file locking) → Tasks 1, 2, 3
- Issue 3.5 (`.archive` backup) → Tasks 4, 5
- Issue 3.1 (intermediate state via op-locks) → Tasks 6, 7
- Recovery CLI → Task 8
- Lint integration for stale locks → Task 7, Step 3
- All spec requirements are covered.

**2. Placeholder scan:**
- No "TBD", "TODO", "implement later", "fill in details"
- No vague "add appropriate error handling"
- No "Similar to Task N" — each task is self-contained
- Every code step contains actual code
- Every test step contains actual test code
- Every run step contains exact command and expected output

**3. Type consistency:**
- `atomic_write_json(path, data, timeout=30.0)` — signature consistent across all tasks; uses companion `.json.lock` file
- `read_index_locked(path, timeout=30.0)` — signature consistent; uses companion `.json.lock` file
- `archive_page(kb_path, filename, source_rel_path)` — consistent
- `cleanup_archive(kb_path, source_rel_path)` — consistent
- `acquire_op_lock(kb_path, rel_path, op, pages=None)` — consistent
- `release_op_lock(kb_path, rel_path)` — consistent
- `list_stale_locks(kb_path)` — consistent
- Hash function uses `hashlib.sha256(...).hexdigest()[:16]` everywhere
- `fcntl` imported with `try/except ImportError` for Windows compatibility
- `TimeoutError` handled in all CLI scripts (`scan.py`, `convert.py`, `ingest_helper.py`)
