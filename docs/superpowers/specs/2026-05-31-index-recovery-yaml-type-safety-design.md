# Index Recovery & YAML Type Safety Design

> **Scope:** Fix two remaining P1 issues from review report (issue 3.12: work-index corruption recovery, issue 1.7: YAML type pollution).
> **Target date:** 2026-05-31
> **Issues addressed:** 3.12 (work-index corruption recovery), 1.7 (YAML type pollution in frontmatter fields)

---

## 1. Problem Summary

### 1.1 Issue 3.12 — work-index 损坏重建后三重不一致

**File:** `scripts/scan.py`, lines 334-345

When `work-index.json` is corrupted (invalid JSON), `scan.py` deletes it and rebuilds an empty index. After rebuild:

1. **work-index** says all files are `new` (never ingested)
2. **Disk** already contains knowledge pages from previous ingest cycles
3. **index.md** may still reference the old pages

These three sources of truth diverge. There is **no reverse recovery logic** — the system cannot scan existing `.md` files in `knowledge_space/` and reconstruct the `knowledge_pages` → `source_rel_path` mapping from the `source` frontmatter field.

**Impact:** Users lose ingest history. Previously ingested files appear as "new" even though their knowledge pages exist on disk. Agent may re-ingest and create duplicates.

**Suggested fix:** Add `--recover-index` CLI command that scans all `.md` files in `knowledge_space/`, parses their frontmatter `source` field, and reconstructs the `knowledge_pages` entries in `work-index.json`.

### 1.2 Issue 1.7 — YAML frontmatter 类型污染

**File:** `scripts/extract_frontmatter.py`, multiple locations

`utils.extract_frontmatter()` already validates that the parsed YAML is a `dict` and returns `{"_parse_error": ...}` otherwise. However, it does **not** enforce the runtime types of individual fields. When a user writes:

```yaml
---
summary:
  key: value
---
```

YAML parses `summary` as a nested `dict`. Code paths that call `.lower()` on it crash:

```python
# extract_frontmatter.py:236-237
summary = fm.get('summary', '').lower()   # AttributeError on dict
```

Affected code paths:
- `cmd_summarize()` — line 186: `fm.get('summary', '')`
- `cmd_search()` — line 236-237: `fm.get('summary', '').lower()`
- `cmd_search()` — line 258: `'summary': fm.get('summary', '')`
- `cmd_related()` — line 307: `'summary': result['frontmatter'].get('summary', '')`

**Impact:** A single malformed knowledge page crashes `--search` and `--summarize` for the entire knowledge space. The error is an unhandled `AttributeError`, not a graceful degradation.

**Suggested fix:** Coerce frontmatter field values to their expected types at extraction time. `summary` → `str()`, `tags` → `list[str]`, `related` → `list[str]`.

---

## 2. Design Overview

Two independent fixes with no shared state or ordering dependency:

| Fix | Solves | Location | Priority |
|-----|--------|----------|----------|
| **`--recover-index` command** | Issue 3.12 — orphan knowledge pages after index corruption | `scripts/ingest_helper.py` + `scripts/utils.py` | P1 |
| **Frontmatter field type coercion** | Issue 1.7 — `AttributeError` on non-string fields | `scripts/extract_frontmatter.py` + `scripts/utils.py` | P1 |

---

## 3. Detailed Design

### 3.1 `--recover-index` Command (Issue 3.12)

#### 3.1.1 Approach

Scan all `*.md` files in `knowledge_space/` (excluding `index.md` and hidden files). For each file:
1. Parse frontmatter
2. Extract the `source` field — this is the relative path of the original source (format: `md-cache/{work_rel_path}` per `SKILL.md`)
3. Derive the `work_space` relative path by stripping the `md-cache/` prefix if present
4. Validate the derived path is within `work_space`
5. Build a reverse map: `source_rel_path → list of knowledge page dicts`
6. Update `work-index.json`: for each source file found, populate `knowledge_pages` and derive `status` from hash comparison

