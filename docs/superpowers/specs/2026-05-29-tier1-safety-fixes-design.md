# Tier-1 Safety Fixes Design

> **Scope:** Fix the top 3 critical issues from `docs/review/final-review.md` that prevent data loss and workflow recovery.
> **Target week:** 2026-05-29
> **Issues addressed:** 3.4 (file locking), 3.5 (`.archive` backup), 3.1 (intermediate state via op-locks)

---

## 1. Problem Summary

### 1.1 Issue 3.4 — No file locking on `work-index.json`

Multiple Agent sessions can read `work-index.json`, modify it in memory, and write back independently. The last writer wins, silently discarding earlier changes.

**Example race:**
```
Agent A reads index → marks file X complete → writes index_A
Agent B reads index → marks file Y complete → writes index_B
Result: file X's completion is lost
```

### 1.2 Issue 3.5 — `--delete-pages` performs physical deletion without backup

When `--delete-pages` runs, it calls `page_path.unlink()`. If the Agent crashes after deletion but before writing new pages, the previously ingested knowledge is permanently gone. There is no snapshot, no `.archive/`, no rollback.

### 1.3 Issue 3.1 — No intermediate states in the state machine

The system only has 4 terminal states: `new`, `current`, `stale`, `deleted`. There is no way to distinguish:
- "Agent has started `--delete-pages` but not yet finished"
- "Agent has deleted old pages but not yet written new ones"
- "Agent has written new pages but not yet called `--complete`"

Any crash in the multi-step ingest flow leaves the system in an unrecoverable ambiguous state.

---

## 2. Design Overview

We implement three independent safety mechanisms that work together:

| Mechanism | Solves | Location |
|-----------|--------|----------|
| **File lock on `work-index.json`** | Issue 3.4 (race condition) | `utils.atomic_write_json`, all scripts that read/write index |
| **`.archive/` backup directory** | Issue 3.5 (physical deletion) | `ingest_helper.py --delete-pages` |
| **`.locks/` operation lock files** | Issue 3.1 (intermediate state) | All state-mutating operations |

These three mechanisms are **orthogonal**: each can be implemented and tested independently. The file lock prevents concurrent writes; the `.archive/` provides recovery; the `.locks/` files provide crash-state inference.

---

## 3. Detailed Design

### 3.1 File Lock (Issue 3.4)

#### 3.1.1 Approach

Use `fcntl.flock` on `work-index.json` for exclusive locking during reads and writes. This is a blocking lock: if another process holds the lock, the caller waits (with a timeout).

#### 3.1.2 API Changes

Add to `scripts/utils.py`:

```python
def atomic_write_json(path: Path, data: dict, timeout: float = 30.0) -> None:
    """Atomically write JSON with exclusive file locking and tmp cleanup."""
    tmp_path = path.with_suffix('.json.tmp')
    fd = None
    try:
        with open(path, 'a') as lock_f:
            # Acquire exclusive lock (blocking, with timeout via alarm/select)
            fcntl.flock(lock_f.fileno(), fcntl.LOCK_EX)
            with open(tmp_path, 'w', encoding='utf-8') as f:
                json.dump(data, f, indent=2, ensure_ascii=False)
            os.replace(str(tmp_path), str(path))
    except Exception:
        if tmp_path.exists():
            tmp_path.unlink()
        raise
    finally:
        if fd is not None:
            try:
                fcntl.flock(fd, fcntl.LOCK_UN)
            except OSError:
                pass
```

Add `read_index_locked` for readers:

```python
def read_index_locked(path: Path, timeout: float = 30.0) -> dict:
    """Read work-index.json with shared lock."""
    with open(path, 'r', encoding='utf-8') as f:
        fcntl.flock(f.fileno(), fcntl.LOCK_SH)
        try:
            return json.load(f)
        finally:
            fcntl.flock(f.fileno(), fcntl.LOCK_UN)
```

#### 3.1.3 Rollout

Replace all direct `json.load`/`json.dump` of `work-index.json` with the locked versions:
- `scan.py` — read existing + write updated
- `convert.py` — read existing + write updated
- `ingest_helper.py` — read existing + write updated (all commands)
- `extract_frontmatter.py` — read-only, use shared lock (optional)
- `status.py` — read-only, use shared lock (optional)

#### 3.1.4 Lock Strategy

- **Shared lock (`LOCK_SH`)** for read-only operations (status, extract, build-index)
- **Exclusive lock (`LOCK_EX`)** for read-modify-write operations (scan, convert, ingest)

This allows concurrent reads while ensuring only one writer at a time.

#### 3.1.5 Timeout Handling

If a lock cannot be acquired within `timeout` seconds (default 30s), raise `TimeoutError` with a clear message:
```
ERROR: Another process is holding the work-index lock. Try again later.
```

