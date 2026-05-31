# LLM-Wiki 简化双区知识系统 — 综合深度 Review 报告

> Review 范围：`llm-wiki-design/` 目录下的设计文档（`design.md`、`SKILL.md`、`SKILL_CN.md`）及全部脚本源码。
> Review 角度：代码级 Bug、安全漏洞、状态机与数据完整性、格式转换质量、Agent 交互与用户体验、可扩展性。
> Review 时间：2026-05-29
> 综合来源：多角度 subagent 审查 + kimi-review 交叉验证，共发现 80+ 个问题，去重合并后收录 56 个。

---

## 执行摘要：最严重的问题（建议立即修复）

| 优先级 | 问题 | 影响 | 状态 |
|--------|------|------|------|
| **P0** | `--search` 中文搜索因 `\b` word boundary 完全失效 | 中文知识库核心查询功能瘫痪 | ✅ 已修复 |
| **P0** | `ingest_helper.py:lint` 中 `content` 变量跨迭代泄漏 | lint 报告完全错误，可能误导修复方向 | ✅ 已修复 |
| **P0** | 同一 work 文件内相同 heading 导致知识页面**静默覆盖** | 数据直接丢失 | ✅ 已修复 |
| **P0** | 路径穿越（Path Traversal）可任意读写/删除文件 | 安全漏洞，可被利用删除任意系统文件 | ✅ 已修复 |
| **P0** | `--delete-pages` 是物理删除 + 无事务，任何多步 ingest 中断都留下不一致状态 | 系统不可恢复，知识永久丢失 | ✅ 已修复（archive + undo） |
| **P1** | `.txt`/`.md` 编码检测缺失，`errors='replace'` 静默破坏中文内容 | 乱码永久沉淀入知识库 | ✅ 已修复 |
| **P1** | PDF 转换失败时保留旧缓存，Agent 基于过期内容 ingest | 知识库内容与实际源文件脱节 | ✅ 已修复 |
| **P1** | deleted 文件恢复时被错误标为 `new`，旧 knowledge_pages 变为隐形孤儿 | 状态语义撕裂，数据不一致 | ✅ 已修复 |
| **P1** | 用户手动编辑 knowledge page 后，stale 全量替换会覆盖所有手工修改 | 惩罚用户主动维护知识库的行为 | ✅ 已修复（frontmatter merge + archive）|
| **P1** | `extract_frontmatter.py` 不处理 BOM，`has_frontmatter` 判断错误 | 带BOM的页面 summary 完全不可见 | ✅ 已修复 |
| **P1** | 目录级软链接绕过安全检查，敏感文件可被扫描和暴露 | 安全漏洞 | ✅ 已修复 |

---

## 一、代码级 Bug

### 1.1 lint 函数 `content` 变量未定义导致崩溃或误判
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 95%**
**文件:** `scripts/ingest_helper.py`, 第 448-470 行

文件读取失败时，`content` 变量未被赋值，但后续 frontmatter 检查（第 462-470 行）仍引用它。如果 lint 过程中某个文件读取异常，会触发 `NameError`（首次循环）或使用上一次循环的残留值（产生误判）。

```python
# 第 449-459 行：content 在 try 内赋值
                try:
                    with open(page_path, 'r', encoding='utf-8') as f:
                        content = f.read()
                    # ... heading checks ...
                except Exception as e:
                    issues.append(f"READ_ERROR: {filename} ({e})")

# 第 462-470 行：content 在此处使用，但可能未定义
            try:
                import yaml
                content_stripped = content.lstrip('\ufeff').lstrip()
```

**修复方案:** 在第一次 try 块之前初始化 `content = ''`，或将 frontmatter 检查移入同一个 try/except 块。

---

### 1.2 `--search` 对中文完全无效
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 95%**
**文件:** `scripts/extract_frontmatter.py`, 第 171 行

```python
keyword_re = re.compile(r'\b' + re.escape(keyword_lower) + r'\b')
```

`\b` 是基于 `\w`/`\W` 边界的正则断言，对 CJK 字符完全不起作用。中文没有空格分词，`\b` 永远不会匹配中文字符的边界。`re.search(r'\b项目\b', '项目概述')` 返回 `None`。核心查询功能对中文知识库场景瘫痪。

**修复方案:** 检测关键词是否包含 CJK 字符，若是则去除 `\b` 约束改用子串匹配，否则保留 `\b`。

---

### 1.3 中文文本的 `word_count` 严重不准
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 90%**
**文件:** `scripts/ingest_helper.py` 第 155 行, `scripts/extract_frontmatter.py` 第 78 行

`len(content.split())` 对中文文本无效——中文没有空格分隔词汇，500 字的中文段落可能只被计为 6 个 "word"。影响 `--report` 的拆分建议、`--summarize` 和 `--report-all` 的输出。

**修复方案:** 对含 CJK 字符的文本使用字符计数，对英文文本继续用 `split()`。

---

### 1.4 同一 work 文件内相同 heading 导致知识页面静默覆盖
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 95%**
**文件:** `scripts/ingest_helper.py`, 第 52-58 行

```python
def suggest_filename(heading: str, source_path: str = '') -> str:
    unique_input = f"{heading}:{source_path}"
    prefix = hashlib.md5(unique_input.encode('utf-8')).hexdigest()[:6]
    slug = slugify(heading)
    return f"{prefix}-{slug}.md"
```

同一文件内两个不同章节被 Agent 概括为相同 heading（如都叫 `# 概述`），调用 `suggest_name` 两次返回相同文件名。第二个知识页面写入时**静默覆盖**第一个。`mark_complete` 第 287 行虽检查列表内重复，但此时覆盖已在磁盘上发生。

**修复方案:** 在 `suggest_filename` 中增加计数器或随机 salt；或写入前检查文件是否已存在。

---

### 1.5 `extract_frontmatter.py` 不处理 BOM
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 90%**
**文件:** `scripts/extract_frontmatter.py`, 第 43 行

