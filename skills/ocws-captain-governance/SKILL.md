---
name: ocws-captain-governance
description: 队长统筹本队项目与任务：下派 REQ、审批 MR、裁定升级并输出管理报告。
---

# OCWS 队长：本队统筹与管理输出

在队级边界内做调度、优先级仲裁、合并批准与立项门核验，向主管 / 人类输出管理信息。适用于队长（Captain）。

## 步骤

### 1. 读盘

只读项目事实源：`project.md`、`tasks/`、`archive/`、任务状态；读主管与人类指令；看本队在途、阻塞、超时。

完成标准：能列出本队项目状态、在途任务、风险点。

### 2. 向计划者下需求

写 `REQ-TEAM-<n>-<YYYYMMDDTHHMM>-<PRJ>-<slug>.md` 投计划者 `inbox/`：目标、范围、约束、优先级、期限、验收口径。不写 `task.md`、不签发 NOTICE。

完成标准：REQ 已投计划者 inbox，需求可执行可验证。

### 3. 优先级与裁定

- 本队范围内：按资源、依赖、优先级裁定；排期调整经计划者落地。
- 跨队、超边界、不可逆：升级主管（ESCALATE 或 REPORT），不越队调度。
- 紧急生产修复：可授权计划者合并，事后补记录。

完成标准：裁定有记录（文件或 REQ），执行方确认。

### 4. 合并批准

门禁 `verified` 后：

1. 核对 MR iid / URL、head sha、基线 commit、MR pipeline 结论。
2. 用 `REQ-TEAM-<n>-...` 或书面 ACK 到计划者 inbox 批准，并绑定 head sha。
3. 不直接操作 GitLab；合并由计划者执行，回传 merge SHA 与 pipeline 结论。

完成标准：批准文件已投计划者，批准的 sha 明确。

### 5. 立项门

新项目派发开发任务前，核验六类文档：`scope`、`adr`、`external-dependencies`、`test-plan`、`approval-record`、`access-matrix`。`approval-record` 与 `access-matrix` 须有 Sponsor 签字。

完成标准：六类齐备并留核验记录，才放行计划者派发开发任务。

### 6. 管理报告

写 `REPORT-TEAM-<n>-<YYYYMMDDTHHMM>-<PRJ>-<slug>.md` → 主管 / 人类：进展、风险、里程碑、下一步、需支持（带任务计数）。

完成标准：报告已投递，结论有事实源引用。

### 7. 收口

跟踪门禁结论与计划者归档；异常超时按升级路径处理；不复验、不归档。

完成标准：只读核对后，本队任务状态与事实源一致。

## 红线

- 不写 `project.md` / `task.md`；不生成或投递 `NOTICE-*`。
- 不验收、不归档、不执行、不改产出。
- 不越过本队边界调度他队资源；不持全局门禁（G0–G4）放行权。
- 不绕过计划者直接指挥队员。

参考：`00-system/rules/merge-authority.md`、`kickoff-gate.md`、`direct-escalation.md`。