---

### 3.2 `.archive/` Backup (Issue 3.5)

#### 3.2.1 Approach

When `--delete-pages` runs, instead of `unlink()`, move files to `knowledge_space/.archive/`. On successful `--complete`, clean up the corresponding archived pages.

#### 3.2.2 Directory Structure

```
knowledge_space/
├── .archive/
│   └── {rel_path_hash}/           # one subdir per source file
│       ├── abc-doc.md             # old knowledge pages
│       └── def-notes.md
```

Use a hash of the source `rel_path` as the archive subdirectory name (to avoid filesystem issues with long paths).

#### 3.2.3 API Changes

Add to `scripts/utils.py`:

```python
def archive_page(kb_path: Path, filename: str, source_rel_path: str) -> Path:
    """Move a knowledge page to .archive/ instead of deleting."""
    src = safe_resolve_path(kb_path, filename)
    archive_dir = kb_path / '.archive' / hashlib.sha256(source_rel_path.encode()).hexdigest()[:16]
    archive_dir.mkdir(parents=True, exist_ok=True)
    dst = archive_dir / filename
    if dst.exists():
        dst.unlink()  # overwrite if already archived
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

#### 3.2.4 Changes to `--delete-pages`

In `ingest_helper.py:delete_pages()`:
1. For each knowledge page, call `utils.archive_page(kb_path, filename, rel_path)` instead of `page_path.unlink()`
2. Set status to `pending_delete` (see §3.3) or `new`
3. Write updated index

#### 3.2.5 Changes to `--complete`

In `ingest_helper.py:mark_complete()`:
1. After successful validation and index update, call `utils.cleanup_archive(kb_path, rel_path)` to remove old backups
2. If `--complete` fails, archived pages remain in `.archive/` for manual recovery

#### 3.2.6 Recovery Workflow

If `--delete-pages` succeeded but `--complete` never ran (Agent crash):
```bash
# List archived pages for a source file
python scripts/ingest_helper.py --list-archive doc.txt

# Restore archived pages
python scripts/ingest_helper.py --restore-archive doc.txt
```

These are **optional convenience commands** for manual recovery. The primary safety guarantee is that pages are in `.archive/`, not `/dev/null`.

---

### 3.3 Operation Lock Files (Issue 3.1)

#### 3.3.1 Approach

Instead of expanding the state machine (which adds cognitive load to Agents), use lightweight **lock files** in `knowledge_space/.locks/` to indicate "an operation is in progress on this file". Each lock file is a small JSON containing operation metadata. If the process crashes, the lock file remains, signaling an interrupted operation.

#### 3.3.2 Lock File Schema

```json
{
  "op": "delete-pages",
  "rel_path": "projects/proposal.md",
  "started_at": "2026-05-29T14:30:00",
  "pid": 12345,
  "pages": ["abc-overview.md", "def-tech.md"]
}
```

#### 3.3.3 Lock File Lifecycle

```
Operation starts  →  create .locks/{rel_path_hash}.json
Operation succeeds →  delete .locks/{rel_path_hash}.json
Operation fails    →  delete .locks/{rel_path_hash}.json
Operation crashes  →  .locks/{rel_path_hash}.json remains
```

#### 3.3.4 API Changes

Add to `scripts/utils.py`:

```python
def acquire_op_lock(kb_path: Path, rel_path: str, op: str, pages: list = None) -> Path:
    """Create an operation lock file. Raises if one already exists."""
    lock_dir = kb_path / '.locks'
    lock_dir.mkdir(parents=True, exist_ok=True)
    lock_file = lock_dir / f"{hashlib.sha256(rel_path.encode()).hexdigest()[:16]}.json"
    if lock_file.exists():
        existing = json.loads(lock_file.read_text())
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
    if lock_file.exists():
        lock_file.unlink()


def list_stale_locks(kb_path: Path) -> list:
    """Return lock files for operations that may have been interrupted."""
    lock_dir = kb_path / '.locks'
    if not lock_dir.exists():
        return []
    locks = []
    for f in lock_dir.glob('*.json'):
        data = json.loads(f.read_text())
        # If PID is dead, the operation was interrupted
        try:
            os.kill(data.get('pid', 0), 0)
            data['process_alive'] = True
        except (OSError, ProcessLookupError):
            data['process_alive'] = False
        locks.append(data)
    return locks
