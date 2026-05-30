# LLM-Wiki 三处修复设计文档

## 1. 背景与目标

本 spec 修复 llm-wiki 项目中的三个独立但影响用户体验的问题：

| # | 问题 | 影响 | 目标 |
|---|------|------|------|
| 1 | HTML 转换完全丢失结构 | `<table>`、`<ul>`、`<a>` 全部展平为纯文本 | 引入 `markdownify` 保留结构化 Markdown |
| 2 | 文件重命名导致知识静默断连 | 旧知识页面变 orphan，无任何通知 | 基于 hash 自动检测重命名并迁移关联 |
| 3 | 无 `.wikiignore` 黑名单 | 用户无法排除敏感/临时目录 | 支持 `work_space/.wikiignore`，语法同 `.gitignore` 子集 |

## 2. HTML 转换修复

### 2.1 现状

`scripts/convert.py` 中的 `convert_html()` 使用 BeautifulSoup 的 `get_text()` 方法：

```python
text = soup.get_text(separator='\n')
lines = [line.strip() for line in text.splitlines()]
text = '\n'.join(line for line in lines if line)
```

这会将所有 HTML 标签结构展平，`<table>`、`<ul>`、`<ol>`、`<a>` 等全部丢失。

### 2.2 修改方案

**新增依赖：** `markdownify`（在 `SKILL.md` 依赖说明中补充 `pip install markdownify`）。

**重写 `convert_html(src, dst)`：**

1. 仍用 BeautifulSoup 解析 HTML，去除 `script`, `style`, `nav`, `header`, `footer`
2. 调用 `markdownify.markdownify(str(soup), heading_style="ATX")` 生成结构化 Markdown
3. `markdownify` 原生支持 `<img>` → `![alt](src)`，因此移除现有手动图片提取逻辑，保持代码简洁
   - **行为变更：** 图片将从文末集中的 `## Images` 段落移至 HTML 中的原始内联位置，提升上下文关联性，但会改变输出布局
   - 现有测试不依赖旧的 `## Images` 布局，无需修改现有用例
4. 若 `markdownify` 未安装，返回错误提示字符串，风格与现有 "beautifulsoup4 not installed" 一致

**接口不变：** `convert_html(src: Path, dst: Path) -> tuple[bool, str]`

### 2.3 测试覆盖

新增 `test_convert_html_structure`：构造包含 `<table>`、`<ul>`、`<ol>`、`<a>`、`<img>` 的 HTML，验证输出包含：

- Markdown 表格语法（`| header |` 和 `|---|`）
- Markdown 列表语法（`- item`）
- Markdown 链接语法（`[text](url)`）
- Markdown 图片语法（`![alt](url)`）

## 3. 文件重命名检测与自动迁移

### 3.1 现状

`scripts/scan.py` 扫描时，旧路径标记为 `deleted`，新路径标记为 `new`。`knowledge_pages` 仍挂在旧路径下，知识页面变成 orphan，用户无任何感知。

### 3.2 修改方案

**修改文件：** `scripts/scan.py`

**插入检测点：** 在 `_scan_into()` 中，"Mark deleted files" 步骤之后、"Compute final stats" 之前，调用 `detect_and_migrate_renames(index)`。

**`detect_and_migrate_renames(index)` 逻辑：**

```
输入: index (已包含本次扫描的全部状态更新)

1. 收集候选：
   - deleted_entries = [(rel_path, entry) for rel_path, entry in index['files'].items()
                        if entry['status'] == 'deleted' and entry.get('ingested_hash') is not None]
   - new_entries = sorted([(rel_path, entry) for rel_path, entry in index['files'].items()
                           if entry['status'] == 'new'], key=lambda x: x[0])

2. 匹配规则（按优先级）：
   - 对 (new_path, new_entry)，查找是否存在 (del_path, del_entry) 满足：
     new_entry['hash'] == del_entry['ingested_hash']  →  文件 ingest 后未修改，仅被重命名
     或 new_entry['hash'] == del_entry['hash']        →  文件 ingest 后被修改过，hash 已更新
   - Tie-breaking（多个 del_entry 匹配同一个 new_entry）：
     优先选择有 `ingested_at` 的条目（部分候选有、部分没有时，有 `ingested_at` 的优先）
     优先选择 `ingested_at` 最新的（最近被 ingest 的）
     若 `ingested_at` 相同，选择字典序最小的 `del_path`
     若都没有 `ingested_at`，选择字典序最小的 `del_path`

3. 迁移操作（匹配成功时）：
   - 将 del_entry 的 knowledge_pages、ingested_at、ingested_hash 复制到 new_entry
   - new_entry['status'] = 'current'（若 hash == ingested_hash）否则 'stale'
   - new_entry['converted_path'] = None（路径变化，需重新 convert）
   - 删除旧的 md-cache 文件：使用 del_entry['converted_path']（若存在且不为 None），而非直接用 del_path（因为 HTML/PDF/DOCX 的 md-cache 扩展名是 .md）
   - 从 index['files'] 中删除旧路径条目
   - 打印: "Migrated <del_path> -> <new_path> (N knowledge page(s))"

4. 去重保护：
   - 一个 deleted_entry 只能被一个 new_entry 匹配
   - 若多个 new_entry 匹配同一个 deleted_entry，只匹配第一个（按 new_path 字典序），其余保持 'new'

注意：先完成全部匹配计算，再统一执行迁移和删除，避免在迭代 index['files'] 时修改字典。
```