```python
if content.startswith('---'):  # BOM (\ufeff) 导致 False
```

对比 `ingest_helper.py` 第 332 行的 `_extract_summary_from_page` 已做了 `lstrip('\ufeff')`，两个模块不一致。带 BOM 的知识页面在 `--search` 和 `--summarize` 中被判定为无 frontmatter，summary 完全不可见。

**修复方案:** 统一 frontmatter 提取逻辑到公共模块，所有入口都先 `lstrip('\ufeff')`。

---

### 1.6 `split('---', 2)` 对 frontmatter 内 `---` 的误分割
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 85%**
**文件:** `scripts/ingest_helper.py` 第 335 行, `scripts/extract_frontmatter.py` 第 44 行

如果 YAML frontmatter 使用 block scalar 且内容包含 `---`：

```yaml
---
summary: |
  Part 1
  ---
  Part 2
---
# Title
```

`split('---', 2)` 会在第二个 `---`（YAML 内容中的）处提前截断，parts[1] 是截断的 YAML，解析报错。

**修复方案:** 改用逐行扫描找行首独立的 `---`，或使用 `python-frontmatter` 库。

---

### 1.7 YAML frontmatter 中的类型污染
> **修复状态: ⚠️ 部分修复**（2026-05-29 execution）— `utils.extract_frontmatter` 已做 dict 类型检查和非 dict 回退，但 `summary` 等字段的使用处未做运行时类型强制转换

**置信度: 85%**
**文件:** `scripts/extract_frontmatter.py`, 第 193 行

用户写 `summary: key: value` 时 YAML 解析为嵌套 dict。`--search` 中 `summary = fm.get('summary', '').lower()` 对 dict 调用 `.lower()` 抛 `AttributeError`。

**修复方案:** 提取字段时做类型检查和强制转换。

---

### 1.8 `extract_headings` 不区分 code block 内外的 `#`
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 85%**
**文件:** `scripts/ingest_helper.py`, 第 61-71 行

```python
match = re.match(r'^(#{1,6})\s+(.+?)(?:\s+#*)?$', line.strip())
```

不跟踪代码块围栏状态。`#!/bin/bash`、`# comment` 等在代码块内的行被误识别为标题。影响 `--report` 的 heading 计数和 lint 的 `NO_H1`/`MULTI_H1` 检查。

**修复方案:** 跟踪代码块围栏（` ``` ` 和 `~~~`）状态，跳过其中的 heading-like 行。

---

### 1.9 `--suggest-name` 参数解析歧义
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 82%**
**文件:** `scripts/ingest_helper.py`, 第 618-627 行

只传 heading 和 knowledge_space 路径（不传 source_path）时，knowledge_space 路径会被误认为 source_path。无法区分两种可选位置参数。

**修复方案:** 改用 `--source` 和 `--knowledge-space` 命名参数。

---

### 1.10 lint 跨页面重复 heading 检查产生大量误报
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 85%**
**文件:** `scripts/ingest_helper.py`, 第 479-490 行

`DUP_HEADING` 在全局范围比较 heading。10 个不同源文件的知识页面都有 `# 概述` 会报 10 个错误，但它们来自完全不同的文档，语义不冲突。

**修复方案:** 仅在同一源文件的 knowledge pages 之间检查，或将 `DUP_HEADING` 降级为 warning。

---

## 二、安全漏洞

### 2.1 路径穿越（Path Traversal）— 可任意读写文件
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 95%**
**文件:** `scripts/ingest_helper.py` 第 299-303 行、第 547-549 行; `scripts/extract_frontmatter.py` 第 61-80 行; `scripts/convert.py` 第 358-367 行

Agent 提供的 `filename` 字段被直接拼接到路径中，没有做 `resolve().is_relative_to()` 校验。

```python
# ingest_helper.py:299-303 mark_complete
for p in pages:
    page_path = kb_path / p['filename']   # 无路径穿越检查

# ingest_helper.py:547-549 delete_pages
page_path = kb_path / p['filename']
if page_path.exists():
    page_path.unlink()   # 可删除任意文件
```

- `--complete`: 读取任意文件验证存在性
- `--delete-pages`: **删除任意文件**
- `--file` / `--related`: 读取任意文件内容
- `convert.py`: work-index.json 中的 rel_path 直接用于构建源/目标路径

**修复方案:** 在所有 `kb_path / filename` 操作后加入 `resolved = (kb_path / filename).resolve()`; 拒绝任何 `is_relative_to(kb_path)` 为 False 的路径。

---

### 2.2 目录级软链接绕过安全检查
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 85%**
**文件:** `scripts/scan.py`, 第 98 行

```python
if filepath.is_symlink():
    continue
```

`scan.py` 只跳过文件级软链接，但 `rglob('*')` 会**跟随目录级软链接**深入遍历。如果 `work_space/secret -> ~/.ssh/`，所有 SSH 密钥都会被扫描、hash、甚至被 convert 后暴露给 Agent。

**修复方案:** 在 rglob 遍历后检查 `filepath.resolve().is_relative_to(work_path.resolve())`，或使用 `follow_symlinks=False`。

---

### 2.3 硬链接绕过检查
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 80%**

硬链接不是软链接，`is_symlink()` 返回 False，但指向的可能是系统敏感文件。扫描时会被当作普通文件处理。

---

### 2.4 `convert.py` 不检查 symlink
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 80%**
**文件:** `scripts/convert.py`, 第 358 行

scan.py 跳过 symlink，但 convert.py 的 `convert_all` 直接打开 index 中的文件路径，不检查 `is_symlink()`。scan 和 convert 之间的时间差内，work_space 中可能被加入指向敏感文件的 symlink。

**修复方案:** convert.py 在打开文件前增加 symlink 检查。

---

### 2.5 `pdftotext` 子进程调用使用未验证路径
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 80%**
**文件:** `scripts/convert.py`, 第 79-81 行

