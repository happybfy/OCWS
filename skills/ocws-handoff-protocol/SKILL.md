---
name: ocws-handoff-protocol
description: OCWS 跨角色交接规范：文件命名、状态流转、通知指针与回执格式。
---

# OCWS 通用交接规范

所有角色在发件、收件、领件、回写时按本规范执行，保证「单一事实源 + 文件指针」。

## 1. 目录与事实源

- 项目：`10-projects/PRJ-xxx-name/`；任务：`tasks/TASK-xxx-name/`
- 事实源优先级：`task.md` > 机器人通知文件（通知只是指针）
- 机器人：`20-robots/robot-xxx/`，下设 `inbox/`、`working/`、`done/`、`failed/`、`cache/`
- 系统：`00-system/inbox/`（主管收件箱）、`00-system/config|logs|rules|templates`

## 2. 命名

- 任务目录：`TASK-<三位数字>-<短名>`
- 通知：`NOTICE-<project>-<task>-<attempt>.md`（attempt 为 `a1`、`a2`…）
- 事件：`EVENT-task.completed-<project>-<task>-<attempt>-<time>.md`；同上 `.verified` / `.returned` / `.blocked`
- 请求：`REQ-SUPERVISOR-<time>-<PRJ>-<slug>.md`、`REQ-TEAM-<n>-<time>-<PRJ>-<slug>.md`
- 报告：`REPORT-<time>-<PRJ>-<slug>.md`；决定：`DECISION-SUPERVISOR-<time>-<PRJ>-<slug>.md`
- 时间格式 `YYYYMMDDTHHMM`；标识符只用 ASCII

## 3. 状态流转

```text
new → assigned → working → done → archived
                     └→ failed → assigned
```

- 只有计划者改状态、建卡、派工；只有门禁者出 `verified` / `returned`；只有计划者归档。
- 目录动作与状态一致：`assigned` → 目标 `inbox/`；`working` → `working/`；`done` → `done/`；`failed` → `failed/`。
- 重派、退回重交、接管必须递增 `attempt_id`。
- 非法流转（`new→done`、`assigned→working` 等）不得执行，除非人工确认并在 `task.md` 留痕。

## 4. 通知文件

通知是**指针**，不复述全文；字段必须含 `notice_id`、`task_id`、`project_id`、`assignee_robot`、`priority`、路径、`created_at`、`assigned_at`、`summary`、`next_action`。

只投目标机器人 `inbox/`，不广播、不共享任务池；同一任务同一时刻只留一份有效通知。

## 5. 领取与回执

- 领取：只取自己 `inbox/` 中 `assignee_robot` 为自己的通知，原子 `mv` 到 `working/`。
- 回执：`EVENT-task.completed`（→门禁者，cc 计划者）、`EVENT-task.verified/returned`（门禁者→计划者/队长）、`EVENT-task.blocked`（执行者→计划者）。
- 回执必含：`task_id`、`attempt_id`、结果摘要、路径、下一步。
- 回执接收方回 ACK 到发件方 `inbox/`；未收到就重发（幂等处理）。

## 6. 文件与证据

- 每次批次用 `output/att-aN/`、`logs/att-aN/`；旧批次不动、不覆盖。
- 证据可复核：命令 + 输出 + 路径 / sha。
- 来件处理后归入 `cache/<YYYYMMDD>/` 或项目 `archive/`，不删除历史。

## 7. 安全与边界

- 凭据不进通知、日志、聊天。
- 不越权取件、拆件或移动别人目录里的通知。
- 需要授权的事项：L2 找主管，L3 找 Sponsor（见 `authorization-boundary.md`）。

参考：`00-system/rules/task-lifecycle.md`、`naming.md`、`notice-schema.md`、`templates/`。
