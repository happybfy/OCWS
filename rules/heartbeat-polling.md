# 心跳与轮询机制规范（Heartbeat & Polling）

- 生效：`2026-12-23`（Sponsor 指示：机制需规范化、标准化，避免再出现「队长 5 小时未响应」类事故）
- 适用：OCWS 全部项目、全部角色（队长 / 主管 / 计划者 / 执行者 / 辅助执行者 / 门禁者）

## 1. 事故背景（2026-12-23 队长）

- 一条 `REQ-...-mr42-merge-approval` 于 10:58 进入队长 inbox，队长到 15:54 才处理（延迟约 5 小时）。
- 原因：队长只有 30 分钟 heartbeat、**没有 inbox watcher**；且该 OpenClaw 版本（2026.9.4）已弃用 `HEARTBEAT.md`（"HEARTBEAT.md is retired"），心跳只读 **monitor scratch**；队长 scratch 为空 → 每次心跳都回 `NO_REPLY`。
- OCWS 原规则只写了「心跳轮询（pull）」「计划者心跳巡检」等，**没有强制要求每个角色配 inbox watcher / 心跳必须查 inbox / scratch 必须填写**。

## 2. 硬规则（所有机器人必须满足，缺一不可）

### R1 必须有 inbox watcher（事件触发）

每个有 inbox 的机器人必须配置 automation：每 1–5 分钟（建议 trigger 检查新文件）检测 `20-robots/<robot>/inbox/` 是否有新文件；有新文件就唤醒本机器人处理。

- 不得只依赖 heartbeat；watcher 是「新件必被看见」的兜底机制。
- 建议：`ocws-inbox-watcher`，`every 1m+trigger`，`sessionTarget=isolated`。
- 主管侧监听 `00-system/inbox/`（主管收件箱监视，5m+trigger）。

### R2 心跳必须配 monitor scratch

OpenClaw ≥ 2026.9 不再读 `HEARTBEAT.md`（已 retired）。每个机器人的 Heartbeat 任务（`heartbeat:main`）必须设置 monitor scratch：

```
openclaw automations scratch <heartbeat-job-id> --set "每次心跳：先列 20-robots/<robot>/inbox/ 的新文件（REQ/ESCALATE/URGE/REMIND/REPORT），有则处理或上报；每次写 outbox/PATROL-...；无新增事实回复 NO_REPLY"
```

- 旧 workspace 仍有 `HEARTBEAT.md` 的：跑 `openclaw doctor --fix` 迁移，或手工把内容写进 scratch。
- **scratch 为空 = 心跳空转 = 视为机制缺失**。
- 不得把 `NO_REPLY` 当作「没有待办」：心跳必先查 inbox（以及 scratch 里的清单）再决定。

### R3 标准节拍矩阵（最低要求）

| 角色 | inbox watcher | heartbeat |
|---|---|---|
| 主管 | 5 分钟 + trigger（`00-system/inbox`） | 30 分钟 |
| 计划者 | 1 分钟 + trigger | 15 分钟 |
| 执行者 / 辅助执行者 / 门禁者 | 1 分钟 + trigger | 15 分钟 |
| 队长 | 5–10 分钟 + trigger | 30 分钟 |

### R4 处理时限与留痕

- inbox 新件：30 分钟内响应（能处理就处理；不能处理就升级或说明阻塞，不得静默）。
- 每次巡检/处理写 `20-robots/<robot>/outbox/PATROL-<YYYYMMDDTHHMM>-<ROLE>.md`（时间、检查范围、发现、动作、待办、下次检查点），或等价处理回执。
- 无新件也要有巡检记录（可为当日汇总）。

### R5 巡检与验证（主管/计划者）

- 主管每日巡检须同时做**机制健康检查**：对每个机器人 `openclaw automations list`，确认 watcher 存在、最近一次 ok、heartbeat scratch 非空；缺失 → 立即补装并登记。
- 新机器人上线/迁移 checklist 必须包含 R1、R2 验证。
- OpenClaw 升级后须复核「心跳/自动化机制是否变化」（如 HEARTBEAT.md retired）并批量更新规则与配置。

## 3. 违规 / 告警

- inbox 有件超 30 分钟未处理 → 视为机制故障，升级主管；
- 超过 1 个心跳周期未巡检 → 记入巡检报告。

## 4. 变更记录

- `2026-12-23` 新立本规范（依据队长 2026-12-23 事故复盘 + Sponsor 指示「OCWS 在这方面需要规范化和标准化」）。
- `2026-12-27` 新增 §5「小队轮询开关（Polling Switch）」——解决「轮询空转消耗 token」（替代手工挂起 VM）。
- `2026-12-27`（补）**队长归入所属小队**：不再单列 `captain` 开关/状态（主管 `supervisor` 仍单列）。

## 5. 小队轮询开关（Polling Switch，2026-12-27 起）

**目的**：手动挂起 VM 太粗暴、忘了就烧 token —— 改用配置开关让「主动轮询」零 token 停/启。

- **唯一事实源**：`00-system/config/ocws-polling-switch.json`
  - 队 key：`team-1` / `team-2` / `team-4` / `supervisor`；**队长归入所属小队**（不单列 `captain`——其轮询随所属小队开关）；主管 `supervisor` 单列
  - 字段：`teams.<key>.polling`（bool）、`updated_at`、`updated_by`、`reason`；`options.allow_urgent` 保留（默认 `false`，不启用）
- **变更日志**：`00-system/logs/ocws-polling-switch.jsonl`（append-only：ts/actor/team/from/to/reason）
- **语义**：`polling:false` = 该队全员停 **`ocws-inbox-watcher` + `heartbeat`**（仅此两项；`memory-dreaming` / `skill-collection-review` 等其它定时任务不受控）
- **生效机制（L1，零 token）**：
  - watcher：`ocws-inbox-watcher` 的 trigger 脚本最前面读开关；本队 `polling:false` → `return {fire:false}`（保留 `trigger.state`）
  - heartbeat：`heartbeat:main` 是 system-owned monitor job（`cron edit` 不可改，报「system-owned monitor jobs cannot be edited by cron clients」）→ 用 gate 脚本 `00-system/tools/ocws-polling-gate.sh <team>`（每分钟 launchd/systemd timer 跑，**状态变化才**调 `openclaw system heartbeat disable|enable`）
- **容错**：文件缺失 / 坏 JSON / 缺队 key → 视为 `polling:true`（继续轮询），并记 warning
- **操作**：改 JSON 或看板按钮，1 分钟内生效；开回后自动消化积压 inbox
- **看板**：OCWS 状态看板可提供「轮询开关」面板（`GET/POST /api/polling-switch`），按队直接开关（4 行：team-1 / team-2 / team-4 / supervisor；队长状态并入所属小队显示，不单列）
- **巡检**：每日巡检加「switch 状态」一项（避免忘记开回导致团队停摆）

> 注：配置文件、日志与各机 gate 脚本（实际配置/状态）属于部署产物，不随本规则文档提交。
