# Fix 3.15: Deleted Files' Knowledge Pages Out of Sync Across Two Index Layers

## Background

When a source work file is deleted, `scan.py` marks the corresponding entry in `work-index.json` as `status: 'deleted'`. However, the knowledge pages (`.md` files in `knowledge_space/`) are **not** automatically removed from disk.

This creates an inconsistency between two "index layers":

- **`build_index` (index.md)**: Reads from `work-index.json` and skips entries with `status == 'deleted'`. Deleted files' knowledge pages do **not** appear in `index.md`.
- **`extract_frontmatter.py` (`--summarize`, `--search`, `--all`, `--related`)**: Directly scans `*.md` files on disk. Deleted files' knowledge pages **still** appear in query results.

This is documented as issue **3.15** in `docs/review/final-review.md`.

## Design Goal

Align `extract_frontmatter.py` query commands with `build_index` behavior: exclude knowledge pages whose source file is marked `deleted` in `work-index.json`.

Leave orphan pages (manually created `.md` files not tracked in `work-index.json`) untouched — they are a separate issue (5.8).

## Approach Selection

Three approaches were considered:

| Approach | Description | Pros | Cons |
|----------|-------------|------|------|
| **A. Query-layer filtering** (selected) | Filter results in `extract_frontmatter.py` by reading `work-index.json` | Minimal change, no data destruction, aligns with `build_index` | Small read overhead per query |
| B. Scan-layer auto-cleanup | Auto-archive knowledge pages when `scan.py` marks source as `deleted` | Fixes at source | Risk of silently destroying user-edited pages; conflates with stale re-ingest archive logic |
| C. Explicit GC command | Add `--gc-orphans` for manual cleanup | User-controlled | Inconsistency persists until user runs it |

**Selected: Approach A.** It directly eliminates the two-layer inconsistency with the smallest blast radius and zero risk of data loss.

## Detailed Design

### 1. New Helper Function

Add `_load_page_status_map(kb_path: Path) -> dict` to `scripts/extract_frontmatter.py`:

- Use `utils.read_index_locked()` to safely read `work-index.json`.
- Build a mapping: `{knowledge_page_filename: source_status}`.
- If a knowledge page filename is referenced by multiple source entries, **non-`deleted` status takes precedence** (conservative: never hide an active page).
- Return an empty dict on any error (missing index, corrupt JSON, timeout) — falls back to showing all pages for backward compatibility.

### 2. Modified Commands

Apply filtering to all four disk-scanning commands in `scripts/extract_frontmatter.py`:

| Command | Filter Point |
|---------|-------------|
| `--all` | Before `load_page()` in the disk scan loop |
| `--summarize` | Before `load_page()` in the disk scan loop |
| `--search` | Before `load_page()` in the disk scan loop |
| `--related` | Before `load_page()` in the BFS loop; also skip deleted pages when following `related` links |

### 3. Filtering Logic

```python
page_status = _load_page_status_map(kb_path)
for md_file in sorted(kb_path.glob('*.md')):
    if md_file.name == 'index.md':
        continue
    status = page_status.get(md_file.name)
    if status == 'deleted':
        continue    # Skip knowledge pages from deleted source files
    ...             # Process active and orphan pages normally
```

Result:
- Knowledge pages from `deleted` source files → **excluded**
- Knowledge pages from `new`/`current`/`stale` source files → **included**
- Orphan pages (not in `work-index.json` at all) → **included** (handled separately by 5.8)

### 4. Error Handling & Backward Compatibility

| Scenario | Behavior |
|----------|----------|
| `work-index.json` missing | Show all pages (empty status map) |
| `work-index.json` corrupted | Show all pages (empty status map) |
| `read_index_locked()` timeout | Show all pages (empty status map) |
| `work-index.json` has no `files` key | Show all pages (empty status map) |
| Page referenced by multiple entries, one deleted | Show it (non-deleted wins) |

## Testing Plan

Add the following test cases to the test suite:

1. **`test_summarize_excludes_deleted_pages`** — Create a knowledge page for a deleted source entry, run `--summarize`, assert the page is absent from output.
2. **`test_search_excludes_deleted_pages`** — Same setup, run `--search` with a keyword matching the deleted page, assert zero matches.
3. **`test_all_excludes_deleted_pages`** — Same setup, run `--all`, assert the page is not in the JSON array.
4. **`test_related_bfs_excludes_deleted_pages`** — Create an active page A with `related: [B.md]`, where B belongs to a deleted source; run `--related A.md`, assert B is not traversed.
5. **`test_active_pages_still_included`** — Verify normal (non-deleted) source files' knowledge pages still appear in all four commands.
6. **`test_orphan_pages_still_included`** — Create an orphan `.md` not tracked in `work-index.json`; verify it still appears in `--summarize` and `--search`.
7. **`test_missing_index_falls_back`** — Remove `work-index.json`, run `--summarize`, verify all pages are shown (backward compatibility).

## Edge Cases

- **Cross-reference to deleted pages**: If an active page's `related` frontmatter points to a deleted page, `--related` will not traverse to it. This is correct — the deleted page is effectively gone from the knowledge graph.
- **Staging pages**: Pages in `.staging/` are not in `knowledge_space/*.md`, so they are naturally excluded from `extract_frontmatter.py` commands.
- **Archive pages**: Pages in `.archive/` are not in `knowledge_space/*.md`, so they are naturally excluded.
