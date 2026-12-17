# RCA-2026-10-14：PM→subagent→review→状态回写流程缺口

> 本记录只登记本轮 G0 DOC 整改过程中观察到的治理与编排缺口，不改变任何 D 包、Gate、WBS、`dev_eligible` 或运行时验证状态。

```yaml
reviewId: RCA-2026-10-14-PM-001
eventType: wbs-review
sourceId: G0-DOC-REVIEW-2026-10-14
projectRef: admin-workbench
wbsId: WBS-0.4
gate: G0
requirementRefs: []
baselineVersion: D0-REVIEW-2026-10-14 / ARCH-REVIEW-2026-10-14
owner: 主 Agent
reviewer: 待指定独立复核人
outcome: blocked
status: open
rcaLevel: L2
processDefect: confirmed
improvementRef: ACT-CAND-004
followUpStatus: open
recurrenceRisk: high
```

## 1. 预期与实际

### expected

PM 对每次 subagent 派发、执行尝试、文档修改、独立 review、DOC 回归和状态回写保留可追溯链；subagent 只能修改明确授权的源文档，PM 是唯一的计划/Gate/准入状态写入主体；并行任务之间有文件互斥或租约；reviewer 与执行者独立；任何状态变更都有 revision、幂等和审计记录。

### actual

本轮并行整改中观察到：

- 部分 subagent 首次只返回计划，PM 需要再次明确“直接执行”，说明派发信封没有强制区分 `plan`、`execute`、`review` 和 `writeback` 阶段；
- 多个 subagent 触及同一活动文件的不同章节，出现磁盘版本已变化和潜在覆盖风险；现有规则虽写明“同一文件不得同时写入”，但没有锁、租约、冲突图或机器可验证的 `allowedPaths`/`denyPaths`；
- 出现 Edit 字符串不匹配、参数误用和权限拒绝等执行失败，但没有统一的 `dispatchId`、`attemptId`、失败分类、重试边界和证据登记；
- subagent 的结果缺少强制绑定字段，无法稳定关联具体规则版本、目标文件章节、base hash、变更 hash、reviewId、回归 run 和受影响 Gate；
- reviewer 独立性、只读范围、review 开始/结束时间、结论和签署关系未被结构化强制；
- Gate、证据、回归和状态回写没有唯一 Registry，缺少 `gateId`、`evidenceId`、证据 hash、生产者、时间、证据层级以及 `reviewId ↔ dispatchId ↔ attemptId ↔ status event` 的关联；
- 执行事实、WBS 任务状态、Gate 状态、证据状态和 RCA 状态虽在文字上区分，但没有统一状态机阻止错误转移或重复回写；
- 状态回写缺少明确的授权主体、before/after、revision、幂等键、冲突响应、失败补偿和不可变审计事件字段；
- 回归缺少结构化的 `regressionRunId`、基线/当前 hash、受影响用例和 Gate、结果以及回滚触发条件；
- 变更审批、变更集、diff hash、supersedes、rollback target 和执行人没有进入本轮派发/审查协议。

以上均为文档治理和执行过程观察，未执行真实服务、数据库、外部 API、Agent Session、Worktree 或部署验证。

## 2. 症状与影响

- 并行修改可能覆盖其他 subagent 已写入的内容，或导致源文档局部语义回退；
- PM 难以证明某一修改来自哪个执行尝试、基于哪个版本、经过哪位独立 reviewer 审查；
- 失败重试可能重复修改、重复回写或丢失首次失败事实；
- Gate/状态/证据之间可能出现漂移，若直接关闭任务会形成不可审计的“完成”判断；
- reviewer、执行者和签署者未强制分离时，存在自审和越权推进风险。

## 3. 根因与分类

- **直接原因**：当前协作规则主要依赖自然语言约束和 PM 记忆，缺少机器可校验的派发、锁、审查和回写协议。
- **促成条件**：文档工作采用并行 subagent；多个任务共享活动文档；工具失败类型不统一；Gate/证据尚未建立唯一注册表。
- **流程根因**：PM→subagent→review→状态回写没有被建模为带权限、版本、证据和允许转移的正式状态机。
- **causeCategory**：`orchestration`、`permission`、`tool`、`contract`。

