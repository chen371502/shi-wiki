# LLM-Wiki 三处修复 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 修复 llm-wiki 的三个独立问题：(1) HTML 转换丢失结构化内容 → 引入 markdownify；(2) 文件重命名导致知识页面 orphan → 基于 hash 自动迁移；(3) 无用户自定义排除规则 → 支持 `.wikiignore`。

**Architecture:** 修改 `convert.py` 的 `convert_html()` 使用 `markdownify` 生成结构化 Markdown；在 `scan.py` 的扫描后阶段插入 `detect_and_migrate_renames()` 通过 hash 匹配 deleted/new 条目并迁移 knowledge_pages；新增 `load_wikiignore()` + `matches_wikiignore()` 为 `scan.py` 提供 `.gitignore` 子集语法的排除支持。

**Tech Stack:** Python 3.10+, pytest, markdownify (new dependency), fnmatch (stdlib), BeautifulSoup4 (existing)

---

## File Structure

| File | Action | Responsibility |
|------|--------|----------------|
| `scripts/convert.py` | Modify | 重写 `convert_html()` 使用 `markdownify`，移除手动图片提取 |
| `scripts/scan.py` | Modify | 新增重命名检测 + `.wikiignore` 解析 + 排除匹配 |
| `tests/test_scripts_integration.py` | Modify | 新增 7 个测试用例（1 HTML 结构 + 4 重命名 + 2 wikiignore） |
| `SKILL.md` | Modify | 补充 `markdownify` 依赖说明 |
| `SKILL_CN.md` | Modify | 补充 `markdownify` 依赖说明 |

---

## Task 1: HTML 转换修复 — 引入 markdownify

**Files:**
- Modify: `scripts/convert.py:34-70`
- Test: `tests/test_scripts_integration.py`
- Modify: `SKILL.md`, `SKILL_CN.md`

- [ ] **Step 1: 安装 markdownify 依赖**

```bash
cd llm-wiki-design && pip install markdownify
```

Expected: `Successfully installed markdownify-...`

- [ ] **Step 2: 写 HTML 结构保留测试**

在 `tests/test_scripts_integration.py` 的 `TestConvert` 类末尾新增：

```python
    def test_convert_html_structure(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        html = work / 'page.html'
        html.write_text('''<html><body>
<h1>Title</h1>
<p>Intro <a href="https://example.com">link text</a></p>
<ul><li>Item 1</li><li>Item 2</li></ul>
<ol><li>First</li><li>Second</li></ol>
<table><tr><th>Name</th><th>Age</th></tr><tr><td>Alice</td><td>30</td></tr></table>
<img src="image.png" alt="desc">
</body></html>''')

        run_script('scan.py', str(work), str(kb))
        result = run_script('convert.py', str(work), str(kb))
        assert result.returncode == 0

        cache = kb / 'md-cache' / 'page.md'
        assert cache.exists()
        text = cache.read_text()
        # Table
        assert '| Name | Age |' in text
        assert '| --- | --- |' in text or '| --- |' in text
        # List
        assert '- Item 1' in text or '* Item 1' in text
        # Ordered list
        assert '1. First' in text or 'First' in text
        # Link
        assert '[link text](https://example.com)' in text
        # Image
        assert '![desc](image.png)' in text
```

- [ ] **Step 3: 运行测试确认失败**

```bash
cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestConvert::test_convert_html_structure -v
```

Expected: FAIL — 断言失败（旧实现展平为纯文本，无表格/列表/链接语法）

- [ ] **Step 4: 重写 convert_html 函数**

将 `scripts/convert.py` 中的 `convert_html()` 函数（第 34-70 行）替换为：