For source files **not found** on disk (orphan pages whose source was deleted):
- Set `status = 'deleted'` — the source is gone, but knowledge pages remain
- Preserve existing `hash`/`size`/`last_modified` if entry already exists; use sentinel values (`''`, `0`, `''`) for brand-new entries

For pages with **no `source` field** or **empty/whitespace-only `source`**:
- Record as unlinked pages (reported but not linked to any index entry)

For pages with **unparseable frontmatter**:
- Record as skipped (reported in skipped count)

#### 3.1.2 Frontmatter `source` Field

Knowledge pages written by the Agent include a `source` field in their YAML frontmatter. Per `SKILL.md` / `design.md`, the format is:

```yaml
---
source: md-cache/projects/proposal.md
summary: Overview of the system architecture
---
```

The `source` value is the `converted_path` (md-cache relative path). The recovery algorithm derives the work_space relative path by:
1. Taking the `source` value as-is
2. If it starts with `md-cache/`, strip that prefix
3. The remainder is the candidate `work_rel_path`
4. Validate with `safe_resolve_path(work_path, work_rel_path)`

**Edge case:** If the `source` value does not start with `md-cache/`, use it directly as the candidate `work_rel_path`. This handles any future format changes defensively.

#### 3.1.3 Recovery Algorithm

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
            pass  # Will be handled by index_transaction fallback below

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
        # Use index version 2 (matches scan.py INDEX_VERSION)
        index['version'] = 2
        if not isinstance(index.get('files'), dict):
            index['files'] = {}

        for source_rel_path, (pages, src_file, src_exists, original_source) in resolved.items():
            # Determine converted_path: use original_source if it starts with md-cache/, else derive
            if original_source.startswith('md-cache/'):
                converted_path = original_source
            else:
                # convert.py always uses .md extension for cached files
                converted_path = f'md-cache/{Path(source_rel_path).with_suffix(".md").as_posix()}'

            if source_rel_path in index['files']:
                entry = index['files'][source_rel_path]
                entry['knowledge_pages'] = pages
                # Repair missing converted_path if we can derive it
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
                        print(f"  ⚠ Warning: could not hash {source_rel_path}: {e}")
                        # Conservative: source exists but we can't verify hash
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

#### 3.1.4 CLI Integration

Add `import glob` to `ingest_helper.py` imports (needed for `glob.escape()` in extension resolution).

Add to `ingest_helper.py` `main()` function:

```python
elif cmd == '--recover-index':
    if len(sys.argv) > 2:
        knowledge_space = sys.argv[2]
    return recover_index(knowledge_space)
```

Update the module-level docstring to include:
```python
    # Recover work-index.json from existing knowledge pages
    python ingest_helper.py --recover-index [knowledge_space]
```

**Note:** `work_space` is derived from `$WIKI_PATH` (consistent with existing commands like `mark_complete`). `knowledge_space` is the sole optional positional argument, consistent with the existing CLI pattern.

**Safety:** This command uses `utils.index_transaction()` for atomic read-modify-write with file locking. If the transaction fails, the old index remains intact. The algorithm only mutates `work-index.json`; no knowledge pages are modified.

**Post-recovery:** After `--recover-index` completes, run `--build-index` to regenerate `index.md` from the recovered index. The recovery command prints a reminder to do so.

#### 3.1.5 Scan.py Compatibility

`scan.py` clears `knowledge_pages` when resetting an entry to `status='new'` (lines 288-291 and 296-298). Recovery creates entries with `status='new'` but populated `knowledge_pages`. To prevent `scan.py` from destroying recovered mappings on the next run, modify `scan.py`:

**`scan.py` (search for `entry['knowledge_pages'] = []` pattern, approximately line 287-291):**
```python
# Before (deleted-restore branch):
else:
    entry['status'] = 'new'
    entry['knowledge_pages'] = []
    entry['ingested_at'] = None
    entry['ingested_hash'] = None

# After:
else:
    entry['status'] = 'new'
    # Don't clear existing knowledge_pages — they may have been recovered
    entry['ingested_at'] = None
    entry['ingested_hash'] = None
```

