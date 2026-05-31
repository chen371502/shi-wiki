# Staging 暂存区 + 延迟 Archive 清理 + Undo 回滚 — 设计文档

> **日期:** 2026-05-30  
> **范围:** `llm-wiki-design/scripts/`  
> **目标:** 解决 re-ingest 流程中的事务一致性缺失和 Undo 缺失两个 P0 问题  
> **约束:** 基于已有 `.archive/` 和 `.locks/` 基础设施，MVP 优先，不引入长期版本历史

---

## 1. 背景与问题

当前 re-ingest 流程：`--delete-pages` → Agent 写新页面 → `--complete` → `--build-index`。任意步骤中断都会留下不可恢复的中间态：

- **Agent 在写新页面时崩溃**：旧页面已删除，新页面写了一半，索引状态混乱
- **Agent 完成但生成质量差**：用户无法回退到旧版本，只能手动重新走完整流程

## 2. 设计目标

| 目标 | 说明 |
|------|------|
| **事务一致性** | re-ingest 的任意步骤中断后，系统能识别状态并提供恢复路径 |
| **Undo 能力** | `--complete` 成功后的 7 天内，用户可以回退到 re-ingest 前的版本 |
| **最小改动** | 基于已有 `.archive/`（Task 4/5 已实现）和 `.locks/`（Task 6/7 已实现），不引入新依赖 |
| **向后兼容** | 不涉及 `work-index.json` schema 变更；现有 CLI 行为不变，只新增命令 |

## 3. 架构设计

### 3.1 新增目录结构

```
knowledge_space/
├── .staging/                          # 新增：Agent 写入新页面的暂存区
│   └── <source-hash>/                 # hash = sha256(rel_path).hexdigest()[:16]
│       ├── new-page-1.md
│       └── new-page-2.md
├── .archive/                          # 已有：delete-pages 移过来的旧页面
│   └── <source-hash>/
│       └── <timestamp>/               # 按时间戳嵌套，避免多次 re-ingest 覆盖
│           └── old-page.md
├── .locks/                            # 已有：操作锁文件
│   └── <source-hash>.json
└── <page>.md                          # 正式知识页面
```

### 3.2 Staging 机制

**核心规则**：Agent 在 re-ingest 时，**所有新 knowledge page 必须先写入 `.staging/<hash>/`**，待 `--complete` 确认后，再原子移动到根目录。

**与现有流程的集成**：

```
stale 文件准备 re-ingest
    ↓
--delete-pages doc.txt
    ├── 旧 knowledge pages → .archive/<hash>/<timestamp>/     (已有行为，按时间戳嵌套)
    ├── 索引状态重置为 new                                   (已有行为)
    └── 写入 .locks/<hash>.json:                             (扩展)
        {
          "op": "reingest",
          "rel_path": "doc.txt",
          "started_at": "2026-05-30T10:00:00",
          "steps_completed": ["delete-pages"],
          "staging_dir": ".staging/<hash>",
          "previous_ingested_hash": "abc123..."
        }
    注意：此阶段不释放 lock（lock 文件保留供后续步骤读取）
    ↓
Agent 写新页面
    └── 写入 .staging/<hash>/page-1.md, page-2.md               (新行为：改路径)
    ↓
--complete doc.txt --pages '[...]'
    ├── 检测模式：
    │   - 若 .staging/<hash>/ 存在且非空 → staging 模式（re-ingest）
    │   - 若 .staging/<hash>/ 不存在或为空 → fallback 到首次 ingest 验证
    ├── staging 模式：验证 staging 文件存在且有效
    ├── staging 文件 → 根目录（os.replace/shutil.move）         (新行为)
    ├── 更新索引为 current                                     (已有行为)
    ├── 更新 lock 文件 steps_completed 追加 "complete"
    ├── 保留 .archive/<hash>/<timestamp>/（不清理）            (新行为：延迟清理)
    └── 写入 .archive/<hash>/<timestamp>/.retention 延迟清理标记（见 §3.3）
    注意：此阶段仍不释放 lock（供 --undo 读取）
    ↓
--build-index                                                (已有行为，幂等)
    └── 触发 gc_expired_archives()                            (新行为)
```

**幂等 `--complete`**：
- **staging 模式**：如果 `--complete` 重试（步骤 4 中断后），检查根目录是否已有同名文件：
  - 若存在且内容一致（hash 匹配）→ 跳过
  - 若存在但内容不同 → 覆盖（用 staging 版本）
  - 若不存在 → 正常移动
- **首次 ingest fallback**：若 staging 不存在或为空，验证根目录中已存在的页面是否符合预期，符合则视为已完成。