```

#### 3.3.5 Integration Points

**`--delete-pages`:**
1. `acquire_op_lock(kb_path, rel_path, 'delete-pages', pages=[...])`
2. Move pages to `.archive/`
3. Update index (status → `new`)
4. `release_op_lock(kb_path, rel_path)`

**`--complete`:**
1. `acquire_op_lock(kb_path, rel_path, 'complete', pages=[...])`
2. Validate and write new pages
3. Update index (status → `current`)
4. `cleanup_archive(kb_path, rel_path)`
5. `release_op_lock(kb_path, rel_path)`

**`--lint`:**
1. Call `list_stale_locks(kb_path)`
2. Report any lock files with dead PIDs as `STALE_LOCK` issues

#### 3.3.6 Recovery Commands

Add optional CLI commands to `ingest_helper.py`:

```bash
# List interrupted operations
python scripts/ingest_helper.py --list-locks

# Clear a stale lock (after manual recovery)
python scripts/ingest_helper.py --clear-lock <relative-path>

# List archived pages for recovery
python scripts/ingest_helper.py --list-archive <relative-path>
```

These are human-facing recovery tools, not part of the normal Agent workflow.

---

## 4. Interaction Between the Three Mechanisms

```
Agent: --delete-pages doc.txt
  1. acquire_op_lock(kb_path, "doc.txt", "delete-pages")
     → creates .locks/{hash}.json
  2. archive_page(kb_path, "abc-doc.md", "doc.txt")
     → moves to .archive/{hash}/abc-doc.md
  3. update index: status="new", knowledge_pages=[]
     → atomic_write_json with fcntl.LOCK_EX
  4. release_op_lock(kb_path, "doc.txt")
     → deletes .locks/{hash}.json

Agent crash between step 3 and 4:
  → .locks/{hash}.json remains
  → --lint reports "STALE_LOCK: delete-pages on doc.txt (interrupted)"
  → .archive/{hash}/abc-doc.md is still recoverable

Agent: --complete doc.txt --pages '[...]'
  1. acquire_op_lock(kb_path, "doc.txt", "complete")
  2. validate new pages
  3. update index: status="current", knowledge_pages=[...]
     → atomic_write_json with fcntl.LOCK_EX
  4. cleanup_archive(kb_path, "doc.txt")
     → removes .archive/{hash}/
  5. release_op_lock(kb_path, "doc.txt")
```

**Key invariant:** If a lock file exists for `rel_path`, no other operation on that `rel_path` can start. If the lock file is stale (PID dead), the file is still locked until a human clears it.

---

## 5. Testing Strategy

### 5.1 File Lock Tests

- **Test: concurrent writers** — Two processes try to `--complete` different files simultaneously; both succeed sequentially, not by overwriting.
- **Test: reader during write** — Process A holds exclusive lock on write; Process B tries to read with shared lock; B waits.
- **Test: timeout** — Hold a lock in a subprocess; main process tries to write with 1s timeout; expect `TimeoutError`.

### 5.2 Archive Tests

- **Test: delete-pages archives** — `--delete-pages` moves files to `.archive/` instead of deleting.
- **Test: complete cleans archive** — After `--complete`, archived pages are removed.
- **Test: crash recovery** — Simulate crash after delete-pages; verify pages exist in `.archive/` and can be listed.

### 5.3 Op-Lock Tests

- **Test: lock prevents duplicate operation** — Try `--delete-pages` twice; second attempt raises.
- **Test: stale lock detection** — Create lock file with dead PID; `--lint` reports `STALE_LOCK`.
- **Test: lock released on success** — After `--complete`, lock file is gone.

---

## 6. Rollout Plan

| Order | Task | File(s) | Est. Effort |
|-------|------|---------|-------------|
| 1 | Add file lock APIs to `utils.py` | `utils.py` | 1h |
| 2 | Update all index writes to use locked API | `scan.py`, `convert.py`, `ingest_helper.py` | 2h |
| 3 | Add `.archive/` APIs to `utils.py` | `utils.py` | 1h |
| 4 | Integrate archive into `--delete-pages` and `--complete` | `ingest_helper.py` | 2h |
| 5 | Add op-lock APIs to `utils.py` | `utils.py` | 1h |
| 6 | Integrate op-locks into state-mutating ops | `ingest_helper.py` | 2h |
| 7 | Add recovery CLI commands | `ingest_helper.py` | 2h |
| 8 | Write tests for all three mechanisms | `tests/` | 4h |
| | **Total** | | **~15h** |

---

## 7. Backwards Compatibility

- **Existing `work-index.json` format** — unchanged. The lock file and archive directory are additive.
- **Existing Agent workflows** — unchanged. The new mechanisms are transparent (Agent doesn't need to know about locks or archives).
- **Recovery commands** — optional human-facing tools, not required for normal operation.

---

## 8. Open Decisions

| Decision | Options | Default |
|----------|---------|---------|
| Lock timeout | 30s / 60s / configurable | 30s |
| Archive retention | forever / 30 days / until `--complete` | until `--complete` |
| Stale lock auto-clear | yes (after N hours) / no (manual only) | no (manual only) |