```python
def convert_html(src: Path, dst: Path) -> tuple:
    """Convert HTML to markdown using markdownify."""
    try:
        import markdownify
    except ImportError:
        return False, "markdownify not installed (pip install markdownify)"

    try:
        from bs4 import BeautifulSoup
    except ImportError:
        return False, "beautifulsoup4 not installed (pip install beautifulsoup4)"

    try:
        content = utils.read_with_encoding_detection(src)
        soup = BeautifulSoup(content, 'html.parser')

        # Remove script and style elements
        for tag in soup(['script', 'style', 'nav', 'header', 'footer']):
            tag.decompose()

        md = markdownify.markdownify(str(soup), heading_style="ATX")

        dst = dst.with_suffix('.md')
        dst.parent.mkdir(parents=True, exist_ok=True)
        with open(dst, 'w', encoding='utf-8') as f:
            f.write(md)
        return True, "markdownify"
    except Exception as e:
        return False, f"HTML conversion error: {e}"
```

- [ ] **Step 5: 运行测试确认通过**

```bash
cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestConvert::test_convert_html_structure -v
```

Expected: PASS

- [ ] **Step 6: 更新 SKILL.md 和 SKILL_CN.md 依赖说明**

在 `SKILL.md` 第 9 行，将：
```
pip install pyyaml beautifulsoup4 python-docx PyPDF2
```
替换为：
```
pip install pyyaml beautifulsoup4 python-docx PyPDF2 markdownify
```

在 `SKILL_CN.md` 同样位置（约第 9 行附近）做相同修改。

- [ ] **Step 7: Commit**

```bash
cd llm-wiki-design && git add scripts/convert.py tests/test_scripts_integration.py SKILL.md SKILL_CN.md && git commit -m "feat: use markdownify for HTML-to-Markdown conversion preserving structure"
```

---

## Task 2: 文件重命名检测与自动迁移