> **提示**：如果 `--complete` 报告缺少 staging 文件，可能是 Agent 忘记 `--to-staging` 而直接写入了根目录。此时应检查根目录文件是否已符合预期。

### 3.3 延迟 Archive 清理

**核心规则**：`--complete` 成功后，`.archive/<hash>/<timestamp>/` **不立即删除**，保留 7 天或直到用户显式确认。

**实现方式**：

```python
# 在 mark_complete 中，替换原来的 cleanup_archive 调用
# 旧代码：
# utils.cleanup_archive(kb_path, rel_path)

# 新代码：
# 1. 不调用 cleanup_archive
# 2. 写入 .archive/<hash>/<timestamp>/.retention 文件记录保留截止时间
ttl_file = archive_dir / '.retention'
ttl_file.write_text((datetime.now() + timedelta(days=7)).isoformat())
```

**垃圾回收**：`--lint`、 `--scan` 或 `--build-index` 时检查所有 `.retention` 文件，过期的自动调用 `cleanup_archive`。

### 3.4 Undo 命令

**命令**：`python ingest_helper.py --undo <rel-path> [knowledge_space]`

**行为**：

1. 读取 `.locks/<hash>.json`，确认最近一次操作是 `reingest` 且 `steps_completed` 包含 `"complete"`
2. 读取 `.archive/<hash>/` 中最新的 `<timestamp>/` 子目录中的旧页面列表
3. **删除当前根目录中的知识页面**（由 `--complete` 时写入的 `current_pages` 列表决定，从 lock 文件或 index 中获取）
4. **从 `.archive/<hash>/<latest-timestamp>/` 恢复旧页面到根目录**
5. **恢复 `ingested_hash`**：从 lock 文件读取 `previous_ingested_hash`：
   - 若该 hash 与当前源文件 hash 一致 → 索引状态设为 `current`
   - 否则 → 索引状态设为 `stale`
6. **保留 `.archive/<hash>/<latest-timestamp>/`** 再 7 天（支持 "undo the undo"）
7. **清理 `.staging/<hash>/`**（如果存在）
8. **更新 lock 文件**：`steps_completed` 追加 `"undo"`（或清空 lock 记录）

**边界情况**：
- 如果 `.archive/<hash>/` 已被垃圾回收 → 报错："Undo window expired (archive cleaned up)"
- 如果用户手动编辑了当前知识页面 → Undo 仍会删除当前版本并恢复旧版本（用户被警告）
- 如果根目录中当前页面已被用户手动删除 → 仍恢复旧版本，lint 后续会报告状态不一致

## 4. 数据流：中断恢复

### 场景 1：Agent 在写 staging 时崩溃

**状态**：
- `.archive/<hash>/<timestamp>/` 有旧页面备份
- `.staging/<hash>/` 有半成品新页面（可能不完整）
- 索引状态 = `new`
- `.locks/<hash>.json`：`steps_completed: ["delete-pages"]`

**恢复选项**（由 lint 提示或用户手动选择）：

```bash
# 选项 A：放弃 staging，从 archive 恢复旧页面
# 注意：若 .retention 文件存在，说明 archive 被保留用于 undo，
# --restore-archive 应拒绝删除并警告用户
python ingest_helper.py --restore-archive doc.txt <kb>

# 选项 B：清理 staging，让 Agent 重新写
rm -rf knowledge_space/.staging/<hash>/
# Agent 重新执行 write 步骤

# 选项 C：继续完成（如果 staging 内容已完整）
python ingest_helper.py --complete doc.txt --pages '[...]' <kb>
```

### 场景 2：`--complete` 执行到一半崩溃

**状态**：
- 部分 staging 文件已移动到根目录
- 部分仍在 staging
- 索引可能已更新为 `current`，也可能没有
- `.locks/<hash>.json`：`steps_completed` 可能未更新

**恢复**：`--complete` 是幂等的，重试即可：

```bash
python ingest_helper.py --complete doc.txt --pages '[...]' <kb>
```

`mark_complete` 会：
1. 检查根目录已有文件 → 对比 hash → 跳过或覆盖
2. 移动剩余 staging 文件
3. 更新索引

**边界情况**：如果重试时 `.staging/<hash>/` 已被删除：
- 若根目录中已有文件与预期 pages 匹配 → 视为已完成，直接成功
- 若根目录中文件不匹配或缺失 → 报错："Staging missing and root files do not match expected pages. Cannot complete."

### 场景 3：用户发现 re-ingest 结果差，想回退

```bash
python ingest_helper.py --undo doc.txt <kb>
```

## 5. CLI 接口变更

### 5.1 新增命令