```python
subprocess.run(['pdftotext', str(src), str(txt_temp)], ...)
```

`str(src)` 和 `str(txt_temp)` 来源于 work-index.json 的 `rel_path`。如果 work-index.json 被篡改，任意路径会作为参数传递给外部命令。

**修复方案:** 在调用 subprocess 前验证路径在预期目录内。

---

## 三、状态机与工作流完整性

### 3.1 缺少中间态，多步操作暴露在半完成风险中
> **修复状态: ⚠️ 部分修复**（2026-05-30）— operation locks（`.locks/`）已追踪操作步骤（`delete-pages` / `complete` / `undo`），但完整中间态状态机（`converting`/`ingesting`/`pending_delete`）仍需架构级 redesign

**严重程度: Critical**

完整的 ingest 流程包含 convert → agent 分析 → agent 写文件 → `--delete-pages` → agent 写新文件 → `--complete` → `--build-index` 等多个外部步骤。但状态只有 4 个离散值（`new/current/stale/deleted`），没有 `converting`、`ingesting`、`pending_delete` 等中间状态。

一旦 Agent 在任意两步之间崩溃或用户中断，系统无法从状态推断出"已经进行到哪一步"。例如 `--delete-pages` 执行后状态仍为 `stale`，系统无法区分"尚未开始清理"和"已清理完毕等待写新页面"。

---

### 3.2 deleted 文件恢复时被错误标记为 `new` 而非 `stale`
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 95%**（代码验证确认）
**文件:** `scripts/scan.py`, 第 146-148 行

场景：文件 ingest(hash=A) → 改为 hash=B → 删除 → 以 hash=B 恢复。
- 进入 else 分支（line 142，因为 entry['hash']==B == file_hash==B）
- line 144: `ingested_hash(A) == file_hash(B)` → False
- line 148: status = `'new'`

但正确应该是 `stale`——因为已有知识页面（基于 hash=A）与当前内容(hash=B)不同。`new` 状态不触发 `--delete-pages`，旧 knowledge_pages 变成隐形孤儿。

---

### 3.3 `new` 状态可能携带旧的 `knowledge_pages`
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 90%**

接上条，deleted 文件恢复为 `new` 时，scan.py 不清除 `knowledge_pages` 字段。该条目变成：status=`new`（语义：从未 ingest），但 `knowledge_pages` 列表非空（指向旧页面）。后续 Agent 看到 `new` 文件不会调用 `--delete-pages`，导致旧页面与新页面可能共存或覆盖。

---

### 3.4 原子写入只保证单文件写入原子，不保证"读-改-写"序列原子
> **修复状态: ✅ 已修复**（2026-05-30）— `index_transaction` + `read_index_locked` 已引入 `fcntl.flock` 文件锁（companion `.json.lock` 文件），Windows 回退到无锁原子写入

**置信度: 90%**

所有脚本都遵循"读 index → 内存修改 → 写 .tmp → os.replace"模式。如果两个 Agent 同时操作，后一个写入会完全覆盖前一个的修改。没有文件锁（`fcntl.flock`）。

```
1. Agent A 读取 index
2. Agent B 读取 index
3. Agent A --complete 文件 X，写入 index_A
4. Agent B --complete 文件 Y，写入 index_B
5. 最终结果只有文件 Y 的变更，文件 X 的变更丢失
```

---

### 3.5 `--delete-pages` 后崩溃 = 不可逆的知识丢失
> **修复状态: ✅ 已修复**（2026-05-30）— `.archive/` 备份 + retention TTL（默认7天）+ `--undo` / `--restore-archive` 已完整实现

**置信度: 90%**
**文件:** `scripts/ingest_helper.py`, 第 547-550 行

`--delete-pages` 是物理删除文件（`page_path.unlink()`），没有快照或备份。如果 Agent 在删除旧页面后、写新页面前崩溃，"上次人工审核过的知识沉淀"永久丢失。这与 design.md 中"删除 work 文件时保留 knowledge"的哲学矛盾。

**修复方案:** `--delete-pages` 不真删除，而是移入 `knowledge_space/.archive/`，待 `--complete` 成功后再清理。

---

### 3.6 `--delete-pages` 不重置状态，造成半完成态
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 90%**
**文件:** `scripts/ingest_helper.py`, 第 519-565 行

`--delete-pages` 清除了 knowledge_pages 但保留了 `status`、`ingested_at`、`ingested_hash`。如果在 `--delete-pages` 和 `--complete` 之间 Agent 中断，系统进入不可恢复的半完成态：页面已删除、索引说已 ingest、但没有实际页面。

---

### 3.7 scan→convert→ingest 流水线中的外部修改 Race
> **修复状态: ⚠️ 部分修复**（2026-05-30）— `mark_complete()` 已增加实时 source hash 校验，complete 阶段可检测源文件在 scan 后被修改并 abort；但 convert 阶段仍可能基于旧 cache 运行，需状态机中间态或时间戳校验机制彻底根治

**置信度: 85%**

1. `scan.py` 运行，文件 F 状态为 `current`
2. 用户修改 F
3. `convert.py` 运行（尚未重新 scan），看到 status=`current`，直接跳过转换
4. Agent 基于旧的 md-cache 做 ingest，最终把旧内容标记为 `current`
5. 下次 scan 才发现 hash 变了，标记为 stale——但此时 knowledge pages 已经是错误的旧内容

**缓解:** `mark_complete()` 的实时 hash check 可在 complete 阶段拦截（若源文件已修改则 abort 并提示重新 scan），但无法阻止 convert 阶段基于旧 cache 运行。

---

### 3.8 Stale 文件在 re-ingest 前再次被修改
> **修复状态: ✅ 已修复**（2026-05-30）— `mark_complete()` 已增加实时 source hash 校验（`utils.compute_hash_stable`），源文件在 scan 后被修改则 abort 并提示 "Run scan.py first"

**置信度: 85%**
**文件:** `scripts/ingest_helper.py`