**行为契约：**
- 成功匹配的重命名不会导致知识页面丢失；旧条目删除后新条目继承其关联，index 条目数相应减少 1
- 只迁移 `ingested_hash` 不为 None 的条目；未 ingest 的文件不存在 knowledge page 断连问题
- 迁移后 `converted_path` 强制置空，确保 `convert.py` 下次会为新的路径生成 md-cache

**只匹配已 ingest 的文件：** 若 `deleted_entry` 的 `ingested_hash` 为 None，则不参与匹配。未 ingest 的文件没有 `knowledge_pages`，不存在"断连"问题。

### 3.3 边界情况

| 场景 | 处理 |
|------|------|
| 重命名目录 | 目录内每个文件独立触发匹配，行为一致 |
| 复制文件后删除原文件（跨扫描周期） | 若复制和删除发生在两次扫描之间，新文件在第二次扫描时为 `new`，旧文件为 `deleted`，hash 相同会触发匹配。此行为等价于将 knowledge pages 迁移到唯一存活的副本，属于可接受的结果 |
| 同一扫描周期内复制文件 | 原文件仍在磁盘上，不会被标记为 `deleted`，不会触发匹配 |
| md-cache 删除失败 | 打印 `⚠ Warning`，不影响 index 迁移 |
| 内容修改后重命名 | 若 hash != ingested_hash，status 设为 `stale`，用户会在下次 ingest 时自然处理 |
| 文件在两次扫描之间既被修改又被重命名（无中间 scan） | hash 不匹配任何 deleted entry，重命名无法被检测，知识页面仍可能 orphan。此为 hash 方案固有局限 |

### 3.4 测试覆盖

新增 `test_scan_rename_migration_current`：

1. 创建 `work/a.md`，执行 scan + convert
2. 伪造 ingest 状态（写入 `knowledge_pages`、`ingested_at`、`ingested_hash`）
3. 将 `a.md` 重命名为 `b.md`
4. 执行 scan
5. 断言：
   - `a.md` 不在 `index['files']` 中
   - `b.md` 的 `status` 为 `current`
   - `b.md` 的 `knowledge_pages` 与之前 `a.md` 的一致
   - `b.md` 的 `converted_path` 为 `None`
   - `b.md` 的 `ingested_hash` 与之前 `a.md` 的一致
   - `b.md` 的 `ingested_at` 与之前 `a.md` 的一致
   - 旧 `md-cache/a.md` 不存在

新增 `test_scan_rename_migration_stale`：

1. 创建 `work/a.md`，执行 scan + convert
2. 伪造 ingest 状态（写入 `knowledge_pages`、`ingested_at`、`ingested_hash`）
3. **修改文件内容，使新 hash ≠ 原 ingested_hash**
4. **执行 scan**，让 index 中 `a.md` 的 `hash` 更新为新值（此时 status 应为 `stale`）
5. 将 `a.md` 重命名为 `b.md`
6. 执行 scan
7. 断言：
   - `b.md` 的 `status` 为 `stale`
   - `b.md` 的 `knowledge_pages` 已迁移
   - `b.md` 的 `converted_path` 为 `None`
   - `b.md` 的 `ingested_hash` 等于原 `ingested_hash`
   - `b.md` 的 `ingested_at` 等于原 `ingested_at`

新增 `test_scan_rename_tiebreaking`：

1. 创建两个内容相同的文件 `work/a.md` 和 `work/b.md`，执行 scan
2. 分别伪造 ingest 状态，使 `a.md` 的 `ingested_at` 早于 `b.md`
3. 删除 `a.md` 和 `b.md`，创建 `work/c.md`（内容相同）
4. 执行 scan
5. 断言：`c.md` 继承 `b.md` 的 `knowledge_pages`（`ingested_at` 更新的优先）

新增 `test_scan_rename_dedup`：

1. 创建 `work/a.md`，执行 scan + 伪造 ingest
2. 删除 `a.md`，创建 `work/b.md` 和 `work/c.md`（内容相同）
3. 执行 scan
4. 断言：只有一个文件（字典序较小的那个）继承 `knowledge_pages`，另一个保持 `new`

## 4. `.wikiignore` 黑名单支持

### 4.1 现状

