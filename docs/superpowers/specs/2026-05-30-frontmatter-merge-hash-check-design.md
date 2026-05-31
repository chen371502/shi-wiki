# Frontmatter 字段级合并 + 实时 Hash 校验 — 设计文档

> **日期:** 2026-05-30  
> **范围:** `llm-wiki-design/scripts/utils.py`, `llm-wiki-design/scripts/ingest_helper.py`  
> **目标:** 修复 review 中标注的 5.2（手动编辑被覆盖）和 3.8（Race condition 导致内容-hash 不匹配）  
> **约束:** 基于已有 `.archive/` 和 `compute_hash_stable` 基础设施，零 schema 变更，CLI 参数不变

---

## 1. 背景与问题

### 1.1 问题 5.2 — 手动编辑被覆盖

当前 re-ingest 流程：

```
--delete-pages → 旧页面移入 .archive/ → Agent 写新页面到 .staging/ → --complete → 新页面移到根目录
```

Agent 生成的新页面 frontmatter 完全覆盖旧页面。但用户经常会手动精修 `summary`、`tags`、`related` 等字段，这些编辑在 re-ingest 后**永久丢失**，惩罚了主动维护行为。

### 1.2 问题 3.8 — Race condition（stale 二次修改）

时间线：

```
T1: scan.py 运行，文件 F hash=A，status=stale
T2: 用户修改文件 F，hash 变为 B（但 index 中仍记录 A）
T3: Agent 基于 hash=A 的 md-cache 生成知识页面
T4: mark_complete 写入 ingested_hash=A（但此时实际文件是 B）
T5: 下次 scan，hash 仍为 B，status=current — 但知识页面内容是过时的
```

`mark_complete` 无条件把 `ingested_hash = entry.get('hash', '')`，而这个 `hash` 是最后一次 scan 的值。如果用户在 scan 和 ingest 之间又修改了文件，知识页面内容与 hash 不匹配，且系统**静默认为一切正常**。

---

## 2. 设计目标

| 目标 | 说明 |
|------|------|
| **保护用户编辑** | re-ingest 时保留用户手动维护的 `summary`/`tags`/`related` |
| **检测数据漂移** | `mark_complete` 前校验源文件 hash，防止基于过时内容标记完成 |
| **最小侵入** | 不修改 CLI 接口，不增加 Agent 认知负担 |
| **向后兼容** | 首次 ingest（无 archive）正常跳过合并；源文件不存在时跳过 hash 校验 |

---

## 3. 架构设计

### 3.1 新增/修改的组件

```
scripts/utils.py
  └── merge_preserved_frontmatter(old_path, new_path, preserved_fields)
      └── 读取旧页面 frontmatter → 读取新页面 → 合并指定字段 → 写回新页面

scripts/ingest_helper.py
  └── mark_complete()
      ├── [新增] 校验源文件 hash（Feature 2）
      │       └── hash 不匹配 → 报错退出
      ├── [已有] move_staging_to_kb()
      └── [新增] 合并保留 frontmatter（Feature 1）
              └── 遍历每个新页面 → 从 archive 读旧页面 → 调用 merge_preserved_frontmatter
```

### 3.2 依赖关系

- Feature 1 依赖 `.archive/` 基础设施（Task 4/5/6 已实现）
- Feature 2 依赖 `compute_hash_stable`（Task 3 已实现）
- 两个 Feature 之间无依赖，可独立实现和测试

---

## 4. Feature 1: Frontmatter 字段级合并

### 4.1 合并规则

**字段白名单**（默认保留）：`['summary', 'tags', 'related']`

| 场景 | 行为 |
|------|------|
| 旧页面无 frontmatter | 不合并，直接使用新页面 |
| 旧页面有 frontmatter 但白名单字段**缺失** | 使用新页面值（旧页面从未有过该字段，不存在"用户编辑"） |
| 旧页面有 frontmatter 但白名单字段**为空** | 保留空值（用户可能有意清空） |
| 旧页面有值，新页面无该字段 | 保留旧值（追加到 frontmatter） |
| 旧页面有值，新页面有值且不同 | **保留旧值** |
| 旧页面有值，新页面有值且相同 | 无变化 |
| 旧页面 frontmatter 解析错误 | 不合并，打印 warning |

### 4.2 合并时机

在 `mark_complete` 的 `move_staging_to_kb` 完成后、写入 index 之前。