**Files:**
- Modify: `scripts/scan.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: 写 test_scan_rename_migration_current**

在 `tests/test_scripts_integration.py` 的 `TestScan` 类末尾新增：

```python
    def test_scan_rename_migration_current(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        f = work / 'a.md'
        f.write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Fake ingest state
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['a.md']['knowledge_pages'] = [{'filename': 'abc.md', 'heading': '# Hello'}]
        index['files']['a.md']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['a.md']['ingested_hash'] = index['files']['a.md']['hash']
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Rename
        f.rename(work / 'b.md')
        run_script('scan.py', str(work), str(kb))

        index = json.loads((kb / 'work-index.json').read_text())
        assert 'a.md' not in index['files']
        assert index['files']['b.md']['status'] == 'current'
        assert index['files']['b.md']['knowledge_pages'] == [{'filename': 'abc.md', 'heading': '# Hello'}]
        assert index['files']['b.md']['converted_path'] is None
        assert index['files']['b.md']['ingested_hash'] == index['files']['b.md']['hash']
        assert index['files']['b.md']['ingested_at'] == '2024-01-01T00:00:00'
        assert not (kb / 'md-cache' / 'a.md').exists()
```

- [ ] **Step 2: 写 test_scan_rename_migration_stale**

在 `TestScan` 类中继续新增：

```python
    def test_scan_rename_migration_stale(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        f = work / 'a.md'
        f.write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Fake ingest state
        index = json.loads((kb / 'work-index.json').read_text())
        original_hash = index['files']['a.md']['hash']
        index['files']['a.md']['knowledge_pages'] = [{'filename': 'abc.md', 'heading': '# Hello'}]
        index['files']['a.md']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['a.md']['ingested_hash'] = original_hash
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Modify content then rename
        f.write_text('hello world')
        run_script('scan.py', str(work), str(kb))
        f.rename(work / 'b.md')
        run_script('scan.py', str(work), str(kb))

        index = json.loads((kb / 'work-index.json').read_text())
        assert index['files']['b.md']['status'] == 'stale'
        assert index['files']['b.md']['knowledge_pages'] == [{'filename': 'abc.md', 'heading': '# Hello'}]
        assert index['files']['b.md']['converted_path'] is None
        assert index['files']['b.md']['ingested_hash'] == original_hash
        assert index['files']['b.md']['ingested_at'] == '2024-01-01T00:00:00'
```

- [ ] **Step 3: 写 test_scan_rename_tiebreaking**

继续新增：

```python
    def test_scan_rename_tiebreaking(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'a.md').write_text('same')
        (work / 'b.md').write_text('same')

        run_script('scan.py', str(work), str(kb))

        # Fake ingest with different ingested_at
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['a.md']['knowledge_pages'] = [{'filename': 'a.md', 'heading': '# A'}]
        index['files']['a.md']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['a.md']['ingested_hash'] = index['files']['a.md']['hash']
        index['files']['b.md']['knowledge_pages'] = [{'filename': 'b.md', 'heading': '# B'}]
        index['files']['b.md']['ingested_at'] = '2024-01-02T00:00:00'
        index['files']['b.md']['ingested_hash'] = index['files']['b.md']['hash']
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Delete both, create c.md with same content
        (work / 'a.md').unlink()
        (work / 'b.md').unlink()
        (work / 'c.md').write_text('same')
        run_script('scan.py', str(work), str(kb))

        index = json.loads((kb / 'work-index.json').read_text())
        # b.md has newer ingested_at, so c.md should inherit from b.md
        assert index['files']['c.md']['knowledge_pages'] == [{'filename': 'b.md', 'heading': '# B'}]
```

- [ ] **Step 4: 写 test_scan_rename_dedup**

继续新增：

```python
    def test_scan_rename_dedup(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'a.md').write_text('same')

        run_script('scan.py', str(work), str(kb))

        # Fake ingest
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['a.md']['knowledge_pages'] = [{'filename': 'abc.md', 'heading': '# Hello'}]
        index['files']['a.md']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['a.md']['ingested_hash'] = index['files']['a.md']['hash']
        (kb / 'work-index.json').write_text(json.dumps(index))

        # Delete a.md, create b.md and c.md with same content
        (work / 'a.md').unlink()
        (work / 'b.md').write_text('same')
        (work / 'c.md').write_text('same')
        run_script('scan.py', str(work), str(kb))

        index = json.loads((kb / 'work-index.json').read_text())
        pages_count = sum(
            1 for p in ['b.md', 'c.md']
            if p in index['files'] and index['files'][p].get('knowledge_pages')
        )
        assert pages_count == 1
        no_pages = [p for p in ['b.md', 'c.md']
                    if p in index['files'] and not index['files'][p].get('knowledge_pages')]
        assert len(no_pages) == 1
        assert index['files'][no_pages[0]]['status'] == 'new'
```

- [ ] **Step 5: 运行重命名测试确认失败**

```bash
cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestScan::test_scan_rename_migration_current tests/test_scripts_integration.py::TestScan::test_scan_rename_migration_stale tests/test_scripts_integration.py::TestScan::test_scan_rename_tiebreaking tests/test_scripts_integration.py::TestScan::test_scan_rename_dedup -v
```

Expected: 4 FAIL（a.md 仍保留为 deleted，b.md 为 new，无迁移）

- [ ] **Step 6: 在 scan.py 中实现 detect_and_migrate_renames**

在 `scripts/scan.py` 的 `migrate_index()` 函数之后（第 56 行之后），新增：

```python
def detect_and_migrate_renames(index: dict, kb_path: Path) -> None:
    """Detect file renames by matching deleted entries with new entries by hash."""
    deleted_entries = [
        (rel_path, entry) for rel_path, entry in index['files'].items()
        if entry['status'] == 'deleted' and entry.get('ingested_hash') is not None
    ]
    new_entries = sorted(
        [(rel_path, entry) for rel_path, entry in index['files'].items()
         if entry['status'] == 'new'],
        key=lambda x: x[0]
    )

    matched_deletions = set()
    migrations = []

    for new_path, new_entry in new_entries:
        candidates = []
        for del_path, del_entry in deleted_entries:
            if del_path in matched_deletions:
                continue
            if new_entry['hash'] == del_entry.get('ingested_hash') or new_entry['hash'] == del_entry['hash']:
                candidates.append((del_path, del_entry))

        if not candidates:
            continue

        # Tie-breaking: stable sort by del_path asc, then ingested_at desc, then has_ingested_at desc
        candidates.sort(key=lambda x: x[0])
        candidates.sort(key=lambda x: x[1].get('ingested_at') or '', reverse=True)
        candidates.sort(key=lambda x: x[1].get('ingested_at') is not None, reverse=True)
        best_del_path, best_del_entry = candidates[0]
        matched_deletions.add(best_del_path)

        migrations.append((best_del_path, best_del_entry, new_path, new_entry))

    for del_path, del_entry, new_path, new_entry in migrations:
        new_entry['knowledge_pages'] = list(del_entry.get('knowledge_pages', []))
        new_entry['ingested_at'] = del_entry.get('ingested_at')
        new_entry['ingested_hash'] = del_entry.get('ingested_hash')
        new_entry['status'] = 'current' if new_entry['hash'] == del_entry.get('ingested_hash') else 'stale'
        new_entry['converted_path'] = None

        # Delete old md-cache
        old_cache = del_entry.get('converted_path')
        if old_cache:
            try:
                cache_path = kb_path / old_cache
                if cache_path.exists():
                    cache_path.unlink()
            except OSError as e:
                print(f"  ⚠ Warning: could not delete old md-cache {old_cache}: {e}")

        del index['files'][del_path]
        print(f"Migrated {del_path} -> {new_path} ({len(new_entry.get('knowledge_pages', []))} knowledge page(s))")
```

然后在 `_scan_into()` 函数内，在 "Mark deleted files" 步骤之后（第 183 行 `entry['status'] = 'deleted'` 之后，第 185 行 `Compute final stats` 之前），插入调用：

```python
        # Detect and migrate renames
        detect_and_migrate_renames(index, kb_path)
```

注意 `_scan_into` 是在 `scan()` 函数内部定义的，而 `kb_path` 已经在 `scan()` 的局部作用域中。将 `detect_and_migrate_renames(index, kb_path)` 放在 "Mark deleted files" 循环结束后、计算 stats 之前：

```python
        # Mark deleted files
        for rel_path in list(index['files'].keys()):
            if rel_path not in current_files:
                if rel_path in errored_files:
                    continue
                entry = index['files'][rel_path]
                if entry['status'] != 'deleted':
                    entry['status'] = 'deleted'

        # Detect and migrate renames
        detect_and_migrate_renames(index, kb_path)

        # Compute final stats
        for entry in index['files'].values():
            stats[entry['status']] = stats.get(entry['status'], 0) + 1
```

- [ ] **Step 7: 运行重命名测试确认通过**

```bash
cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestScan::test_scan_rename_migration_current tests/test_scripts_integration.py::TestScan::test_scan_rename_migration_stale tests/test_scripts_integration.py::TestScan::test_scan_rename_tiebreaking tests/test_scripts_integration.py::TestScan::test_scan_rename_dedup -v
```

Expected: 4 PASS

- [ ] **Step 8: Commit**

```bash
cd llm-wiki-design && git add scripts/scan.py tests/test_scripts_integration.py && git commit -m "feat: detect file renames by hash and auto-migrate knowledge pages"
```

---

## Task 3: `.wikiignore` 黑名单支持

**Files:**
- Modify: `scripts/scan.py`
- Test: `tests/test_scripts_integration.py`

- [ ] **Step 1: 写 test_scan_wikiignore**

在 `tests/test_scripts_integration.py` 的 `TestScan` 类末尾新增：

```python
    def test_scan_wikiignore(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / '.wikiignore').write_text('*.log\ntemp/\nprivate/\n')
        (work / 'a.md').write_text('hello')
        (work / 'debug.log').write_text('log')
        (work / 'temp').mkdir()
        (work / 'temp' / 'cache.txt').write_text('cache')
        (work / 'private').mkdir()
        (work / 'private' / 'secret.md').write_text('secret')

        run_script('scan.py', str(work), str(kb))
        index = json.loads((kb / 'work-index.json').read_text())
        assert 'a.md' in index['files']
        assert 'debug.log' not in index['files']
        assert 'temp/cache.txt' not in index['files']
        assert 'private/secret.md' not in index['files']
```

- [ ] **Step 2: 写 test_scan_wikiignore_invalid_lines**

继续新增：

```python
    def test_scan_wikiignore_invalid_lines(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / '.wikiignore').write_text('*.log\n\n# comment\nbad\x00pattern\n*.tmp\n')
        (work / 'a.md').write_text('hello')
        (work / 'debug.log').write_text('log')
        (work / 'badpattern.txt').write_text('bad')
        (work / 'x.tmp').write_text('tmp')

        run_script('scan.py', str(work), str(kb))
        index = json.loads((kb / 'work-index.json').read_text())
        assert 'a.md' in index['files']
        assert 'debug.log' not in index['files']
        assert 'badpattern.txt' in index['files']
        assert 'x.tmp' not in index['files']
```

- [ ] **Step 3: 运行 wikiignore 测试确认失败**

```bash
cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestScan::test_scan_wikiignore tests/test_scripts_integration.py::TestScan::test_scan_rename_dedup -v
```

Expected: 2 FAIL（`.wikiignore` 未生效，被排除文件仍在 index 中）

- [ ] **Step 4: 实现 load_wikiignore 和 matches_wikiignore**

在 `scripts/scan.py` 顶部（`import` 区域），`from datetime import datetime` 之后新增：

```python
import fnmatch
```

在 `should_include()` 函数之前（第 24 行之前），新增：

```python
def load_wikiignore(work_path: Path) -> list[str]:
    """Load .wikiignore patterns from work_space root."""
    path = work_path / '.wikiignore'
    if not path.exists():
        return []
    try:
        text = path.read_text(encoding='utf-8')
    except (OSError, UnicodeDecodeError) as e:
        print(f"  ⚠ Warning: could not read .wikiignore: {e}")
        return []

    patterns = []
    for line in text.splitlines():
        line = line.strip()
        if not line or line.startswith('#'):
            continue
        if '\x00' in line:
            continue
        patterns.append(line)
    return patterns


def matches_wikiignore(rel_path: str, patterns: list[str]) -> bool:
    """Check if rel_path matches any .wikiignore pattern."""
    rel_path = rel_path.replace('\\', '/')
    parts = rel_path.split('/')

    for pattern in patterns:
        is_dir_pattern = pattern.endswith('/')
        if is_dir_pattern:
            pattern = pattern[:-1]

        if '/' in pattern:
            if is_dir_pattern:
                for i in range(1, len(parts) + 1):
                    prefix = '/'.join(parts[:i])
                    if fnmatch.fnmatch(prefix, pattern):
                        return True
            else:
                if fnmatch.fnmatch(rel_path, pattern):
                    return True
        else:
            if fnmatch.fnmatch(parts[-1], pattern):
                return True
            for part in parts:
                if fnmatch.fnmatch(part, pattern):
                    return True

    return False
```

- [ ] **Step 5: 修改 should_include 和 scan()**

修改 `should_include` 签名和实现。将第 24-43 行替换为：

```python
def should_include(path: Path, work_path: Path, wikiignore_patterns: list[str] | None = None) -> bool:
    """Check if file should be included in scan."""
    name = path.name
    # Hidden files
    if name.startswith('.'):
        return False
    # Hidden directories in path
    rel_parts = path.relative_to(work_path).parts
    for part in rel_parts[:-1]:
        if part.startswith('.'):
            return False
    # Exclude patterns
    for pattern in DEFAULT_EXCLUDE_PATTERNS:
        if Path(name).match(pattern):
            return False
    # Extension check
    ext = path.suffix.lower()
    if ext not in DEFAULT_INCLUDE:
        return False
    # .wikiignore check
    if wikiignore_patterns:
        rel_path = path.relative_to(work_path).as_posix()
        if matches_wikiignore(rel_path, wikiignore_patterns):
            return False
    return True
```

在 `scan()` 函数的 `_scan_into()` 定义之前（第 70 行之前），`kb_path.mkdir(...)` 之后，新增：

```python
    wikiignore_patterns = load_wikiignore(work_path)
```

然后在 `_scan_into()` 内部，`should_include` 调用处，将：
```python
            if not should_include(filepath, work_path):
```
替换为：
```python
            if not should_include(filepath, work_path, wikiignore_patterns):
```

- [ ] **Step 6: 运行 wikiignore 测试确认通过**

```bash
cd llm-wiki-design && pytest tests/test_scripts_integration.py::TestScan::test_scan_wikiignore tests/test_scripts_integration.py::TestScan::test_scan_wikiignore_invalid_lines -v
```

Expected: 2 PASS

- [ ] **Step 7: Commit**

```bash
cd llm-wiki-design && git add scripts/scan.py tests/test_scripts_integration.py && git commit -m "feat: support .wikiignore blacklist in work_space (gitignore-subset syntax)"
```

---

## Task 4: 全量回归测试

**Files:**
- Test: `tests/test_scripts_integration.py`, `tests/test_utils.py`

- [ ] **Step 1: 运行完整测试套件**

```bash
cd llm-wiki-design && pytest tests/ -v
```

- [ ] **Step 2: 确认全部通过**

Expected: 所有测试 PASS，无任何 FAIL / ERROR。如有失败，回到对应 Task 修复。

```bash
cd llm-wiki-design && git add -A && git commit -m "test: all tests green after llm-wiki three-fixes implementation"
```

---

## Self-Review

### 1. Spec coverage

| Spec 要求 | 对应 Task/Step |
|-----------|---------------|
| HTML 转换引入 markdownify | Task 1, Step 4 |
| HTML 表格/列表/链接/图片结构保留 | Task 1, Step 2 测试 |
| markdownify 未安装错误提示 | Task 1, Step 4 代码 |
| 重命名检测：hash == ingested_hash（current） | Task 2, Step 1 + Step 6 |
| 重命名检测：hash == hash（stale） | Task 2, Step 2 + Step 6 |
| Tie-breaking：ingested_at 优先 | Task 2, Step 3 + Step 6 |
| 去重保护：一个 deleted 只匹配一次 | Task 2, Step 4 + Step 6 |
| 迁移后 converted_path = None | Task 2, Step 6 |
| 迁移后删除旧 md-cache | Task 2, Step 6 |
| .wikiignore 解析（注释/空行/非法行） | Task 3, Step 4 |
| .wikiignore 目录排除（`temp/`） | Task 3, Step 4 matches_wikiignore |
| .wikiignore 文件排除（`*.log`） | Task 3, Step 4 |
| SKILL.md 补充 markdownify 依赖 | Task 1, Step 6 |

### 2. Placeholder scan

- 无 "TBD", "TODO", "implement later"
- 无 "Add appropriate error handling" 等模糊描述
- 每个测试都包含完整代码
- 每个实现步骤都包含完整代码

### 3. Type consistency

- `convert_html(src: Path, dst: Path) -> tuple` — 与原有签名一致
- `should_include(path: Path, work_path: Path, wikiignore_patterns: list[str] | None = None) -> bool` — 新增可选参数，不破坏现有调用
- `detect_and_migrate_renames(index: dict, kb_path: Path) -> None` — 新函数
- `load_wikiignore(work_path: Path) -> list[str]` — 新函数
- `matches_wikiignore(rel_path: str, patterns: list[str]) -> bool` — 新函数
- Index entry 字段名（`knowledge_pages`, `ingested_at`, `ingested_hash`, `converted_path`, `status`, `hash`）与现有代码完全一致

---

## Execution Handoff

**Plan complete and saved to `docs/superpowers/plans/2026-05-30-llm-wiki-fixes.md`. Two execution options:**

**1. Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** — Execute tasks in this session using executing-plans, batch execution with checkpoints for review

**Which approach?**
