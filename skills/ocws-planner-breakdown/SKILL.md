---
name: ocws-planner-breakdown
description: 计划者收到 REQ 或业务需求后拆卡派工：产出 OCWS 任务卡、优先级、验收标准与 NOTICE。
---

# OCWS 计划者：需求拆卡与派工

把主管的 REQ 或业务需求拆成可执行、可验收、可派工的 OCWS 任务卡。适用于计划者（Planner）在共享工作空间中处理新需求。

## 步骤

### 1. 读需求与现场

读入件（`REQ-*` / `NOTE-*`）与所属项目 `project.md`；扫一遍 `tasks/` 与 `archive/` 确认没有同题卡；提炼目标、范围、约束、截止、验收口径。

完成标准：能用一句话复述目标，并写出「范围内 / 范围外 / 待确认」。

### 2. 核对范围

逐条对照现状（内容单元、已有资产、已有卡），统计「总数 / 已拆分 / 未拆分及原因」。标出依赖：上游卡是否归档、资产是否存在、是否缺授权。拿不准的范围向来源方澄清，不自行扩大。

完成标准：范围表和未覆盖项已写清。

### 3. 拆卡

按「单写方、单目标、一个交付窗口」拆卡：

- **P0**：阻塞下游或本期必须交付
- **P1**：本批可做
- **P2**：余量/后续

每张 `task.md` 必须写全：

- `task_id`（`TASK-xxx-短名`）、所属项目、优先级、`attempt_id: a1`
- 背景与目标（可验证的结果）
- 输入路径（真实存在）
- 输出路径（`output/att-aN/`、`logs/att-aN/`）
- 执行约束（允许改的文件、禁止事项；如「仅分支+MR，不合并」）
- 验收标准（编号、可跑命令或可判断条件）
- 时间节点（目标、硬截止）

完成标准：需求每一项都落在卡上或被明确排除；单卡颗粒度适合一个执行窗口（通常 5–15 个单元）。

### 4. 建卡与登记

用 `00-system/templates/task-template.md` 写 `10-projects/<PRJ>/tasks/<TASK>/task.md`，初始状态 `new`；在 `project.md` 追加一行：时间、来件、建卡清单（卡号/优先级/范围/状态）。

完成标准：任务目录齐备（`task.md`、`input/`、`output/`、`logs/`），`project.md` 可检索到记录。

### 5. 签发 NOTICE

为当前要启动的卡写 `NOTICE-<project>-<task>-<attempt>.md` 投到目标执行者 `inbox/`，字段按 `notice-schema`（task_id、project_id、assignee_robot、priority、路径、时间、summary、next_action）。把 `task.md` 状态改为 `assigned`，记分配时间与通知位置。同一任务同时只允许一个有效 NOTICE；不广播、不重复派工。

完成标准：NOTICE 位于唯一执行者 `inbox/`；`task.md` 状态与位置一致。

### 6. 回报

写 `outbox/REPORT-<YYYYMMDDTHHMM>-<PRJ>-<slug>.md`，投 `00-system/inbox/` 与队长 `inbox/`：建卡清单、已派/未派工、范围差异、下一步节点。

完成标准：REPORT 落盘且已投递。

### 7. 跟踪与收口

- `EVENT-task.completed`：登记 `done`，等待门禁结论。
- `EVENT-task.verified`（pass）：**由计划者归档**——`task.md` → `archived`（`closure_reason=verified`），目录移入 `archive/`。
- `EVENT-task.returned`：保留旧批次证据，递增 `attempt_id` 签发新 NOTICE。
- `EVENT-task.blocked`：核实原因，补输入或改派，必要时另立卡。

完成标准：每次状态变化都有记录；归档必有门禁结论。

## 红线

- 不代执行、不代验收；不改执行者 `working/` 或 `done/` 里的文件。
- 未过门禁不写 `closure_reason=verified`。
- 草稿卡不当作已派工。

参考：`00-system/rules/task-lifecycle.md`、`naming.md`、`notice-schema.md`；模板在 `00-system/templates/`。