```python
# mark_complete 中的插入点
if use_staging:
    moved, skipped = utils.move_staging_to_kb(kb_path, rel_path, pages)
    # <-- Feature 1 插入点：合并 frontmatter
    for p in pages:
        _merge_from_archive(kb_path, rel_path, p['filename'])
```

### 4.3 查找旧页面

旧页面在 `.archive/<source_hash>/<latest_timestamp>/<filename>` 中。使用 `utils.get_latest_archive_subdir()` 获取最新时间戳目录。

如果 archive 不存在（首次 ingest）或已过期被清理，跳过合并。

### 4.4 API 设计

```python
def merge_preserved_frontmatter(
    old_path: Path,
    new_path: Path,
    preserved_fields: list[str] = None  # 实现时内部默认设为 ['summary', 'tags', 'related']
) -> bool:
    """Merge specified frontmatter fields from old page into new page.
    
    Returns True if merge was performed, False if skipped.
    Skipped when: old file missing, old parse error, new file missing.
    """
```

### 4.5 边界条件

- **archive 已过期被清理**：`get_latest_archive_subdir` 返回 None → 跳过合并
- **旧页面和新页面文件名不同**（Agent 改了文件名）：按文件名匹配，找不到旧文件则跳过
- **旧页面有多个同名字段**（YAML 重复 key）：`yaml.safe_load` 会取最后一个值，这是预期行为
- **新页面本身无 frontmatter**：如果新页面无 frontmatter，不合并（避免将旧 frontmatter 强加到无 frontmatter 的新页面上，破坏格式）
- **合并后写回**：使用 `utils.atomic_write_text` 写回合并后的文件，避免半写文件
- **旧页面缺少某白名单字段**：视为"从未有过"，使用新页面值，不保留

---

## 5. Feature 2: 实时 Hash 校验

### 5.1 校验时机

在 `mark_complete` 的 index 写入阶段，验证 knowledge pages 之后、移动 staging 之前。

```python
# mark_complete 中的插入点
for p in pages:
    # [已有] 验证页面存在性、H1、frontmatter 可解析
    ...

# <-- Feature 2 插入点：校验源文件 hash
work_path = Path(os.environ.get('WIKI_PATH', str(Path.home() / 'wiki'))) / 'work_space'
src = work_path / rel_path
if src.exists():
    current_hash = utils.compute_hash_stable(src)
    if current_hash != entry.get('hash', ''):
        print(f"ERROR: Source file {rel_path} has been modified since last scan.")
        print("       Current hash differs from work-index. Run scan.py first.")
        return 1
```

### 5.2 校验失败行为

**严格报错退出**，不自动 re-scan。理由：
- 自动 re-scan 会静默修改 index，但 `mark_complete` 可能不是唯一需要的操作
- 报错明确引导用户重新运行完整 pipeline（scan → convert → ingest）
- 符合 fail-fast 原则

### 5.3 跳过场景

| 场景 | 行为 | 理由 |
|------|------|------|
| 源文件不存在 | 跳过校验 | 可能是 deleted 状态的误调用 |
| `entry.get('hash')` 为 None/空 | 跳过校验 | 首次 ingest 或旧数据兼容 |
| `compute_hash_stable` 抛出 OSError | 跳过校验 + warning | 如权限临时变化 |

---

## 6. 数据流 / 时序

### 6.1 Feature 1 完整时序

```
Agent: --delete-pages doc.txt
  → 旧页面 doc.md 移入 .archive/<hash>/<ts>/
  → 旧页面 frontmatter: {summary: "用户编辑的摘要", tags: ["a", "b"]}

Agent: 写新页面到 .staging/<hash>/doc.md
  → 新页面 frontmatter: {summary: "Agent 生成的新摘要"}

Agent: --complete doc.txt --pages '[{"filename":"doc.md","heading":"# Doc"}]'
  → mark_complete 调用 move_staging_to_kb
    → doc.md 从 .staging/ 移到 knowledge_space/
  → [Feature 1] 从 .archive/<hash>/<latest>/ 读取 doc.md（同名旧页面）
    → 提取 frontmatter: {summary: "用户编辑的摘要", tags: ["a", "b"]}
  → [Feature 1] merge_preserved_frontmatter
    → 新页面 summary = "用户编辑的摘要"（保留旧值）
    → 新页面 tags = ["a", "b"]（保留旧值）
    → 新页面 body 保持 Agent 生成内容
  → 写入 index，status=current
```

### 6.2 Feature 2 完整时序

