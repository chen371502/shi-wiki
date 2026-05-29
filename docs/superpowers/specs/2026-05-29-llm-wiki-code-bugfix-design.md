# LLM-Wiki 代码级 Bug 修复 Spec

> 日期: 2026-05-29
> 范围: `llm-wiki-design/scripts/` 全部 5 个脚本 + `SKILL.md` / `SKILL_CN.md`
> 目标: 修复 review 中分类为"纯代码 Bug"的 ~28 个缺陷（1-2 天可完成）
> 策略: 提取公共模块 `utils.py` + 各脚本统一修复

---

## 1. 背景与问题概述

经过深度 review，llm-wiki 的 5 个脚本（`scan.py`, `convert.py`, `ingest_helper.py`, `extract_frontmatter.py`, `status.py`）存在约 28 个纯代码级缺陷。这些缺陷的共同特征是：**不需要改变设计哲学、不需要新增工作流概念、不需要新增状态机状态**，只需通过代码修复即可解决。

缺陷按主题分类：

| 主题 | 数量 | 代表问题 |
|------|------|---------|
| **安全漏洞** | 4 | 路径穿越、目录软链接绕过、硬链接绕过、子进程路径注入 |
| **崩溃/错误** | 3 | lint content 变量泄漏、中文搜索 `\b` 失效、YAML 类型污染 |
| **数据处理不一致** | 9 | BOM 处理两处不一致、frontmatter `split('---')` 误分割、编码检测缺失、word_count 失真、关键词提取 regex 缺陷 |
| **命名/唯一性** | 4 | 6 位 MD5 碰撞、同一文件内 heading 覆盖、slugify CJK/emoji 退化 |
| **状态与事务** | 3 | --delete-pages 不重置状态、.tmp 残留、权限错误标记 deleted |
| **边界情况** | 5 | scan 读取中文件修改、FIFO 阻塞、extract_headings 不区分 code block、convert skip 可被状态绕过 |

---

## 2. 方案选择

在三个候选方案中，选择 **方案 B：提取公共模块 + 统一修复**。

| 方案 | 说明 | 耗时 | 选择理由 |
|------|------|------|---------|
| A. 最小侵入式 | 逐文件直接修，不改结构 | 1 天 | ❌ 拒绝：28 个 bug 中近半是"重复逻辑不一致"（BOM、frontmatter、路径校验散落各处），直接修会留下技术债务 |
| **B. 提取公共模块** | 新建 `utils.py`，统一封装重复逻辑 | **1.5-2 天** | ✅ **选中**：根治不一致类 bug，安全校验统一收口，后续维护成本大幅降低 |
| C. 分波次修复 | 先 P0 安全/崩溃，再数据处理 | 2-3 天 | ❌ 拒绝：总耗时更长，且两次 review/测试 overhead 高 |

---

## 3. 新增公共模块：`scripts/utils.py`

所有重复逻辑和 buggy 逻辑统一收口。以下函数按使用频率排序：

### 3.1 路径安全

```python
def safe_resolve_path(base_dir: Path, rel_path: str) -> Path:
    """防路径穿越：解析后必须位于 base_dir 内，否则抛 ValueError。
    - 拒绝空字符串和绝对路径输入
    - 拒绝含空字节 (\\x00) 或平台非法字符的路径
    修复：--complete / --delete-pages / --file / --related 的路径穿越漏洞。"""
```

```python
def is_safe_file(path: Path, expected_dir: Path = None) -> bool:
    """安全检查：不是 symlink、不是 FIFO/socket/device、是常规文件、
    在预期目录内。
    - 硬链接检测：若 os.lstat(path).st_nlink > 1，输出 warning 但不阻断
      （硬链接无法 100% 防御，避免误杀 reflink/APFS 快照等合法场景）
    - 防御重心放在 safe_resolve_path + 目录限制
    修复：目录级软链接绕过、硬链接绕过、convert.py symlink
    缺失、scan.py FIFO 阻塞。"""
```