`mark_complete` 在 staging move 前计算当前源文件 hash，与 work-index 中存储的 hash 比对。不匹配时返回 exit code 1 并提示用户重新 scan，防止基于旧 md-cache 完成 ingest。

---

### 3.9 权限错误导致"存在的文件"被标记为 deleted
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 85%**
**文件:** `scripts/scan.py`, 第 109-117 行

`PermissionError` 被 `except OSError` 捕获，文件从 `current_files` 中 discard。后续"标记删除"逻辑将其视为已删除。权限错误 ≠ 文件不存在。

**修复方案:** 区分 `FileNotFoundError` 和 `PermissionError`，后者保持原有状态不变。

---

### 3.10 流式读取过程中文件被修改，产生"幽灵 hash"
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 80%**
**文件:** `scripts/scan.py`, 第 24-27 行

`compute_hash` 以 64KB chunk 读取文件。如果用户在读取过程中覆盖或追加文件，最终 hash 既不是修改前的也不是修改后的，而是一个混合状态的非法值。

---

### 3.11 超大文件 / FIFO 导致阻塞
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 80%**

`is_file()` 对 FIFO 返回 True，读取无写入端的 FIFO 会永久阻塞。无文件大小上限检查。

**修复方案:** 增加文件大小上限（如 500MB）和 `stat.S_ISREG()` 检查。

---

### 3.12 work-index 损坏重建后三重不一致
> **修复状态: ❌ 未修复** — 需反向恢复逻辑（从 knowledge page frontmatter `source` 字段恢复映射）

**置信度: 85%**
**文件:** `scripts/scan.py`, 第 84-87 行

重建为空 index 后：work-index 认为所有文件都是 `new`；磁盘上已存在大量 knowledge pages；index.md 可能仍显示旧目录。没有反向恢复逻辑（从 knowledge page 的 frontmatter `source` 字段恢复映射）。

---

### 3.13 convert.py 的 skip 逻辑可被状态绕过
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 80%**
**文件:** `scripts/convert.py`, 第 370-374 行

只要 status 被任何原因设为 `current`，convert 就跳过，不验证实际文件内容。如果状态被手动修改或 scan 误判，就会跳过本应转换的文件。

---

### 3.14 Deleted 记录在索引中无限累积
> **修复状态: ❌ 未修复** — 需 `--prune-deleted` 或自动清理机制

**置信度: 75%**

没有垃圾回收机制。频繁增删文件后 work-index.json 中 `deleted` 条目越来越多。应增加 `--prune-deleted` 或自动清理超过 N 天的 deleted 条目。

---

### 3.15 Deleted 文件的 knowledge pages 在两层索引中状态不一致
> **修复状态: ✅ 已修复**（2026-05-31）— `extract_frontmatter.py` 已引入 `_load_page_status_map()` 读取 `work-index.json`，`--summarize`/`--search`/`--all`/`--related` 统一过滤 deleted 状态的知识页面，与 `--build-index` 行为对齐

**置信度: 80%**

文件 deleted 后，`--build-index` 不再将其列入 index.md。但 `--summarize`/`--search` 直接扫描磁盘，仍会找到并展示旧 knowledge pages。存在两个独立的"索引"且不同步。

---

### 3.16 批量沉淀部分失败无回滚
> **修复状态: ⚠️ 部分修复**（2026-05-30）— 单文件 `--undo` + `.staging/` 机制已实现，但批量多文件事务边界仍缺失

**置信度: 80%**

批量 ingest 10 个文件，前 5 个 `--complete` 成功，第 6 个失败。没有事务边界。系统进入部分更新状态，无法整体回滚。

---

## 四、格式转换质量

### 4.1 `.txt` 文件编码检测缺失导致中文乱码
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 90%**
**文件:** `scripts/convert.py`, 第 23 行

```python
with open(src, 'r', encoding='utf-8', errors='replace') as f:
    content = f.read()
```

GBK/Big5/Shift-JIS 编码的 `.txt` 文件，所有中文字符变成 `�`。Agent 基于乱码生成的知识页面是无意义内容。

**修复方案:** 引入 `chardet` 做编码猜测，或尝试常见编码并选择最佳解码结果。

---

### 4.2 HTML 转换完全丢失结构信息
> **修复状态: ✅ 已修复**（2026-05-29 execution）— `convert.py` 已改用 `markdownify` 保留 heading、列表、链接、表格等 markdown 语义

**置信度: 90%**
**文件:** `scripts/convert.py`, 第 55-57 行

`soup.get_text(separator='\n')` 把所有 HTML 结构展平为纯文本。`<table>` 变成无结构的段落堆砌，`<ul><li>` 列表变成无标记的文本块，`<a>` 链接 URL 完全丢失，`<h1>`-`<h6>` 不保留为 markdown 标题。

**修复方案:** 使用 `html2text` 或 `markdownify` 保留 heading、列表、链接、表格的 markdown 语义。

---

### 4.3 PDF 转换失败时保留旧缓存
> **修复状态: ✅ 已修复**（2026-05-29 execution）

**置信度: 90%**
**文件:** `scripts/convert.py`, 第 376-384 行

转换失败时只打印错误并计数，不清理 `converted_path`。旧的 md-cache 文件仍在，`--report` 读到过时内容，Agent 基于过期缓存生成知识页面。

**修复方案:** 转换失败时将 `converted_path` 设为 `null` 或增加 `conversion_error` 标记。

---

### 4.4 `.rst` / `.org` 标题格式不被识别
> **修复状态: ❌ 未修复** — 需轻量级 RST/ORG 标题解析器

**置信度: 85%**
**文件:** `scripts/convert.py`, 第 323-325 行

当作纯文本直接复制到 md-cache。RST 的 `===` underline 标题和 ORG 的 `* Heading` 不被 `extract_headings` 识别。`--report` 报告为 "0 headings"，Agent 无法获得结构信息。