## 4. 遏制、纠正与预防

### containment

- 继续由 PM 保留所有 D/WBS/Gate/`dev_eligible`/Sign-off 状态写入权；
- 在流程协议补齐前，不允许 subagent 修改项目状态、G0 输入包、评审结论、冻结追踪、参数台账或签署字段；
- 并行修改共享文件前先做文件范围分区；无法分区时改为串行；
- 所有失败、重试、权限拒绝和潜在覆盖保留为 open RCA/审查事实，不以最终成功覆盖首次失败。

### correctiveAction

已批准的纠正方向是**简化主流程、按需启用复杂控制**，不把高级编排字段作为日常 DOC 路径的前置负担：

- 采用四个清晰角色：User 负责目标、事实和关键取舍；PM 负责最小任务卡、前置条件、派发、范围和状态汇总；Worker 只执行卡内一个原子动作并提交可复核产物；Reviewer 独立只读复核范围、产物、证据等级和失败事实。正式 Gate authority 不由上述角色替代。
- 日常使用最小任务卡，至少包含 `Task ID`、目标、模式、范围、输入与约束、原子动作、交付物、验证、证据等级和任务状态；不要求日常卡承载完整高级调度字段。
- 固定 Worker 七条红线：未到 G5 不做实施动作；只做卡内范围；不私造事实和契约；不冒充正式 Gate；不混淆证据等级；不越权改控制面事实且不静默覆盖版本冲突；失败必须可追溯、不得删除首次失败事实或绕过 Reviewer。
- DOC / 设计文档模式采用低并发；同一文件默认串行，无法安全分区时必须串行，不以并行覆盖换取速度。G5+ IMPLEMENTATION 模式才允许在范围冻结、理由明确且按批准范围约束下使用 Worktree、测试和高级并发/锁租约等控制。
- 复杂控制仅在实际需要时启用：只有共享文件冲突、跨任务并发、版本竞争、实施动作或审计/回归要求确实出现时，才补充锁/租约、`dispatchId`/`attemptId`、证据 registry、revision/幂等、回滚和结构化回归字段；不能因为流程可能需要而把其全部前置到每个 DOC 任务。

落地载体为 `04-交付计划与WBS/02-实施方案与Agent工作流.md` 及相关 WBS/DOC 检查项。原先观察到的正式派发信封、共享文件锁/租约、独立 reviewer、Gate/证据 registry、回归和版本化回写缺口仍保留为历史事实；后续实施应按上述分层原则补齐，不改变任何项目、Gate、`dev_eligible`、sign-off 或 freeze 状态。

### preventiveAction

- 当前 DOC/设计模式采用低并发和同一文件默认串行；只有文件已安全分区且 PM 明确记录理由时才并行。
- 将四角色职责、最小任务卡、Worker 七条红线和阻塞上报规则纳入 Agent 工作流与 DOC 结构检查。
- 将 `dispatchId`、`attemptId`、锁/租约、证据 registry、revision/幂等、回滚和结构化回归字段保留为 G5+ 实施模式或实际出现并发、审计、版本竞争时的按需控制，不作为每个 DOC 任务的默认前置条件。
- Reviewer 保持独立只读；PM 保持项目/Gate/准入状态唯一回写权。使用脱敏回归样例验证执行者不能写状态、未 review 不能回写、版本冲突不能静默覆盖、失败重试保留原事件。

## 5. 验证与关闭条件

```yaml
verification:
  method: DOC：检查派发/锁/review/回写协议、WBS 0.4/0.5字段、RCA与Act关联及一组脱敏回归样例
  evidenceRefs:
    - ../04-交付计划与WBS/02-实施方案与Agent工作流.md
    - ../04-交付计划与WBS/04-WBS基线与动态核对机制.md
    - ./01-RCA与自我改进行动索引.md
    - ./04-Act%20Backlog.md
  reviewer: 待指定独立复核人
  status: pending
```

本 RCA 保持 `open`。只有完成规则/契约/检查项回写、独立 DOC 复核、回归观察窗口和回滚判定后，才可进入 `closed`；不得用本记录替代 G0 Sign-off 或改变 `dev_eligible=false`。