### 3.2 数据提取与解析

```python
def read_with_encoding_detection(filepath: Path) -> str:
    """编码检测读取：标准库多编码尝试策略，不引入外部依赖。
    尝试顺序：utf-8 → utf-8-sig → gbk → big5 → shift_jis → latin-1。
    选择 decode 后 � 数量最少的结果。
    若全部失败（如二进制文件），抛出 ValueError("无法解码文件")。
    不再静默 replace 为 �。修复：txt 编码乱码。"""
```

```python
def extract_frontmatter(content: str) -> tuple[dict | None, str, str | None]:
    """统一 frontmatter 提取：
    - 先 strip BOM 和前导空白
    - 逐行扫描找行首 '---'（不是 naïve split('---', 2)）
    - 返回 (frontmatter_dict, body, error)
      - frontmatter_dict: 解析成功返回 dict，无 frontmatter 返回 None，解析失败返回 {"_parse_error": str}
      - body: 正文内容
      - error: 无错误返回 None，解析错误返回错误信息
    修复：BOM 处理不一致、frontmatter 误分割、extract_frontmatter.py 不处理 BOM。
    注意：保留原有的 "_parse_error" 行为，使 lint 仍能区分"无 frontmatter"和"YAML 语法错误"。"""
```

```python
def extract_headings(text: str) -> list[dict]:
    """提取 markdown heading，自动跳过 fenced code block 和缩进代码块内的 #。
    返回 [{'level': int, 'title': str}, ...]
    修复：extract_headings 不区分 code block。"""
```

### 3.3 文件名与 Slug

```python
def suggest_filename(heading: str, source_path: str = '', target_dir: Path = None) -> str:
    """生成知识页面文件名：
    - 使用 SHA256 前缀（替代 MD5，防 collision）
    - 内部自动检测 target_dir 下目标文件是否已存在，若存在则自动递增 counter
      直到找到不存在的文件名，无需调用方维护计数器
    - slug 最大长度 50 字符，最终文件名不超过 255 字节
    返回: '<prefix>-<slug>.md' 或 '<prefix>-<slug>-<n>.md'
    修复：6 位 MD5 碰撞、同一文件内 heading 覆盖。"""
```

```python
def slugify(text: str, max_len: int = 50) -> str:
    """URL-friendly slug：
    - unicodedata.category(c).startswith('L') 覆盖全部字母字符集
    - emoji/特殊字符全部替换后若为空，附加 hash 后缀而非回退 'page'
    - 结果不超过 max_len 字符
    修复：slugify CJK 截断/字符集不完整、emoji/特殊字符退化。"""
```

### 3.4 统计与工具

```python
def count_words_cjk_aware(text: str) -> int:
    """字数统计：CJK 字符按字计数，英文按空格分词计数。
    修复：中文 word_count 失真。"""
```

```python
def compute_hash(filepath: Path) -> str:
    """轻量 SHA256 hash：直接读取文件计算。适用于 convert skip 校验等
    对性能敏感的场景。"""

def compute_hash_stable(filepath: Path) -> str:
    """稳定 hash：先 copy 到同目录下的临时文件（保证同文件系统、快速），
    再计算 SHA256，避免读取过程中文件被修改产生幽灵 hash。
    仅 scan.py 使用。修复：scan 读取中文件修改。"""
```

```python
def atomic_write_json(path: Path, data: dict) -> None:
    """原子写入 JSON，json.dump 失败时自动清理 .tmp 残留。"""

def atomic_write_text(path: Path, content: str) -> None:
    """原子写入文本，失败时自动清理 .tmp。"""
```

### 3.5 新增依赖

**无新增外部依赖。** `read_with_encoding_detection` 采用标准库多编码尝试策略，不引入 `chardet` 或 `charset-normalizer`。

`unicodedata` 为标准库，无需额外安装。

---

## 4. 各脚本修改映射表

### 4.1 `scan.py`

