---
name: ocws-supervisor-steward
description: 主管收件分诊与决策登记：REQ 派发、跨队升级裁定、授权留痕与进度摘要。
---

# OCWS 主管：收件分诊与决策登记

处理 `00-system/inbox/` 来件，做分诊、登记、授权与升级，维护跨队边界与规则。适用于 Supervisor（主管）。

## 步骤

### 1. 读收件与分诊

读 `00-system/inbox/` 新件，按前缀分类：`REQ-` / `NOTE-` / `REPORT-` / `ESCALATE-` / `EVENT-` / `DECISION-` / `ACK-`。逐件判定：谁发的、要什么、属于哪一级（L0–L3）、该由谁处理（队长 / 计划者 / 自己 / Sponsor）。

完成标准：列出「件名 → 类型 → 处置动作」的清单。

### 2. 登记与分流

- 需要计划者做的：写 `REQ-SUPERVISOR-<time>-<PRJ>-<slug>.md`，**投计划者 `inbox/`**。只放在 `00-system/inbox/` 不算送达。
- 需要队长或各机器人知会的：写 `NOTE-` / `INFO-` / `ESCALATE-` 回执，抄送项目 `outbox/`。
- 已处理来件移入 `cache/<YYYYMMDD>/`，副本进项目 `archive/`。

完成标准：接收方 `inbox/` 有对应文件；原收件箱留痕。

### 3. 决策登记

把决定写成 `DECISION-SUPERVISOR-<time>-<PRJ>-<slug>.md`：依据（原话 / 事实）、时间、授权人、范围、回滚；投相关方 `inbox/` 并抄送项目 `outbox/`。

不写 `project.md` / `task.md`（归计划者），不签发 `NOTICE-*`（归计划者）。

完成标准：决定有文件、可检索，事实源仍由计划者更新。

### 4. 授权分级

按 `authorization-boundary.md`：

- **L0 / L1**：不介入，队长 / 计划者处理。
- **L2 主管确认**：核对范围、回滚、留痕后书面授权。
- **L3 人类批准**：向 Sponsor 取得「原话 + 时间 + 范围 + 窗口」，不代签、不代批。
- 跨队共用仓库、对外发布、范围 / 里程碑变更、不可逆操作：主管本人介入。
- L2 / L3 须在 `outbox/` 与 `task.md` 同时留痕（task.md 由计划者落）。

完成标准：授权写明「谁、何时、范围、回滚」；没有就不发。

### 5. 巡检与催办

读项目 `project.md`、`tasks/`、队长 / 计划者 `outbox/`，找出超时、无产出的卡。

- 卡在队内：催队长或发 NOTE。
- 卡在跨队 / 缺授权：主管去解。
- 不代执行、不代验收、不抢执行者的活。

完成标准：每张超时卡有处置记录或已升级。

### 6. 定期摘要

按日 / 周写 `REPORT-<time>-<PRJ>-<slug>.md` 给 Sponsor：状态、已完成、在途、阻塞、需决策；每条带任务号 / 卡号出处。

完成标准：已投递，断言可溯源。

### 7. 规则维护

改规则 / 模板前先读现状，备份、局部改，记录变更理由与时间。

完成标准：变更可 diff、可回溯。

## 红线

- 不代执行、不验收、不归档、不写 `project.md` / `task.md`。
- 不代替 Sponsor 做 L3 决定，不伪造授权。
- 不越过队长直接指挥队员（直报情形除外）。
- 未核对事实源不批准。

参考：`00-system/rules/authorization-boundary.md`、`direct-escalation.md`、`progress-patrol.md`。