**`scan.py` (search for `entry['knowledge_pages'] = []` pattern, approximately line 295-298):**
```python
# Before (hash-mismatch branch):
else:
    entry['status'] = 'new'
    entry['knowledge_pages'] = []
    entry['ingested_at'] = None
    entry['ingested_hash'] = None

# After:
else:
    entry['status'] = 'new'
    # Don't clear existing knowledge_pages — they may have been recovered
    entry['ingested_at'] = None
    entry['ingested_hash'] = None
```

**`scan.py` (search for `entry['knowledge_pages'] = []` pattern, approximately line 305-309):**
```python
# Before (hash-match deleted-restore branch):
else:
    entry['status'] = 'new'
    entry['knowledge_pages'] = []
    entry['ingested_at'] = None
    entry['ingested_hash'] = None

# After:
else:
    entry['status'] = 'new'
    # Don't clear existing knowledge_pages — they may have been recovered
    entry['ingested_at'] = None
    entry['ingested_hash'] = None
```

This is safe: `scan.py` normally creates entries with `knowledge_pages=[]`, so the common case is unchanged. It only protects pages that legitimately exist (from recovery or manual creation).

#### 3.1.6 Edge Cases

| Scenario | Handling |
|----------|----------|
| Knowledge page has no frontmatter | Skip (treat as unparseable), log to skipped |
| Knowledge page has frontmatter but no `source` | Record as unlinked |
| `source` field is not a string (e.g., dict, int) | Record as unlinked |
| `source` field is empty string | Record as unlinked |
| `source` starts with `md-cache/` | Strip prefix, use remainder as work_rel_path |
| `source` does not start with `md-cache/` | Use as-is as work_rel_path |
| Multiple pages point to the same `source` | All linked to that source entry |
| Source file exists but not in index | Create new index entry with `status='new'` |
| Source file deleted but in index | Update existing entry, `status='deleted'` |
| Source file deleted and not in index | Create new entry, `status='deleted'`, sentinel values |
| `work-index.json` does not exist | Create fresh index with recovered entries |
| `work-index.json` is corrupted JSON | Catch `json.JSONDecodeError`, start fresh |
| Frontmatter parse error | Skip page, log to skipped |
| Source path escapes `work_space` (path traversal) | Skip page, log to skipped |
| Cannot read knowledge page (permission/encoding) | Skip page, log to skipped |
| `work_space` does not exist or is not a directory | Print error, return exit code 1 |
| `work-index.json` is valid JSON but not a dict (e.g., `[]`) | Reinitialize to `{}`, continue recovery |
| Existing index entry has missing `converted_path` | Repair with derived path if available |
| Existing index entry has `ingested_hash=None` but source exists | Set `status='stale'` (conservative: hash history lost) |
| Cannot hash source file (permission/OSError) | Print warning, set `status='stale'` for existing entries |
| Another process holds index lock | Catch `TimeoutError`, print error, return exit code 1 |
| Knowledge page is a symlink / unsafe file | Skip, reported in skipped count |
| `source` is whitespace-only string | Record as unlinked (stripped before validation) |

**Known Limitations:**
- Extension resolution (Step 2) uses `{stem}.*` glob. Source files without extensions (e.g., `Makefile`) cannot be matched and will be treated as deleted. This only affects files that `convert.py` would not have converted anyway.
- `scan.py` line numbers referenced in §3.1.5 are approximate; implementer should search for `entry['knowledge_pages'] = []` pattern.

---

### 3.2 Frontmatter Field Type Coercion (Issue 1.7)

#### 3.2.1 Approach

Add a centralized function `coerce_frontmatter_field(fm: dict, field: str, expected_type: type, default=None)` in `utils.py` that safely extracts and coerces frontmatter fields. All consumers use this function instead of raw `fm.get()`.

#### 3.2.2 Coercion Rules