| # | 修改点 | 修复的 Bug | 实现方式 |
|---|--------|-----------|---------|
| 1 | 对每个产出文件做 `resolve().is_relative_to(work_path)` 校验 | #5 目录软链接绕过、#6 硬链接绕过、#20 FIFO 阻塞 | `rglob('*')` 后，对每个文件检查 `filepath.resolve().is_relative_to(work_path.resolve())`；不通过则 skip 并 warning。同步用 `is_safe_file()` 做文件类型检查 |
| 2 | `compute_hash_stable()` | #21 读取中文件修改产生幽灵 hash | 先 copy 到同目录 tmp 再计算 |
| 3 | 区分 `PermissionError` vs `FileNotFoundError` | #19 权限错误标记 deleted | `PermissionError` 保持状态不变并 error；`FileNotFoundError` 才标记 deleted |
| 4 | 文件大小上限（500MB） | #20 超大文件阻塞 | `stat.st_size > 500*1024*1024` 则 skip 并 warning |
| 5 | deleted 恢复按 `ingested_hash` 判断 | #1.2 deleted→new 错误跳转 | 恢复逻辑伪代码：<br>`if ingested_hash is not None and file_hash != ingested_hash: status = 'stale'`<br>`elif file_hash == ingested_hash: status = 'current'`<br>`else: status = 'new'` |
| 6 | new 状态转移清理派生数据 | #1.3 new 携带旧 knowledge_pages | 设置 status='new' 时同步清空 `knowledge_pages`/`ingested_at`/`ingested_hash`。构造函数中也统一清空（防御性） |
| 7 | `atomic_write_json()` | #21 .tmp 残留 | 替换手动 `with open(tmp)... os.replace` |

### 4.2 `convert.py`

| # | 修改点 | 修复的 Bug | 实现方式 |
|---|--------|-----------|---------|
| 1 | `is_safe_file(src)` | #18 convert.py symlink 缺失 | 转换前检查源文件安全性 |
| 2 | `read_with_encoding_detection()` | #19 txt 编码乱码 | 替换 `open(..., errors='replace')` |
| 3 | `pdftotext` 前路径验证 | #7 子进程路径注入 | `safe_resolve_path(work_path, rel_path)` 后再传给 subprocess |
| 4 | 转换失败时清理 `converted_path` + 标记 `conversion_error` | #2.20 PDF 失败用过期缓存 | `convert_file` 失败时设 `entry['converted_path'] = None`，并增加 `conversion_error` 标记和时间戳，使 skip 逻辑能区分"从未转换"和"上次转换失败" |
| 5 | skip 逻辑增加 hash 校验兜底 | #1.19 convert.py skip 可被状态绕过 | `entry['status'] == 'current'` 时，额外用 `compute_hash()` 计算 work 文件 hash 与 `entry['hash']` 比对，不一致则强制转换并 warning |
| 6 | `atomic_write_json()` | #21 .tmp 残留 | 统一替换 |

### 4.3 `ingest_helper.py`