```
T1: scan.py → doc.txt hash=A, status=stale
T2: 用户修改 doc.txt → hash=B
T3: Agent 基于旧 md-cache 生成知识页面
T4: Agent: --complete doc.txt --pages '[...]'
  → mark_complete [Feature 2]
    → 计算源文件 hash=B
    → 比对 entry['hash']=A
    → B != A
    → 报错退出，返回码 1
```

---

## 7. 错误处理

| 错误场景 | 行为 | 返回码 |
|----------|------|--------|
| Feature 1: archive 不存在 | 跳过合并，继续完成 | 0 |
| Feature 1: 旧页面 frontmatter 解析错误 | 打印 warning，跳过合并，继续完成 | 0 |
| Feature 1: 新页面无 frontmatter | 不合并（避免破坏格式），继续完成 | 0 |
| Feature 2: hash 不匹配 | 打印明确错误，退出 | 1 |
| Feature 2: 源文件不存在 | 跳过校验，继续完成 | 0 |
| Feature 2: hash 计算失败 | 打印 warning，跳过校验，继续完成 | 0 |

---

## 8. 测试计划

### 8.1 Feature 1 测试用例

| # | 用例 | 预期 |
|---|------|------|
| 1 | 首次 ingest（无 archive） | 不合并，frontmatter 保持 Agent 生成 |
| 2 | re-ingest，旧 summary 与新不同 | 新页面保留旧 summary |
| 3 | re-ingest，旧 tags 与新不同 | 新页面保留旧 tags |
| 4 | re-ingest，旧 related 与新不同 | 新页面保留旧 related |
| 5 | re-ingest，旧页面无 frontmatter | 不合并，无异常 |
| 6 | re-ingest，旧 summary 为空字符串 | 保留空值 |
| 7 | re-ingest，archive 已过期被清理 | 不合并，正常完成 |
| 8 | re-ingest，旧页面 frontmatter YAML 解析错误 | 打印 warning，不合并 |
| 8b | re-ingest，旧页面有值但新页面无该字段 | 保留旧值（追加到 frontmatter） |
| 9 | re-ingest，Agent 改了文件名 | 按旧文件名找不到 → 不合并 |
| 10 | re-ingest，新页面无 frontmatter | 不合并，新页面保持无 frontmatter |
| 11 | re-ingest，旧页面缺少 summary 字段 | 使用新页面的 summary（不保留） |
| 12 | re-ingest 后 undo | 恢复的旧页面应包含用户编辑的 frontmatter |
| 13 | **集成**：Feature 2 hash 校验通过 → Feature 1 合并成功 → index 更新 | 整个流程原子完成，index 正确 |

### 8.2 Feature 2 测试用例

| # | 用例 | 预期 |
|---|------|------|
| 1 | hash 匹配 | 正常完成，返回码 0 |
| 2 | hash 不匹配（用户修改了源文件） | 报错退出，返回码 1，提示重新 scan |
| 3 | 源文件不存在 | 跳过校验，正常完成 |
| 4 | `entry['hash']` 为 None | 跳过校验，正常完成 |
| 5 | hash 计算抛出 OSError | 打印 warning，跳过校验，正常完成 |
| 6 | 首次 ingest（status=new） | 正常完成（hash 可能为 None） |
| 7 | **集成**：Feature 2 通过后 Feature 1 合并成功 | index 正确更新，返回码 0 |

---

## 9. 边界条件与风险

| 风险 | 缓解措施 |
|------|----------|
| Feature 1 过度保留旧值（Agent 想更新 summary 但用户不想） | 白名单只包含 3 个字段，body 始终更新。长期可考虑 frontmatter 中增加 `auto_generated: true` 标记 |
| Feature 2 误报（文件系统时间戳变化但内容未变） | `compute_hash_stable` 使用 SHA256 内容哈希，不受时间戳影响 |
| Feature 2 影响性能（大文件 hash 计算） | `compute_hash_stable` 已使用流式读取 + 临时副本，500MB 文件 < 1 秒 |
| 两个 Feature 同时失败（hash 不匹配 + archive 不存在） | Feature 2 先执行，hash 不匹配直接退出，不会走到 Feature 1 |

---

## 10. 实现顺序

1. **先实现 Feature 2（hash 校验）**：纯防御性代码，改动最小，风险最低
2. **再实现 Feature 1（frontmatter 合并）**：依赖 archive 机制，但已有完整基础设施
3. **最后写测试**：两个 Feature 的测试用例可并行编写