**修复方案:** 为 RST 和 ORG 增加轻量级标题识别转换。

---

### 4.5 DOCX 表格合并单元格处理错位
> **修复状态: ❌ 未修复**

**置信度: 80%**
**文件:** `scripts/convert.py`, 第 263-264 行

`row.cells` 返回物理单元格，合并后逻辑单元格的网格位置信息丢失。简单补齐空字符串无法重建正确网格结构。

---

### 4.6 DOCX 只识别含 "Heading" 的 style name
> **修复状态: ❌ 未修复**

**置信度: 80%**
**文件:** `scripts/convert.py`, 第 196 行

只检查 `'Heading' in style_name`，中文版样式名（如"标题 1"）和自定义标题样式丢失。应同时检查 `style_id` 或基于大纲级别判断。

---

### 4.7 图片资源在 md-cache → knowledge_space 迁移中链接断裂
> **修复状态: ❌ 未修复** — 需图片迁移策略

**置信度: 85%**

convert.py 生成的图片路径 `./proposal.assets/image001.png` 相对于 md-cache 目录。知识页面在 `knowledge_space/` 根目录，相对路径失效。SKILL.md 和 design.md 完全没有提及图片/资源迁移策略。

---

### 4.8 md-cache 无清理机制
> **修复状态: ❌ 未修复** — 需 `--gc-cache` 或自动清理

**置信度: 75%**

convert.py 只跳过 deleted 文件，从不删除已有缓存。长期使用后 md-cache 中积累数百个过时缓存文件。

---

## 五、工作流与用户体验缺陷

### 5.1 没有 Undo / Rollback 机制
> **修复状态: ✅ 已修复**（2026-05-30）— `--undo` + `.archive/` 备份 + `--restore-archive` + `--list-archive` 已完整实现

**置信度: 90%**

如果 Agent 拆分策略不好或生成了低质量知识页面，无法回退。`--delete-pages` 不是 undo——它不重置文件状态，且物理删除无备份。也没有版本历史（`.versions/`）或 work-index 滚动备份。

---

### 5.2 用户手动编辑 knowledge page 后被 stale 全量替换覆盖
> **修复状态: ✅ 已修复**（2026-05-30）— `merge_preserved_frontmatter()` 在 re-ingest 时从 `.archive/` 恢复用户编辑的 `summary`/`tags`/`related` 到新生成的知识页面

**置信度: 85%**

全量替换策略把 knowledge page 视为"完全派生、不可人工维护"的制品。但 frontmatter 中的 `summary`、`tags`、`related` 明显是需要人工精修的元数据。用户手动编辑后被覆盖，惩罚了主动维护行为。

**修复方案:** `--delete-pages` 将旧页面移至 `.archive/` 保留；`--complete` 时 `_merge_from_archive()` 调用 `utils.merge_preserved_frontmatter()` 将旧页面的 `summary`/`tags`/`related` 合并到新页面。若旧页面无 frontmatter、archive 已过期、或 Agent 改了文件名，则跳过合并。

---

### 5.3 没有 .wikiignore / 黑名单机制
> **修复状态: ✅ 已修复**（2026-05-29 execution）— `scan.py` 已实现 `load_wikiignore()` 和 `matches_wikiignore()`，支持通配符模式、目录模式（末尾 `/`）和子路径匹配

**置信度: 85%**

用户无法排除特定目录或文件。scan 的排除列表是硬编码的。缺少 `.wikiignore` 文件、`work-index.json` 中的排除模式、`scan.py` 的 `--exclude` 参数。

---

### 5.4 文件重命名导致知识静默断连
> **修复状态: ✅ 已修复**（2026-05-29 execution）— `scan.py` 已实现 `detect_and_migrate_renames()`：通过 hash 匹配检测重命名，自动迁移 knowledge_pages、ingested_at、ingested_hash 和状态，清理旧 md-cache

**置信度: 85%**

用户重命名文件时：旧路径标记为 `deleted`；新路径标记为 `new`；旧的知识页面变成孤儿，没有任何主动通知。用户完全不知道知识已经被断连，直到手动跑 `--lint`。

---

### 5.5 `--complete` 不验证知识页面质量
> **修复状态: ⚠️ 部分修复**（2026-05-29 execution）— 已验证非空、H1 存在、frontmatter 可解析，但未验证 summary 存在及 heading 匹配

**置信度: 85%**
**文件:** `scripts/ingest_helper.py`, 第 299-303 行

标记完成时只检查文件是否存在，不验证：
- 是否有且仅有一个 `#` 标题
- 是否有 `summary` frontmatter
- 内容是否为空
- 标题是否与声明的 heading 匹配

---

### 5.6 `--complete` 的 JSON 通过命令行传递，极端脆弱且有长度限制
> **修复状态: ✅ 已修复**（2026-05-29 execution）— 支持 `--pages @file.json`

**置信度: 85%**
**文件:** `scripts/ingest_helper.py`, 第 602 行

`pages_json = sys.argv[4]`，JSON 包含换行或引号时 shell 转义极易出错。50+ 页面时可能超出 shell 命令行长度限制（POSIX 通常 128KB-2MB，旧 Windows 仅 8192 字符）。

**修复方案:** 支持 `--pages-file <path>` 从文件读取 JSON。

---

### 5.7 没有 Merge / Split / Edit 知识页面的操作
> **修复状态: ❌ 未修复** — 需新增 CLI 命令

用户无法合并两个页面、拆分一个已有页面、或直接编辑知识页面的 summary/tags（只能通过重新 ingest 源文件）。

---

### 5.8 用户直接在 `knowledge_space/` 创建的 `.md` 文件处理不一致
> **修复状态: ❌ 未修复**

**置信度: 80%**

手动创建的文件（不符合命名规范、不在 work-index 中）：
- `--lint` 标记为 `ORPHAN`
- `--search` 和 `--summarize` **会包含它**
- `--build-index` **不会包含它**
- 搜索结果和索引不同步

---