| 命令 | 说明 |
|------|------|
| `--undo <rel-path> [kb]` | 回退最近一次 re-ingest，恢复旧页面 |
| `--list-staging [kb]` | 列出所有未完成的 staging 目录（中断的操作） |
| `--clear-staging <rel-path> [kb]` | 强制清理 staging 目录（用户确认 staging 已废弃） |
| `--clear-lock <rel-path> [kb]` | 强制移除已完成的 reingest lock 记录（放弃 undo 窗口） |

### 5.2 现有命令变更

| 命令 | 变更 |
|------|------|
| `--complete` | 1. 检测 staging 是否存在 → 决定 staging 模式或首次 ingest fallback  2. staging 模式：验证 staging 文件存在并移动到根目录  3. 延迟清理 archive  4. 不释放 lock（供 --undo 读取） |
| `--delete-pages` | 扩展 lock 文件：记录 `steps_completed: ["delete-pages"]`、`staging_dir`、`previous_ingested_hash`；不释放 lock |
| `--restore-archive` | 若 `.retention` 文件存在，拒绝删除 archive 并警告用户 |
| `--lint` | 新增检查项：`INCOMPLETE_STAGING`（staging 存在但索引不是 current）、`STALE_ARCHIVE`（.retention 过期） |

### 5.3 模块 docstring 更新

在 `ingest_helper.py` 的 docstring 中新增：

```
    # Undo a recent re-ingest (within 7-day window)
    python ingest_helper.py --undo <relative-path> [knowledge_space]

    # List incomplete staging directories
    python ingest_helper.py --list-staging [knowledge_space]

    # Force-clear a staging directory
    python ingest_helper.py --clear-staging <relative-path> [knowledge_space]

    # Force-clear a completed reingest lock (forfeits undo window)
    python ingest_helper.py --clear-lock <relative-path> [knowledge_space]
```

## 6. 实现边界

### 6.1 `utils.py` 新增 API

```python
def get_staging_dir(kb_path: Path, rel_path: str) -> Path:
    """返回 staging 目录路径。"""
    return kb_path / '.staging' / hashlib.sha256(rel_path.encode()).hexdigest()[:16]


def move_staging_to_kb(kb_path: Path, rel_path: str, pages: list) -> tuple[int, list[str]]:
    """将 staging 文件移动到 knowledge_space 根目录。
    返回 (成功移动数, 跳过的文件列表)。
    幂等：已存在且 hash 相同的文件会被跳过。
    """
    ...


def archive_page(kb_path: Path, rel_path: str, page_path: Path) -> Path:
    """将旧页面移入 .archive/<hash>/<timestamp>/。
    返回归档后的路径。
    """
    ...


def get_latest_archive_subdir(archive_dir: Path) -> Path | None:
    """返回 .archive/<hash>/ 下最新的 <timestamp>/ 子目录，若无则返回 None。"""
    ...


def write_retention_ttl(archive_dir: Path, days: int = 7) -> None:
    """写入 archive 子目录的保留截止时间。"""
    ...


def is_retention_expired(archive_dir: Path) -> bool:
    """检查 archive 子目录保留是否已过期。"""
    ...


def cleanup_archive(kb_path: Path, rel_path: str, target: str = "latest") -> None:
    """清理 archive。
    target='latest'：只清理最新子目录；target='expired'：清理所有过期子目录。
    """
    ...


def gc_expired_archives(kb_path: Path) -> int:
    """清理所有过期的 archive 子目录。返回清理数量。"""
    ...


def restore_archive(kb_path: Path, rel_path: str) -> None:
    """从 .archive/<hash>/<latest-timestamp>/ 恢复旧页面到根目录。
    若 .retention 文件存在则拒绝删除并警告。
    """
    ...
```

### 6.2 `ingest_helper.py` 变更

1. **`delete_pages`**：
   - 调用 `acquire_op_lock()` 获取 lock。**若已存在旧 completed/undone 状态的 lock，允许覆盖；若存在 in-progress lock，则报错。**
   - 清理旧页面后，调用 `archive_page()` 将页面移入 `.archive/<hash>/<timestamp>/`
   - 创建/更新 `.locks/<hash>.json`，记录 `op: "reingest"`、`steps_completed: ["delete-pages"]`、`previous_ingested_hash`
   - **不释放 lock**

2. **`mark_complete`**：
   - 检测 `.staging/<hash>/` 是否存在且非空：
     - **存在且非空** → staging 模式：验证所有 `pages` 声明的文件存在
     - **不存在或为空** → fallback 到首次 ingest 验证：检查根目录已有文件是否符合预期
   - 调用 `move_staging_to_kb()` 移动文件（staging 模式）或验证根目录文件（fallback 模式）
   - 写入 `.retention` 延迟清理 archive
   - 更新 lock 文件 `steps_completed` 追加 `"complete"`
   - **不释放 lock**

