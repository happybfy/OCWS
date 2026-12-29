---
name: ocws-executor-delivery
description: 执行者领取任务并交付：按卡执行、留证、回写 task.md 并发出完成回执。
---

# OCWS 执行者：交付与回执

领取 NOTICE，按 `task.md` 完成产物，留好证据，规范回执。适用于执行者（Executor / Executor-Aux）。

## 步骤

### 1. 领取

只领取自己 `inbox/` 中 `assignee_robot` 指向自己的 NOTICE；核对 `task_id`、`attempt_id`、优先级、时间窗。把 NOTICE 从 `inbox/` 原子移到 `working/`；更新 `task.md` 为 `working`，填开始时间、当前执行者。

完成标准：NOTICE 在 `working/`；`task.md` 显示 `working(aN)`。

### 2. 开工准备

读目标、输入、输出要求、执行约束、验收标准。确认基线（如 `git fetch` 后记 `git rev-parse HEAD`），记入 `logs/att-aN/`。在 `output/att-aN/`、`logs/att-aN/` 建本次批次目录；不动上一批次。

完成标准：基线 sha 已记录，输出目录就绪。

### 3. 执行与留证

只改授权范围内的文件；在约定分支上工作（如 `feat/task-xxx-aN`）。把关键命令的输入/输出写入 `logs/att-aN/`。需要评审时开 MR，不合并；记下 MR iid、head sha、pipeline 状态。每完成一个验收项，本地按验收标准自检一次。

完成标准：产物与日志齐全，能逐条对应验收标准。

### 4. 交付与回写

写 `output/att-aN/report.md`：完成摘要、输出清单（路径+说明）、与目标偏差、风险与遗留、验收关注点。回写 `task.md`：状态 `done`、完成时间、输出位置、完成摘要。

完成标准：`task.md` 与 report 提到的路径都真实存在。

### 5. 挪通知与回报

把 NOTICE 从 `working/` 移到 `done/`。向门禁者 `inbox/` 投 `EVENT-task.completed-<PRJ>-<TASK>-aN-<时间>.md`，抄送计划者；在项目 `outbox/` 写 REPORT。

完成标准：完成事件已到门禁者与计划者，无需等待回复。

### 6. 阻塞

发现阻塞立即写 `EVENT-task.blocked-...`（原因、已尝试、所需支持）并在 `task.md` 登记；按项目口径处理通知（挂起或移 `failed/`）。等计划者补输入或改派，不自行扩大范围，不伪造完成。

完成标准：阻塞有文件、有请求、有下一步。

## 红线

- 未经 `task.md` 明确授权，不合并 MR、不打 tag、不部署、不写盘。
- 不覆盖旧批次证据；不改 `input/`；不把临时脚本当交付。
- 不代替门禁做验收结论。

参考：`00-system/rules/task-lifecycle.md`、`naming.md`、`notice-schema.md`；模板在 `00-system/templates/`。