### 5.9 低质量 Summary 污染查询管道且无法原位修复
> **修复状态: ❌ 未修复** — 需 `--edit-summary` 工作流

**置信度: 85%**

Agent 写了模糊的 summary（如"讨论了技术细节"）后，每次查询的渐进式披露都被此 summary 误导。没有独立的 `--edit-summary` 工作流，修复必须走完整的 re-ingest。

---

### 5.10 50页 PDF 的拆分策略决策过载
> **修复状态: ❌ 未修复** — 需启发式自动拆分辅助

**置信度: 85%**

一本 50 页技术白皮书转为 15,000 行 md-cache，300+ heading。系统仅提供基于行数的阈值建议（<50行单页，<150行拆2-3页），对语义决策几乎无帮助。`--report` 只展示前 20 个 heading。Agent 消耗大量 token 理解和拆分。

---

### 5.11 子标题层级调整的隐式规则歧义
> **修复状态: ❌ 未修复** — 需 `--normalize-headings` 工具脚本

**置信度: 80%**

设计文档只说"调整子标题以保持相对深度"，未给出明确算法定义。Agent 是概率模型，对数字层级偏移容易出错，尤其是深度超过 4 层的嵌套结构。建议增加 `--normalize-headings` 工具脚本。

---

### 5.12 "噪音"与"琐碎内容"的定义完全主观
> **修复状态: ❌ 未修复**

**置信度: 80%**

"移除工作区特有的噪音"和"不要为琐碎内容创建知识页面"是规范性模糊建议。不同 Agent 实例对同一文件的判断可能不一致，导致知识库质量出现时间维度上的漂移。

---

### 5.13 文件名生成与实际写入的 Heading 不一致
> **修复状态: ⚠️ 部分修复**（2026-05-29 execution）— lint 新增 `HEADING_MISMATCH` 检查，但 `--complete` 提交时不校验

**置信度: 80%**

Agent 调用 `--suggest-name '# 项目概述'` 得到 `a3f2d1-overview.md`，但实际写入时标题写成了 `# 项目概述（已修订）`。`--complete` 不校验 heading 是否真实存在于对应文件内。

---

### 5.14 手动修改 knowledge page heading 后，index.md 与磁盘永久不一致
> **修复状态: ✅ 已修复**（2026-05-29 execution）— lint 新增 `HEADING_MISMATCH`，`build_index` 读取磁盘实际 H1

**置信度: 80%**

`build_index` 使用 work-index.json 中的缓存 heading，不读取磁盘上的实际 H1。lint 不检查 heading mismatch。系统内存在两个"真相来源"。

---

### 5.15 Stale 全量替换的级联工作量爆炸
> **修复状态: ❌ 未修复** — 需增量 ingest / diff 模式

**置信度: 80%**

用户一次性修改 20 个 work 文件（如全局替换术语），全部标记为 stale。每个需要 `--delete-pages` → 重新读取 → 重新分析 → 重新转写 → `--complete`，可能对应 60 个页面、数百次工具调用。

---

### 5.16 无 Diff / 预览模式，破坏性变更不可见
> **修复状态: ❌ 未修复** — 需 `--dry-run` / `--preview-reingest`

**置信度: 80%**

用户想知道"这次修改会让知识库发生什么变化"——系统无法回答。`--delete-pages` 是物理删除，不是逻辑标记。没有 `--preview-reingest` 或 `--dry-run` 模式。

---

### 5.17 Lint 仅报告无自动修复
> **修复状态: ❌ 未修复** — 需 `--fix` 自动修复模式

**置信度: 75%**

`--lint` 发现 30 个页面缺失 frontmatter、15 个 NO_H1、8 个 orphan——只打印列表。Agent 需要逐个文件手动修复。建议增加 `--fix` 自动修复模式。

---

### 5.18 "批量更新 10+ 页面前先询问用户"无强制执行机制
> **修复状态: ❌ 未修复** — 代码层面无计数拦截逻辑

**置信度: 75%**

SKILL.md 中的规则是提示工程层面的软约束，不是代码层面的硬校验。`ingest_helper.py` 没有计数逻辑来拦截批量操作。

---

## 六、slugify 与文件名问题

### 6.1 slugify 对全 emoji/特殊字符 heading 退化为固定值 `page`
> **修复状态: ✅ 已修复**（2026-05-29 execution）— 空结果时用 SHA256 哈希生成 `page-{hash}`

**置信度: 85%**

全部 emoji 或特殊字符的 heading 经 `slugify` 处理后返回 `'page'`。同一文件内多个此类 heading 产生文件名冲突。

### 6.2 6 位 MD5 前缀的 birthday collision 风险
> **修复状态: ✅ 已修复**（2026-05-29 execution）— 改用 SHA256 12 位前缀

**置信度: 80%**

1000+ 知识页面时不同 heading+source_path 产生相同 6 位 MD5 前缀的概率约 3%。结合 slugify 退化问题，冲突可能实际发生。且与 scan.py 的 SHA256 哈希不一致。

### 6.3 slugify 未覆盖完整 CJK 字符集
> **修复状态: ⚠️ 部分修复**（2026-05-29 execution）— 已覆盖基本 CJK + Ext A + 日文 + 韩文，Extension B-G 等未覆盖

**置信度: 75%**

正则只白名单了基本 CJK 和 Extension A，未覆盖 Extension B-G、注音符号扩展、韩文 Jamo 扩展等。

---

## 七、可扩展性瓶颈

### 7.1 `--search` 性能 O(N) 全文件读取，无缓存
> **修复状态: ❌ 未修复** — 需预建元数据索引

**置信度: 90%**
**文件:** `scripts/extract_frontmatter.py`, 第 163-233 行

每次搜索都要读取所有 `.md` 文件并解析 frontmatter。500+ 页面时明显变慢。应引入内存缓存或预建元数据索引。