3. **新增 `undo_reingest(rel_path, knowledge_space)`**
4. **新增 `list_staging(knowledge_space)`**
5. **新增 `clear_staging(rel_path, knowledge_space)`**
6. **新增 `clear_lock(rel_path, knowledge_space)`**
7. **`lint_knowledge_space`**：新增 `INCOMPLETE_STAGING` 和 `STALE_ARCHIVE` 检查
8. **`main()`**：新增 `elif` 分支处理 `--undo` / `--list-staging` / `--clear-staging` / `--clear-lock`

### 6.3 Agent 工作流变更（SKILL.md）

Agent 在 re-ingest 时，新页面**不再直接写入 knowledge_space 根目录**，而是先写入 staging 目录。为此，`--suggest-name` 命令扩展为支持 `--to-staging`：

```bash
# 旧用法（仍兼容，用于首次 ingest）
python ingest_helper.py --suggest-name --heading "<heading>" [--source <path>] [--knowledge-space <path>]

# 新用法（用于 re-ingest，返回 staging 内路径）
python ingest_helper.py --suggest-name --heading "<heading>" --to-staging <rel-path> [--source <path>] [--knowledge-space <path>]
# 返回：.staging/<hash>/a3f2d1-overview.md
```

**Agent 的沉淀步骤（SKILL.md）更新**：
- 对于 `stale` 文件的 re-ingest，第 6 步改为：
  - 使用 `--suggest-name --to-staging <rel-path>` 获取 staging 内路径
  - **写入 `.staging/<hash>/`**（而非 knowledge_space 根目录）
  - 其余 frontmatter/标题规则不变
- 对于 `new` 文件的首次 ingest，保持不变（直接写入根目录）

**碰撞检查**：`--suggest-name --to-staging` 时，文件名碰撞检查需同时覆盖 **staging 目录**和**根目录**，避免与 staging 内或根目录内已有文件重名。

### 6.4 `scan.py` 变更

在扫描流程末尾及 `--build-index` 流程末尾调用 `gc_expired_archives(kb_path)`，自动清理过期的 archive。

## 7. 测试策略

### 7.1 单元测试（`test_utils.py`）

- `test_archive_page_timestamped`：验证 archive 按 `<timestamp>` 嵌套
- `test_move_staging_to_kb`：正常移动、幂等跳过、覆盖不同内容
- `test_write_retention_ttl` / `test_is_retention_expired`
- `test_gc_expired_archives`：只清理过期，保留未过期
- `test_get_latest_archive_subdir`：返回最新时间戳子目录

### 7.2 集成测试（`test_scripts_integration.py`）

- `test_reingest_with_staging`：完整流程 staging → complete → 文件在根目录
- `test_complete_idempotent`：重试 complete，已存在的文件被跳过
- `test_complete_first_time_ingest_no_staging`：首次 ingest 无 staging 时 fallback 验证通过
- `test_undo_restores_old_pages`：complete → undo → 旧页面恢复，ingested_hash 正确恢复
- `test_undo_expired_fails`：archive TTL 过期后 undo 报错
- `test_lint_detects_incomplete_staging`：staging 存在但索引不是 current
- `test_gc_cleans_expired_archive`：lint/scan/build-index 自动清理过期 archive
- `test_restore_archive_respects_retention`：.retention 存在时拒绝删除 archive

## 8. 与现有系统的兼容性

| 方面 | 兼容性说明 |
|------|-----------|
| `work-index.json` schema | **不变**。`pending_op` 等不写入索引，仅通过 `.locks/` 和文件系统状态推断 |
| 现有 CLI | **不变**。`--complete` 内部逻辑改变，但 CLI 签名和输出格式不变 |
| `.archive/` | **增强**。保留时间从"立即清理"变为"延迟 7 天"，archive 目录结构改为 `<hash>/<timestamp>/` 并新增 `.retention` 文件 |
| `.locks/` | **增强**。`reingest` 操作的 lock 文件增加 `steps_completed`、`staging_dir`、`previous_ingested_hash` 字段；lock 生命周期延长到 --complete 后 |
| 已有测试 | **大部分不受影响**。`test_complete_cleans_archive` 需要更新，因为 archive 清理改为延迟策略；其余现有测试继续通过 |

## 9. 限制与后续迭代

| 限制 | 说明 | 后续迭代 |
|------|------|---------|
| Undo 窗口 7 天 | 超过 7 天后 archive 被 GC，无法 undo | 可配置 TTL 或永久保留 |
| 无长期版本历史 | 只能 undo 最近一次 re-ingest | 增加 `.archive/<hash>/<timestamp>/` 的多版本管理 |
| 不支持跨文件批量 undo | `--undo` 只支持单文件 | 增加 `--undo-batch` 或事务边界 |