| Field | Expected Type | Coercion Rule | Invalid Input Handling |
|-------|---------------|---------------|------------------------|
| `summary` | `str` | `str(value)[:500]` | dict/list → `str()`; `None` → `''` |
| `tags` | `list[str]` | `[str(t) for t in value]` | str → `[value]`; dict → `[]`; `None` → `[]` |
| `related` | `list[str]` | `[str(r) for r in value if isinstance(r, str)]` | str → `[value]`; dict/int → `[]`; `None` → `[]` |

**Note on `related`:** Related links must be valid filenames. Non-string values (int, dict, null) are filtered out, not cast to strings. This is stricter than `tags` because a numeric "related link" is never meaningful.

Length limit on `summary`: truncate to 500 characters to prevent accidentally storing massive text in a field meant for a brief description.

#### 3.2.3 API Changes

Add to `scripts/utils.py`:

```python
def coerce_frontmatter_field(fm: dict, field: str, expected_type, default=None, filter_strings: bool = False):
    """Safely extract and coerce a frontmatter field to the expected type.

    Returns `default` if the field is missing or cannot be coerced.
    For `list` type:
      - By default, filters out None and casts remaining items to strings.
      - If `filter_strings=True`, filters to `isinstance(item, str)` only
        (used for `related` where non-string values are never meaningful).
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

#### 3.2.4 Consumer Updates

Update all `fm.get('summary', '')` and similar calls in `extract_frontmatter.py`:

**`cmd_summarize()` — lines 185-189:**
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

**`cmd_search()` — lines 236-237:**
```python
# Before:
summary = fm.get('summary', '').lower()

# After:
summary = utils.coerce_frontmatter_field(fm, 'summary', str, default='').lower()
```

**`cmd_search()` — line 241-242 (tags):**
```python
# Before:
tags = [t.lower() for t in fm.get('tags', [])]

# After:
tags = [t.lower() for t in utils.coerce_frontmatter_field(fm, 'tags', list, default=[])]
```

**`cmd_search()` — line 246-247 (related):**
```python
# Before:
related = [r.lower() for r in fm.get('related', [])]

# After:
related = [r.lower() for r in utils.coerce_frontmatter_field(fm, 'related', list, default=[], filter_strings=True)]
```

**`cmd_search()` — line 258:**
```python
# Before:
'summary': fm.get('summary', '') if fm else '',

# After:
'summary': utils.coerce_frontmatter_field(fm, 'summary', str, default=''),
```

**`cmd_related()` — line 307 (summary):**
```python
# Before:
'summary': result['frontmatter'].get('summary', '') if result['frontmatter'] else '',

# After:
'summary': utils.coerce_frontmatter_field(
    result['frontmatter'], 'summary', str, default=''
),
```

**`cmd_related()` — line 312 (related):**
```python
# Before:
related = fm.get('related', []) if fm else []
# ... later:
if isinstance(related, list):
    for r in related:
        ...

# After:
related = utils.coerce_frontmatter_field(fm, 'related', list, default=[], filter_strings=True)
# Remove the now-redundant `if isinstance(related, list):` guard —
# coercion guarantees a list. The inner `if isinstance(r, str)` check
# can also be removed since `filter_strings=True` ensures all items are strings.
```

**`_extract_summary_from_page()` in `ingest_helper.py` — lines 438-444:**
```python
# Before:
if fm and isinstance(fm, dict):
    summary = fm.get('summary', '')
    if isinstance(summary, str):
        summary = summary.strip().replace('\n', ' ')
        ...

# After:
if fm and isinstance(fm, dict):
    summary = utils.coerce_frontmatter_field(fm, 'summary', str, default='')
    if summary:
        summary = summary.strip().replace('\n', ' ')
        ...