`scripts/scan.py` 的 `should_include()` 中只有硬编码的 `DEFAULT_EXCLUDE_PATTERNS = {'*.tmp', '*.swp', '*~', '*.bak'}`。

### 4.2 修改方案

**修改文件：** `scripts/scan.py`

**新增 `load_wikiignore(work_path: Path) -> list[str]`：**

- 以 UTF-8 读取 `work_path / '.wikiignore'`
- 每行去除首尾空白后再解析
- 忽略空行和 `#` 开头的注释行
- 返回有效模式字符串列表
- 文件不存在时返回空列表
- 文件存在但无法读取或解码时（如权限错误、编码错误），视为解析失败：打印 `⚠ Warning`，返回空列表（回退到默认排除规则）
- 单条模式不合法（如包含空字符）：跳过该行，继续解析其余行

**新增 `matches_wikiignore(rel_path: str, patterns: list[str]) -> bool`：**

- 使用 Python 标准库 `fnmatch` 进行 glob 匹配
- 支持 `*`、`?`、`[]`
- 模式以 `/` 结尾时，只匹配目录：去掉尾部 `/` 后：
  - 若模式不含 `/`（如 `temp/`），用 `fnmatch` 匹配 `rel_path` 的每一个路径组件
  - 若模式包含 `/`（如 `docs/private/`），用 `fnmatch` 匹配 `rel_path` 的每一个前缀路径（如 `docs/private`）
- 模式不含 `/` 时，分别用 `fnmatch` 匹配文件名和完整相对路径，任一匹配即视为命中（即排除该文件）
- 模式包含 `/` 但不用 `/` 结尾时（如 `docs/*.md`），用 `fnmatch` 匹配完整相对路径
- 不支持 `!` 否定模式、`**` 递归通配、以及 `/` 开头的根级锚定模式（简化实现，覆盖 90% 场景）

**修改 `should_include` 签名：**

```python
def should_include(path: Path, work_path: Path, wikiignore_patterns: list[str] | None = None) -> bool:
```

- 在现有硬编码排除逻辑之后，增加 `.wikiignore` 检查
- `load_wikiignore` 在每次 `scan()` 调用时读取一次，将模式列表传入 `should_include`
- 硬编码规则在 `.wikiignore` 之前检查；`.wikiignore` 不能用于覆盖硬编码排除规则

### 4.3 边界情况

| 场景 | 处理 |
|------|------|
| `.wikiignore` 不存在 | 静默跳过，零影响 |
| `.wikiignore` 某行不合法 | 跳过该行，继续解析其余行 |
| 用户排除已 ingest 的文件 | 该文件在下次扫描时标记为 `deleted`，知识页面保留（符合现有设计） |

### 4.4 测试覆盖

新增 `test_scan_wikiignore`：

1. 在 `work_space` 根目录创建 `.wikiignore`：
   ```
   *.log
   temp/
   private/
   ```
2. 创建 `a.md`、`debug.log`、`temp/cache.txt`、`private/secret.md`
3. 执行 scan
4. 断言：`a.md` 在 index 中，`debug.log`、`temp/cache.txt`、`private/secret.md` 不在 index 中

新增 `test_scan_wikiignore_invalid_lines`：

1. 在 `work_space` 根目录创建 `.wikiignore`：
   ```
   *.log

   # 这是注释
   bad\x00pattern
   *.tmp
   ```
2. 创建 `a.md`、`debug.log`、`badpattern.txt`、`x.tmp`
3. 执行 scan
4. 断言：`a.md` 在 index 中，`debug.log`、`x.tmp` 不在 index 中，`badpattern.txt` 在 index 中（非法行被跳过）

## 5. 错误处理汇总

| 场景 | 行为 |
|------|------|
| `markdownify` 未安装 | `convert_html` 返回 `(False, "markdownify not installed...")` |
| 重命名迁移时 md-cache 删除失败 | 打印 `⚠ Warning`，index 迁移继续完成 |
| `.wikiignore` 解析失败 | 跳过该文件，使用默认排除规则，打印 `⚠ Warning` |
| `.wikiignore` 某行不合法 | 跳过该行，不中断 |

## 6. 实现范围

本 spec 只修改以下文件：

- `scripts/convert.py` — HTML 转换逻辑
- `scripts/scan.py` — 重命名检测 + `.wikiignore` 支持
- `tests/test_scripts_integration.py` — 新增 7 个测试用例
- `SKILL.md` / `SKILL_CN.md` — 补充 `markdownify` 依赖说明

**不修改的文件（明确排除）：**

- `scripts/ingest_helper.py`（重命名是 scan 阶段的问题，不需要修改 ingest 流程）
- `scripts/utils.py`（本次修复不需要新增通用工具）
- `scripts/extract_frontmatter.py`
- `scripts/status.py`
- `design.md`（架构文档不涉及具体 bug 修复）