### 7.2 `work-index.json` 无并发控制，全量重写
> **修复状态: ✅ 已修复**（2026-05-30）— `index_transaction` + `read_index_locked` 已引入 `fcntl.flock` 文件锁（companion `.json.lock` 文件），Windows 回退到无锁原子写入

**置信度: 85%**

每次修改都读取整个 JSON、修改、写回。1000+ 文件时可能达到数 MB。多个 Agent 会话同时操作会导致数据丢失。

### 7.3 `index.md` 无限增长，没有分页
> **修复状态: ❌ 未修复** — 需分页/过滤机制

**置信度: 82%**

200+ 知识页面时 index.md 变成 400+ 行的单一文件，渐进式披露的第一步就已经过载。没有按 tag 过滤、按时间范围筛选或分页显示的机制。

### 7.4 搜索只支持单关键词
> **修复状态: ❌ 未修复** — 需布尔查询/语义搜索

**置信度: 80%**

不支持多词查询、布尔操作、语义搜索，也不搜索正文内容。用户问 "X 和 Y 的对比" 时，除非 heading/summary 恰好包含这些关键词，否则返回零结果。

### 7.5 `--related` 只追踪第一个 related 页面
> **修复状态: ✅ 已修复**（2026-05-29 execution）— 改为 BFS 遍历所有 related（最大深度 5）

**置信度: 75%**
**文件:** `scripts/extract_frontmatter.py`, 第 258-260 行

`related: [a.md, b.md, c.md]` 只 follow `a.md`。其余相关页面的信息被丢弃。

---

## 八、文档一致性问题

### 8.1 SKILL.md 和 SKILL_CN.md 不同步
> **修复状态: ✅ 已修复**（2026-05-29 execution）

- SKILL.md 有 `## Prerequisites` 部分（pip install 命令），SKILL_CN.md 没有
- SKILL_CN.md 提到排除隐藏目录，SKILL.md 没有（虽然代码中有）
- Agent 名称不一致（SKILL.md 用 "Kimi workflow" + "Agent"，SKILL_CN.md 统一用 "Kimi"）

### 8.2 `.tmp` 文件写入失败时无清理
> **修复状态: ✅ 已修复**（2026-05-29 execution）— `atomic_write_json`/`atomic_write_text` 已增加 try/except 清理

原子写入模式在 `json.dump` 失败时（如磁盘满）不会清理 `.tmp` 残留文件。应使用 try/finally 确保清理。

---

## 九、正面发现（设计优点）

- **YAML 解析安全**: 全部使用 `yaml.safe_load()`，无任意代码执行风险
- **原子写入**: scan.py、convert.py、ingest_helper.py 均使用 write-to-tmp-then-rename 模式
- **版本迁移**: scan.py 有 `migrate_index()` 函数处理版本升级
- **错误处理**: JSON 解码错误被一致捕获，脚本报告损坏而非崩溃
- **软链接感知**: scan.py 明确跳过文件级软链接
- **输入验证**: `mark_complete` 验证 pages JSON 结构、检查重复文件名、验证文件存在性
- **核心哲学合理**: 双区分离、扁平化、渐进式披露、Agent 主导拆分

---

## 十、修复优先级建议（更新至 2026-05-30）

| 优先级 | 建议修复项 | 预估工作量 | 状态 |
|--------|-----------|-----------|------|
| **P0** | ~~修复 `extract_frontmatter.py` BOM 处理与 `--search` 中文匹配；修复 lint `content` 变量泄漏；为 `suggest_filename` 增加计数器防同一文件内冲突；增加路径穿越校验（`resolve().is_relative_to()`）；增加目录 symlink 防御~~ | 小 | ✅ 已全部完成 |
| **P1** | ~~引入文件锁保护 work-index.json；`--delete-pages` 改为移至 `.archive/` 延迟删除；`convert.py` 增加编码检测（chardet）；PDF 失败时清空 `converted_path`；修复 deleted→new 状态恢复逻辑；区分 PermissionError 与 FileNotFoundError；frontmatter merge 保留用户编辑；实时 hash check 防止 stale 二次修改~~ | 中 | ✅ 已完成 |
| **P1** | ~~HTML 改用 `markdownify` 保留结构~~ | 中 | ✅ 已修复 |
| **P1** | ~~stale 全量替换覆盖用户手动编辑的 `summary`/`tags`/`related`~~ | 中 | ✅ 已修复（frontmatter merge from archive）|
| **P2** | ~~引入事务性 staging 机制；`--pages-file` 从文件读 JSON；`--related` 广度优先；统一 frontmatter 提取为公共模块；lint 增加 heading mismatch / broken related 检查~~ | 中 | ✅ 已完成 |
| **P2** | `--preview-reingest` / `--dry-run` 模式；`--edit-summary` 原位修复 | 中 | ❌ 待修复 |
| **P3** | 增加语义搜索/embedding 索引；版本历史（`.versions/`）；启发式自动拆分辅助脚本；`--fix` 自动修复 lint 问题；~~.wikiignore 支持~~；md-cache GC；`--prune-deleted` | 大 | ❌ 长期规划（.wikiignore 已修复） |

---

## 十一、修复执行记录

### 第一阶段（2026-05-29）
本次 execution 依据计划 `docs/superpowers/plans/2026-05-29-llm-wiki-code-bugfix.md` 完成，严格按 Task 逐个执行并验证。

### 第二阶段（2026-05-30 上）
新增 staging 机制、operation locks、archive/undo、文件锁、GC 清理等架构级改进。

### 第三阶段（2026-05-30 下）
依据计划 `docs/superpowers/plans/2026-05-30-frontmatter-merge-hash-check.md` 完成：
- **Feature 2（Hash Check）**: `mark_complete()` 在 staging move 前增加实时 source hash 校验，源文件在 scan 后被修改则 abort（exit code 1），防止基于旧 cache 完成 ingest。
- **Feature 1（Frontmatter Merge）**: `--delete-pages` 将旧页面 archive 保留；`--complete` 时 `_merge_from_archive()` 调用 `utils.merge_preserved_frontmatter()` 将旧页面的 `summary`/`tags`/`related` 合并到新页面，保护用户手工编辑的元数据。
- 新增 24 个测试（12 单元 + 10 集成），全量测试 135 passed, 1 skipped。