| # | 修改点 | 修复的 Bug | 实现方式 |
|---|--------|-----------|---------|
| 1 | lint 中 frontmatter 检查移入 H1 的 `else` 块 | #1 lint content 变量泄漏 | 消除 `content` 变量跨 `except` 泄漏 |
| 2 | `_extract_summary_from_page()` → `extract_frontmatter()` | #9 BOM 处理不一致 | 统一调用 utils；截断逻辑（60 字符）保留在原函数中 |
| 3 | `extract_frontmatter()` 替代 `split('---', 2)` | #10 frontmatter 误分割 | 统一调用 utils |
| 4 | `fm.get('summary')` 加类型检查 | #2.10 YAML 类型污染 | `isinstance(summary, str)` 校验 |
| 5 | `slugify()` → 新实现 | #12/#13 CJK 截断/字符集不完整 | `unicodedata.category(c).startswith('L')` |
| 6 | `suggest_filename()` → SHA256 + 内部自动递增 | #14 MD5 碰撞、#15 同文件 heading 覆盖 | `hashlib.sha256(...).hexdigest()[:12]`；内部检测文件存在性，自动递增 counter 直到不冲突 |
| 7 | `--report` / `--report-all` heading 提取统一调用 `extract_headings()` | #8 extract_headings 不区分 code block | 替换现有的逐行正则匹配 |
| 8 | `--report` / `--report-all` word_count 统一调用 `count_words_cjk_aware()` | #3 中文 word_count 失真 | 替换 `len(content.split())` |
| 9 | `simple_extract_keywords()` 中文 regex 修复 | #3.20 中文词频提取缺陷 | `[一-鿿]{2,8}` 改为 `[一-鿿]{1,}`（1 字以上全匹配）；混合中英文保留数字和英文字母 |
| 10 | `--delete-pages` 重置状态 | #9-B delete-pages 不重置状态 | 清空 `knowledge_pages` 后同步设 `status='new'`、`ingested_at=None`、`ingested_hash=None` |
| 11 | `--complete` 验证内容 | #2.26 complete 不验证内容 | 验证：文件非空、至少一个 `# heading`、若声称有 frontmatter 则 YAML 可解析 |
| 12 | `--complete` 支持 `--pages-file` | #2.27 命令行参数长度限制 | `if pages_json.startswith('@'): 从文件读取` |
| 13 | `--suggest-name` 改用命名参数 | #19-B 参数解析歧义 | `--source` / `--heading` / `--knowledge-space` |
| 14 | `DUP_HEADING` 只在同 source 内检查 | #2.25 DUP_HEADING 全局误报 | 修改 `lint_knowledge_space` 的检查范围 |
| 15 | lint 新增 `HEADING_MISMATCH` | #2.24 手动修改 heading 后不一致 | 读取磁盘 H1 与 work-index 缓存值对比 |
| 16 | lint 新增 `BROKEN_RELATED` | #2.11 related 断裂无检测 | 遍历所有页面的 `related` 列表，验证每个引用文件是否存在于磁盘 |
| 17 | lint H1 检查改用 `extract_headings()` | #8 code block 内 # 误报 | 替换逐行正则 `r'^#\s+.+$'` |
| 18 | `build_index` 时间戳语义 | #1.18 Last updated 误导 | 取所有 `ingested_at` 的最大值 |
| 19 | `build_index` 改用 `atomic_write_text()` | #21 .tmp 残留 | 替换手动原子写入 |
| 20 | 所有 `kb_path / filename` 加 `safe_resolve_path()` | #4 路径穿越 | `--complete`、`--delete-pages` 等入口统一防护 |
| 21 | `atomic_write_json()` | #21 .tmp 残留 | 统一替换 |

### 4.4 `extract_frontmatter.py`

| # | 修改点 | 修复的 Bug | 实现方式 |
|---|--------|-----------|---------|
| 1 | `--search` 中文匹配 | #2 中文搜索 `\b` 失效 | CJK 字符用 `in` 子串匹配，ASCII 保留 `\b` |
| 2 | `extract_frontmatter()` 统一调用 | #9 BOM 不一致 | 替换 `content.startswith('---')` |
| 3 | `load_page` word_count 统一调用 `count_words_cjk_aware()` | #3 中文 word_count 失真 | 替换 `len(body.split())` |
| 4 | `load_page` `has_frontmatter` 改为 `fm is not None` | #9 BOM 不一致（标记层面） | 替换 `content.startswith('---')` |
| 5 | `--related` 追踪全部 | #2.12 只追踪第一个 | BFS 遍历所有 related（限制深度 5） |
| 6 | `safe_resolve_path()` | #4 路径穿越 | `--file` / `--related` 入口防护 |
| 7 | `atomic_write_json()` | #21 .tmp 残留 | 如需写入时统一替换 |

### 4.5 `status.py`