```

**`merge_preserved_frontmatter()` in `utils.py` — lines 731-735:**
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
        # Don't truncate during merge — truncation is display-time only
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

**`lint_knowledge_space()` in `ingest_helper.py` — line 588:**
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

#### 3.2.5 Backward Compatibility

- Existing well-formed knowledge pages are unaffected — `str('hello')` returns `'hello'`.
- Malformed pages now gracefully degrade instead of crashing the entire command.
- The coercion is **lossy** for dict values: `{'key': 'value'}` becomes `"{'key': 'value'}"`. This is acceptable because a dict in these fields is always a user error.
- **`merge_preserved_frontmatter` behavior change:** Malformed fields in archived pages (e.g., `tags: {a: 1}`) are now coerced before merging. If coercion results in `[]`, the field is effectively dropped from the new page instead of being copied verbatim. This prevents propagating type pollution across re-ingest cycles.
- **`merge_preserved_frontmatter` null handling:** `None` values in preserved fields (e.g., `tags: null`) are now dropped during merge. Previously they were copied verbatim.
- **`merge_preserved_frontmatter` truncation:** `summary` fields longer than 500 chars are preserved during merge **if they are already strings**. Non-string summaries (e.g., dicts) are coerced and truncated during merge.

---

## 4. Interaction Diagram

### 4.1 `--recover-index` Workflow

```
User: work-index.json corrupted → delete it → run scan.py
Scan: rebuilds empty index, all files marked 'new'
User: runs --recover-index
  1. Scan knowledge_space/*.md
  2. Parse frontmatter → extract 'source' field
  3. Derive work_rel_path (strip md-cache/ prefix if present)
  4. Validate path with safe_resolve_path()
  5. Build reverse map: work_rel_path → [page dicts]
  6. For each source:
     - If source file exists on disk:
         - Compare hash → status = 'current' or 'stale'
     - If source file deleted:
         - status = 'deleted'
  7. Write updated work-index.json (atomic)
  8. Report: N recovered, M orphans, K skipped
```

### 4.2 Type Coercion in `--search`

```
User: --search "architecture"
  1. Iterate all visible .md files
  2. load_page() → extract_frontmatter()
  3. coerce_frontmatter_field(fm, 'summary', str, '')
     - If summary is dict → str(dict) → string, no crash
  4. .lower() on string → safe
  5. match_func() → search proceeds normally
```

---

## 5. Testing Strategy

### 5.1 `--recover-index` Tests

- **Test: recover from missing index**
  - Create knowledge pages with `source: md-cache/doc.md` frontmatter
  - Ensure work-index.json does not exist
  - Run `--recover-index`
  - Assert: work-index.json created with `knowledge_pages` linked, `status='new'`, `ingested_at=None`

- **Test: recover from corrupted index**
  - Create knowledge pages with valid frontmatter
  - Write invalid JSON to work-index.json
  - Run `--recover-index`
  - Assert: recovery succeeds, fresh index created

- **Test: recover deleted source**
  - Create knowledge page with `source: md-cache/deleted.md`
  - Ensure `deleted.md` does not exist in work_space
  - Run `--recover-index`
  - Assert: entry created with `status='deleted'`, sentinel values for hash/size

- **Test: unlinked pages (no source field)**
  - Create knowledge page without `source` field
  - Run `--recover-index`
  - Assert: page reported as unlinked, no index entry created for it

- **Test: unlinked pages (empty source)**
  - Create knowledge page with `source: ""`
  - Run `--recover-index`
  - Assert: page reported as unlinked

- **Test: unlinked pages (whitespace-only source)**
  - Create knowledge page with `source: "   "`
  - Run `--recover-index`
  - Assert: page reported as unlinked (stripped before validation)

- **Test: unlinked pages (non-string source)**
  - Create knowledge page with `source: 42`
  - Run `--recover-index`
  - Assert: page reported as unlinked

- **Test: path traversal in source field**
  - Create knowledge page with `source: ../../../etc/passwd`
  - Run `--recover-index`
  - Assert: page skipped with warning, no crash

- **Test: multiple pages per source**
  - Create 3 knowledge pages all with `source: md-cache/doc.md`
  - Run `--recover-index`
  - Assert: all 3 linked to same source entry

- **Test: hash mismatch → stale status**
  - Create knowledge page with `source: md-cache/doc.md`
  - Modify `doc.md` after creating the knowledge page
  - Run `--recover-index`
  - Assert: entry has `status='stale'`

- **Test: source without md-cache prefix**
  - Create knowledge page with `source: doc.md` (no prefix)
  - Run `--recover-index`
  - Assert: correctly resolves to `work_space/doc.md`

- **Test: frontmatter parse error**
  - Create knowledge page with invalid YAML frontmatter
  - Run `--recover-index`
  - Assert: page skipped, reported in skipped count

- **Test: recover converted file (docx)**
  - Create work file `projects/report.docx`
  - Create knowledge page with `source: md-cache/projects/report.md` (md-cache extension differs)
  - Run `--recover-index`
  - Assert: correctly resolves to `work_space/projects/report.docx`, `status='new'`, `converted_path='md-cache/projects/report.md'`

- **Test: ambiguous converted file candidates**
  - Create work files `projects/report.docx` and `projects/report.pdf` (same stem)
  - Create knowledge page with `source: md-cache/projects/report.md`
  - Run `--recover-index`
  - Assert: page skipped due to ambiguity, reported in skipped count

- **Test: work_space does not exist**
  - Remove or rename `work_space` directory
  - Run `--recover-index`
  - Assert: returns exit code 1 with error message

- **Test: index is valid JSON but not a dict**
  - Write `[]` (JSON array) to work-index.json
  - Run `--recover-index`
  - Assert: recovery succeeds, fresh dict index created

- **Test: existing deleted entry recovered with matching hash**
  - Create index entry with `status='deleted'`, source file exists and hash matches `ingested_hash`
  - Create knowledge page for that source
  - Run `--recover-index`
  - Assert: entry `status='current'`

- **Test: existing entry with `ingested_hash=None` but source exists**
  - Create index entry with `status='new'`, `ingested_hash=None`, source file exists
  - Create knowledge page for that source
  - Run `--recover-index`
  - Assert: entry `status='stale'` (conservative: hash history lost)

- **Test: scan preserves recovered knowledge_pages on hash change**
  - Create source file `doc.txt` with hash H1
  - Create knowledge page with `source: md-cache/doc.txt`
  - Run `--recover-index` → entry has `status='new'`, `knowledge_pages` populated
  - Modify source file to hash H2
  - Run `scan.py`
  - Assert: `knowledge_pages` preserved, `status='new'`, hash updated to H2

- **Test: recovery followed by scan (hash-match deleted source)**
  - Create a deleted source entry with `ingested_hash=None`, source file exists and hash matches
  - Run `--recover-index`
  - Run `scan.py`
  - Assert: `knowledge_pages` preserved, status remains `stale` (conservative: hash history lost)

- **Test: unsafe file (symlink) skipped**
  - Create a symlink named `bad.md` in knowledge_space pointing outside the directory
  - Run `--recover-index`
  - Assert: symlink skipped, reported in skipped count

- **Test: hash failure for new source creates stale entry**
  - Create source file with restrictive permissions (unreadable)
  - Create knowledge page for that source
  - Run `--recover-index`
  - Assert: entry created with `status='stale'`, sentinel values

- **Test: duplicate original_source resolves to same work_rel_path**
  - Create knowledge pages with `source: md-cache/doc.md` and `source: doc.md`
  - Run `--recover-index`
  - Assert: both pages linked to same source entry (pages accumulated)

### 5.2 Type Coercion Tests

- **Test: dict summary**
  - Create page with `summary: {key: value}`
  - Run `--search` with any keyword
  - Assert: no crash, summary treated as string `"{'key': 'value'}"`

- **Test: int summary**
  - Create page with `summary: 42`
  - Run `--summarize`
  - Assert: summary displayed as `"42"`

- **Test: boolean summary**
  - Create page with `summary: true`
  - Run `--summarize`
  - Assert: summary displayed as `"True"`

- **Test: float summary**
  - Create page with `summary: 3.14`
  - Run `--search`
  - Assert: summary displayed as `"3.14"`

- **Test: dict tags**
  - Create page with `tags: {a: 1}`
  - Run `--search` matching a tag
  - Assert: no crash, tags treated as empty list `[]`

- **Test: string tags**
  - Create page with `tags: "python"` (not a list)
  - Run `--search` matching tag
  - Assert: tags treated as `["python"]`

- **Test: list of mixed types in tags**
  - Create page with `tags: [python, 42, null]`
  - Run `--search`
  - Assert: tags = `["python", "42"]` (null filtered, int cast to str)

- **Test: dict related**
  - Create page with `related: {a: 1}`
  - Run `--related`
  - Assert: no crash, related treated as empty list `[]`

- **Test: list of mixed types in related**
  - Create page with `related: [page1.md, 42, null]`
  - Run `--related`
  - Assert: related = `["page1.md"]` (non-strings filtered out)

- **Test: string related**
  - Create page with `related: "page1.md"` (not a list)
  - Run `--related`
  - Assert: related treated as `["page1.md"]`

- **Test: coerce on dict-valued summary in valid frontmatter**
  - Create page with valid YAML frontmatter but `summary: {key: value}`
  - Run `--search`
  - Assert: no crash, summary treated as string

- **Test: summary truncation**
  - Create page with `summary: "a" * 1000`
  - Run `--summarize`
  - Assert: summary is truncated to 500 characters

### 5.3 Unit Tests for `coerce_frontmatter_field`

- **Test: non-dict input returns default**
  - `coerce_frontmatter_field(None, 'summary', str, '') == ''`
  - `coerce_frontmatter_field([], 'tags', list, []) == []`
  - `coerce_frontmatter_field("not-a-dict", 'summary', str, '') == ''`

- **Test: missing field returns default**
  - `coerce_frontmatter_field({}, 'summary', str, '') == ''`
  - `coerce_frontmatter_field({}, 'tags', list, []) == []`

- **Test: None value returns default**
  - `coerce_frontmatter_field({'summary': None}, 'summary', str, '') == ''`

- **Test: dict value coerced to string**
  - `coerce_frontmatter_field({'summary': {'key': 'val'}}, 'summary', str, '') == "{'key': 'val'}"`

- **Test: list of mixed types in tags**
  - `coerce_frontmatter_field({'tags': ['a', 42, None]}, 'tags', list, []) == ['a', '42']`

- **Test: list with non-strings in related (filter_strings=True)**
  - `coerce_frontmatter_field({'related': ['page.md', 42, None]}, 'related', list, [], filter_strings=True) == ['page.md']`

- **Test: all-None list coerces to empty**
  - `coerce_frontmatter_field({'tags': [None, None]}, 'tags', list, []) == []`
  - `coerce_frontmatter_field({'related': [None, None]}, 'related', list, [], filter_strings=True) == []`

- **Test: merge_preserved_frontmatter drops null summary**
  - Archive a page with `summary: null`
  - Run re-ingest with `--complete` where Agent did not write a summary
  - Assert: new page has no `summary` field — null was dropped instead of copied verbatim

---

## 6. Rollout Plan

| Order | Task | File(s) | Est. Effort |
|-------|------|---------|-------------|
| 1 | Add `coerce_frontmatter_field()` to `utils.py` | `utils.py` | 20 min |
| 2 | Update all frontmatter field consumers in `extract_frontmatter.py` | `extract_frontmatter.py` | 20 min |
| 3 | Add type coercion tests | `tests/test_utils.py` | 30 min |
| 4 | Add `recover_index()` function to `ingest_helper.py` | `ingest_helper.py` | 1h |
| 5 | Add `--recover-index` CLI handler in `main()` | `ingest_helper.py` | 10 min |
| 6 | Add recovery + scan compatibility tests | `tests/test_scripts_integration.py` | 1.5h |
| | **Total** | | **~3.5–4h** |

---

## 7. Backwards Compatibility

- **Existing `work-index.json` format** — unchanged.
- **Existing knowledge pages** — type coercion is transparent for well-formed pages.
- **`--recover-index`** — additive command, no changes to existing workflows.
- **Malformed pages** — previously crashed; now degrade gracefully.
- **Sentinel values for deleted entries** — `''` for hash/last_modified, `0` for size. Downstream code that assumes non-null values may need updating; the spec uses these for brand-new deleted entries only.