### 修复统计

| 状态 | 数量 | 占比 | 说明 |
|------|------|------|------|
| ✅ 已修复 | 39 | 57% | 代码级 bug 全部解决，安全漏洞全部封堵，并发控制、undo、frontmatter 保护已补齐 |
| ⚠️ 部分修复 | 7 | 10% | 核心逻辑已修复，边界场景或配套机制未补齐 |
| ❌ 未修复 | 20 | 29% | 超出代码级 bugfix 范围，需架构 redesign 或新增功能 |

### 已修复清单（39 项）

**代码级 Bug（8 项）**: 1.1 lint content 泄漏、1.2 中文搜索、1.3 CJK 字数、1.4 heading 覆盖、1.5 BOM、1.6 frontmatter 误分割、1.8 code block heading、1.10 DUP_HEADING 误报

**安全漏洞（5 项）**: 2.1 路径穿越、2.2 目录软链接、2.3 硬链接、2.4 convert symlink、2.5 pdftotext 路径验证

**状态机（10 项）**: 3.2 deleted→new 错误、3.3 new 携带旧 pages、3.4 文件锁（fcntl.flock）、3.5 archive/undo 备份、3.6 delete-pages 不重置、3.8 stale 二次修改（hash check）、3.9 权限错误标 deleted、3.10 幽灵 hash、3.11 FIFO/超大文件、3.13 convert skip 绕过

**转换质量（3 项）**: 4.1 编码检测、4.2 HTML 改用 markdownify、4.3 PDF 失败保留缓存

**工作流（8 项）**: 5.1 undo/rollback、5.2 frontmatter merge 保留用户编辑、5.3 `.wikiignore` 黑名单、5.4 重命名自动迁移、5.6 `--pages @file`、5.14 heading 不一致（lint + build_index 读磁盘 H1）

**文件名（2 项）**: 6.1 slugify emoji、6.2 MD5 collision

**可扩展性（2 项）**: 7.2 并发控制（文件锁）、7.5 BFS related

**文档/其他（2 项）**: 8.1 文档同步、8.2 tmp 清理

### 部分修复清单（7 项）

| 问题 | 已做 | 未做 |
|------|------|------|
| 1.7 YAML 类型污染 | `extract_frontmatter` 做 dict 检查 | `summary` 字段使用处未做运行时类型转换 |
| 3.1 缺少中间态 | operation locks 追踪步骤 | 完整中间态状态机仍需 redesign |
| 3.7 scan-convert Race | `mark_complete` hash check 可在 complete 阶段拦截 | convert 阶段仍可能基于旧 cache 运行 |
| 3.16 批量无回滚 | 单文件 `--undo` + `.staging/` 机制 | 批量多文件事务边界仍缺失 |
| 5.5 `--complete` 不验证质量 | 验证非空/H1/frontmatter | 未验证 summary 存在、heading 匹配 |
| 5.13 文件名与 heading 不一致 | lint 新增 HEADING_MISMATCH | `--complete` 提交时不校验 |
| 6.3 slugify CJK 覆盖 | 基本 CJK + Ext A + 日文 + 韩文 | Extension B-G、注音扩展、韩文 Jamo 扩展未覆盖 |

### 未修复清单（21 项，按主题分组）

**架构/状态机（2 项）**: 3.12 索引损坏恢复、3.14 deleted 累积

**转换质量（5 项）**: 4.4 RST/ORG 标题、4.5 DOCX 合并单元格、4.6 DOCX 中文样式、4.7 图片链接、4.8 md-cache GC

**工作流体验（10 项）**: 5.7 无 Merge/Split/Edit、5.8 手动 .md 不一致、5.9 summary 原位修复、5.10 PDF 决策过载、5.11 层级规则歧义、5.12 噪音主观、5.15 级联工作量、5.16 无 Diff、5.17 lint 无 fix、5.18 批量无强制

**可扩展性（3 项）**: 7.1 O(N) 搜索、7.3 index.md 无限增长、7.4 单关键词

### 测试验证

```
135 passed, 1 skipped (Windows-only)
```

- 单元测试 81 项（utils.py 全部函数 + archive/staging/lock/GC + merge_preserved_frontmatter）
- 集成测试 52 项（scan/convert/ingest/extract 端到端 + undo/staging/lock/fallback + hash-check + frontmatter-merge）

---

## 十二、总体评价

这个设计的**核心哲学（双区分离、扁平化、渐进式披露、Agent 主导拆分）是合理的**，但在工程实现上有三个结构性短板：

1. **状态机过于简化**: 把本应是"过程状态机"的系统做成了"结果快照"，任何多步操作都暴露在半完成风险中。需要引入中间态或操作日志。
2. **完全依赖 Agent 做机械决策**: 拆分策略、层级调整、噪音判断等工作本可由脚本提供 80% 的草稿，却让 Agent 从零推理，成本高且不一致。
3. **中文场景已大幅改善**（2026-05-29 execution）: 搜索、字数统计、编码处理已支持 CJK，但关键词提取仍有英文中心假设。
4. **安全边界与并发控制已补齐**（2026-05-30）: 路径穿越、软链接/硬链接、子进程路径均已增加校验；`index_transaction` 已引入 `fcntl.flock` 文件锁；`--undo` + `.archive/` 已补齐事务性保障。
5. **用户编辑保护已补齐**（2026-05-30）: `merge_preserved_frontmatter()` 在 re-ingest 时自动保留用户编辑的 `summary`/`tags`/`related`；实时 hash check 防止基于旧 cache 完成 ingest。

**建议优先补齐安全校验和中文可用性，其次补齐事务性保障，再逐步优化 Agent 的辅助工具链。**