| # | 修改点 | 修复的 Bug | 实现方式 |
|---|--------|-----------|---------|
| 1 | `safe_resolve_path()` | #4 路径穿越（防御性） | 读取 index 路径时防护 |

### 4.6 `SKILL.md` + `SKILL_CN.md`

| # | 修改点 | 修复的 Bug | 实现方式 |
|---|--------|-----------|---------|
| 1 | 统一 Prerequisites 部分 | #20 不同步 | 两者都包含 pip install 命令和依赖列表 |
| 2 | 统一排除规则描述 | #20 不同步 | 两者都明确提及"隐藏目录"的排除 |
| 3 | 更新 `--suggest-name` 用法 | #19-B 参数解析歧义 | 文档改为 `--heading '<heading>' [--source <path>]` |
| 4 | 更新 `--complete` 用法 | #2.27 命令行参数长度限制 | 文档增加 `--pages @file.json` 示例 |
| 5 | 更新 `build_index` 说明 | #1.18 Last updated 误导 | 文档说明时间戳基于 `ingested_at` 而非当前时间 |

---

## 5. 安全加固总览

所有文件系统操作统一收口到两道防线：

```
┌─────────────────────────────────────────────┐
│  防线 1: safe_resolve_path(base, rel_path)   │
│  → 解析后必须 is_relative_to(base)，防路径穿越  │
│  → 拒绝空字符串、绝对路径、含空字节的路径         │
│  → 应用到所有接受用户/Agent 传入文件名的入口       │
├─────────────────────────────────────────────┤
│  防线 2: is_safe_file(path, expected_dir)    │
│  → stat.S_ISREG: 必须是常规文件               │
│  → not is_symlink(): 拒绝软链接              │
│  → os.lstat(path).st_nlink > 1: warning 级别   │
│    启发式检测硬链接（不阻断，避免误杀合法场景）    │
│  → resolve().is_relative_to(expected_dir)    │
│  → 应用到 scan 遍历、convert 读取             │
└─────────────────────────────────────────────┘
```

其他安全点：
- `pdftotext` 等子进程调用前，先 `safe_resolve_path()` 校验参数路径
- 编码检测替代 `errors='replace'`，杜绝静默数据破坏
- `--complete` 传入的 pages JSON 中每个 filename 都经过路径校验

---

## 6. 测试策略

### 6.1 单元测试：`tests/test_utils.py`

覆盖 `utils.py` 所有函数的边界情况：

| 测试函数 | 验证的 Bug |
|---------|-----------|
| `test_safe_resolve_path_traversal` | #4 路径穿越 |
| `test_safe_resolve_path_empty` | safe_resolve_path 边界（空字符串） |
| `test_safe_resolve_path_null_byte` | safe_resolve_path 边界（空字节） |
| `test_is_safe_file_symlink` | #5 目录软链接绕过 |
| `test_is_safe_file_fifo` | #20 FIFO 阻塞 |
| `test_is_safe_file_hardlink_warning` | #6 硬链接绕过（验证 warning 级别） |
| `test_read_with_encoding_gbk` | #19 txt 编码乱码 |
| `test_read_with_encoding_all_fail_raises` | 二进制文件/全部解码失败抛 ValueError |
| `test_extract_frontmatter_bom` | #9 BOM 不一致 |
| `test_extract_frontmatter_body_separator` | #10 frontmatter 误分割 |
| `test_extract_frontmatter_yaml_error` | YAML 解析异常保留 `_parse_error` |
| `test_extract_headings_skip_codeblock` | #8 code block 内的 # |
| `test_suggest_filename_collision` | #15 同文件 heading 覆盖 |
| `test_suggest_filename_empty_heading` | suggest_filename 边界（空 heading） |
| `test_slugify_emoji` | slugify emoji 退化 |
| `test_slugify_long_heading` | slugify 长度截断 |
| `test_count_words_cjk` | #3 中文 word_count |
| `test_compute_hash_stable` | #21 读取中文件修改 |
| `test_atomic_write_json_cleanup` | #21 .tmp 残留 |
| `test_atomic_write_text_cleanup` | #21 .tmp 残留 |

