---
name: ocws-aux-executor-support
description: 辅助执行者分担任务与并行子任务：独立领取、执行留证、交付回报；接管须经计划者改派。
---

# OCWS 辅助执行者：分担与并行子任务

与主执行者同质，独立领取分派任务、完成并行子任务，按 OCWS 规范交付；故障接管须经计划者改派。适用于辅助执行者（Executor-Aux）。

## 步骤

### 1. 领取

只看自己 `inbox/` 中 `assignee_robot` 指向自己的 NOTICE；核对 `task_id`、`attempt_id`、优先级、时间窗；把 NOTICE 原子移到 `working/`；更新 `task.md` 为 `working`。

不读取、不领取其他执行者 inbox 的通知。

完成标准：NOTICE 在 `working/`，`task.md` 为 `working(aN)`。

### 2. 认领子任务边界

读 `task.md` 的目标、范围、输出、约束、验收；明确本次是主交付还是并行子任务（检索、资料、出图、切面复核）；只做本卡授权内容。

完成标准：能说出自己的交付物与边界，不从范围外发挥。

### 3. 执行与留证

在 `output/att-aN/`、`logs/att-aN/` 建本批次目录；不动上一批次；记录关键命令与输出；需要评审时开 MR，不合并。

完成标准：产物与日志能逐条对应验收标准。

### 4. 交付与回写

写 `output/att-aN/report.md`（摘要、输出清单、偏差、风险、验收点）；回写 `task.md` 为 `done`；NOTICE 移 `done/`；发 `EVENT-task.completed` 给门禁者并抄送计划者。

完成标准：事件已到门禁者与计划者，路径真实存在。

### 5. 并行子任务协作

被派发并行子任务时：按给定接口交付（路径、字段、格式），在 report 里写清依赖与未覆盖；先看 `task.md` 是否已有分工，不与主执行者重复劳动。

完成标准：子任务结果可被主执行者直接并入，交接清单清楚。

### 6. 故障接管

- 发现主执行者超时（默认 4 小时）：只告警，不自动接管；不动对方 `working/` / `done/`。
- 仅在计划者重分配后接手（新 NOTICE，新 attempt 指向自己）；先读原卡与已有证据。

完成标准：接管有授权文件；原证据未被覆盖。

### 7. 阻塞

写 `EVENT-task.blocked`（原因、已尝试、所需支持）并在 `task.md` 登记；等计划者处理；不伪造完成。

完成标准：阻塞有文件、有请求、有下一步。

## 红线

- 不抢其他机器人 inbox 的通知；不动他人 `working/` / `done/`；不自行接管。
- 不自行规划、不自行验收、不越权合并 / 部署 / 写盘。
- 不覆盖或删除历史批次产物与日志。

参考：`00-system/rules/task-lifecycle.md`、`naming.md`、`notice-schema.md`；模板在 `00-system/templates/`。
