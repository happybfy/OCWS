# skills

OCWS 角色技能：把各角色的日常动作固化为可复用的 Agent Skill（`SKILL.md`），与 `roles/` 的职责定义、`rules/` 的规则配套使用。

| 技能 | 角色 | 用途 |
|------|------|------|
| [ocws-planner-breakdown](ocws-planner-breakdown/SKILL.md) | Planner 计划者 | 需求拆卡、定优先级、写验收标准、签发 NOTICE |
| [ocws-executor-delivery](ocws-executor-delivery/SKILL.md) | Executor 执行者 | 领取通知、执行留证、回写 task.md、发完成事件 |
| [ocws-gatekeeper-verify](ocws-gatekeeper-verify/SKILL.md) | Gatekeeper 门禁者 | 过程巡检、独立复跑证据、出 verified/returned 结论 |
| [ocws-aux-executor-support](ocws-aux-executor-support/SKILL.md) | Assistant Executor 辅助执行者 | 分担任务与并行子任务、合规故障接管 |
| [ocws-captain-governance](ocws-captain-governance/SKILL.md) | Captain 队长 | 本队统筹、下 REQ-TEAM、审批 MR、升级裁定 |
| [ocws-supervisor-steward](ocws-supervisor-steward/SKILL.md) | Supervisor 主管 | 收件分诊、决策登记、L0–L3 授权、巡检与摘要 |
| [ocws-handoff-protocol](ocws-handoff-protocol/SKILL.md) | 所有角色 | 通用交接规范：命名、状态、通知指针与回执 |

## 使用

- **单角色（按角色分发）**：把对应角色技能目录 + `ocws-handoff-protocol` 复制到该机器人的 `~/.openclaw/workspace/skills/` 下。
  - 例：一队计划者小摩羯（`.151`）→ `ocws-planner-breakdown/` + `ocws-handoff-protocol/`
- **主管**：`ocws-supervisor-steward/` 只装在本机（主管）。
- 进程不需要重启；OpenClaw skills watcher 在下一轮会加载。

## 约定

- 每个技能目录只包含一个 `SKILL.md`（AgentSkills 格式：`name` + `description` + 步骤）。
- 技能中的规则依据：`rules/task-lifecycle.md`、`rules/naming.md`、`rules/notice-schema.md`、`rules/verification-rules.md`、`rules/authorization-boundary.md`。
- 技能是程序性说明，不改写规则；如有冲突以 `rules/` 为准（技能里也保留此声明）。