### 6.2 集成测试：`tests/test_scripts_integration.py`

用临时目录模拟完整 wiki 工作流：

| 测试函数 | 验证的 Bug |
|---------|-----------|
| `test_scan_permission_error` | #19 权限错误标记 deleted |
| `test_scan_deleted_restore_different_content` | #1.2 deleted→new 错误跳转 |
| `test_convert_gbk_txt` | #19 编码乱码（端到端） |
| `test_convert_skip_hash_mismatch` | #1.19 convert skip 被状态绕过 |
| `test_ingest_delete_pages_resets_status` | #9-B delete-pages 不重置 |
| `test_ingest_lint_content_leak` | #1 lint 变量泄漏 |
| `test_ingest_path_traversal_complete` | #4 路径穿越（--complete） |
| `test_ingest_path_traversal_delete_pages` | #4 路径穿越（--delete-pages） |
| `test_extract_search_chinese` | #2 中文搜索失效 |
| `test_extract_related_follows_all` | #2.12 只追踪第一个 |

### 6.3 手动验证清单

```bash
# 1. 路径穿越防护
python scripts/ingest_helper.py --complete test.md \
  --pages '[{"filename":"../../etc/passwd.md","heading":"# x"}]'
# 预期：ERROR，拒绝路径穿越

# 2. 中文搜索
python scripts/extract_frontmatter.py --search 学习
# 预期：命中 summary/heading 中含"机器学习"的页面

# 3. lint 不崩溃
python scripts/ingest_helper.py --lint
# 预期：即使有无权限文件也不会 NameError

# 4. 编码检测
python scripts/convert.py
# 预期：GBK 编码的 .txt 文件转换后无乱码
```

---

## 7. 明确不修（Out of Scope）

以下问题属于"设计哲学"或"需要新增工作流概念"，本次 spec 不覆盖，留到后续迭代：

| 问题 | 不修理由 |
|------|---------|
| 状态机缺少中间态 | 需要引入 `converting`/`ingesting`/`pending_reingest` 等过渡状态，改设计文档 |
| 无事务/无操作日志 | 需要 staging 目录 + 操作日志概念，改设计文档 |
| --delete-pages 物理删除不可逆 | 需要 `.archive/` 延迟删除策略，改设计 |
| 无 .wikiignore | 新增功能，非 bug 修复 |
| 无 Undo/版本历史 | 新增功能，非 bug 修复 |
| 无 diff/预览模式 | 新增功能，非 bug 修复 |
| 纯关键词匹配无语义 | 需要 embedding/向量搜索，新增功能 |
| stale 全量替换级联爆炸 | 需要 `--quick-reingest` 设计，改工作流 |
| Agent 拆分决策过载 | 需要启发式自动拆分脚本，新增功能 |
| HTML 改用 markdownify | 需要引入新依赖，且属于格式转换增强而非 bug |
| RST/ORG 标题识别 | 需要新增转换逻辑，非 bug 修复 |
| md-cache 无清理机制 | 需要 GC 策略设计（保留期限、触发条件），改设计 |
| deleted 记录无限累积 | 需要 GC 策略设计（保留期限、触发条件），改设计 |
| deleted 文件 knowledge pages 两层索引不一致 | 需要统一视图设计（search/summarize 是否读 work-index），改设计 |
| work-index 损坏重建后映射归零 | 需要反向恢复机制设计，改设计 |

---

## 8. 验收标准

- [ ] `utils.py` 所有函数有单元测试覆盖，pytest 全部通过
- [ ] 集成测试 10 个用例全部通过
- [ ] 手动验证清单 4 项全部通过
- [ ] `scripts/` 下 5 个脚本在修复后仍能通过原有的 happy-path 工作流（scan → convert → ingest → query）
- [ ] `SKILL.md` 和 `SKILL_CN.md` 已同步对齐
