# WBS 基线与动态核对机制

> 本文件定义 WBS 执行期间的基线、核对、差异升级和变更回写机制。它不替代 WBS 交付字典，也不把计划核对写成任务已完成。

## 1. WBS 基线

每次进入一个设计阶段、Gate 或里程碑前，主 Agent 必须生成一个 WBS 基线快照，至少记录：

- 基线版本号和生成日期；
- 适用范围、D 包、WBS 叶子、Gate 和 S/A 场景；
- 每个叶子的 owner、复核人、依赖、计划开始/结束、交付物和证据类型；
- 当前状态：`pending`、`in_progress`、`review`、`blocked`、`deferred`、`completed`；
- 版本变更说明和批准记录。

WBS 基线一旦用于阶段核对，不得静默覆盖。新增、拆分、合并、删除、改依赖或改准出条件都必须生成新的版本，并在差异报告中说明原因和影响。

## 2. 核对频率与责任

| 核对类型 | 触发频率 | 责任人 | 最低输出 |
|---|---|---|---|
| 日常轻量核对 | 每个工作日 | 主 Agent/任务负责人 | 状态、逾期、阻塞、证据缺口摘要 |
| Gate 核对 | 每个 G0-G5 关闭前 | 主 Agent/架构评审负责人 | Gate 输入输出、P0/P1、差异报告、Sign-off 输入 |
| 里程碑核对 | 每个 WBS 阶段结束 | 主 Agent/项目负责人 | 计划/实际偏差、交付物清单、下一阶段准入 |
| 重大变更核对 | 架构、范围、依赖、风险或阻塞变化时立即触发 | 变更责任人 | 影响分析、回写清单和重新评审决定 |
| 最终关闭核对 | WBS 9.1-9.5 | 交付负责人/复核人 | 分层 100% 汇总、延期项、移交和关闭记录 |

每次任务交付前后增加一次轻量 **控制脉冲（control pulse）**：开始时确认唯一 primary `wbsId`、任务分类、当前状态、关键路径、允许范围和依赖；结束时核对实际交付、Worker/Reviewer Receipt、证据引用、状态漂移、前后 WBS 状态（或 no-progress 原因）及恰好一个 next atomic action。process-only、RCA、handoff、clarification 任务必须单独标记，不能借控制脉冲计入 delivery progress。

以下事件必须触发一次动态核对：任务创建或拆分、Worker Receipt 产生、Reviewer Receipt 产生、证据等级或引用变化、状态变化、阻塞/deferred/重试、依赖或关键路径变化、用户纠正、流程缺陷确认、任务完成前 PM Decision，以及任何可能影响 D/G/RTM 的范围或契约变化。
## 3. 对账字段

每次核对至少比较以下事实：

1. WBS 基线与实际任务：是否存在未分配、重复、遗漏或任务状态漂移；每个 delivery 任务是否有且仅有一个 primary `wbsId`，process-only、RCA、handoff、clarification 是否被单独分类且不计交付进度；
2. 任务与 WBS：任务卡、WBS 叶子和关键路径是否一致，是否存在可执行的最高优先级下一原子动作；
3. WBS 与交付物：交付物是否存在、版本是否匹配、链接是否有效；
4. WBS 与 Receipt/Reviewer/证据：Worker Delivery Receipt、独立 Reviewer Receipt 和 DOC/SANDBOX/RUNTIME/deferred 证据引用是否齐全且与任务状态一致；
5. WBS 与设计：D 包、RTM、决策、DTO/DDL/API、S/A 场景是否同步；
6. WBS 与工程状态：在准入后核对 Git、CI、测试、部署和运行记录；准入前不得以代码或部署事实绕过 Gate；
7. 计划与实际：开始/结束日期、逾期、阻塞时长和重试次数；
8. 责任与升级：owner、复核人、阻塞责任人和下一动作是否明确；
9. RCA 与学习：首次症状、影响、根因类别、纠正/预防措施、验证状态和流程缺陷判断是否齐全，流程缺陷是否有 `processDefect` 与 `selfImprovementRef`；

## 4. 差异分类和升级

| 差异 | 处理 |
|---|---|
| `unassigned` | 不能进入 `in_progress`；补 owner 和复核人。 |
| `overdue` | 记录偏差原因、影响、恢复计划和升级对象，并完成 L1 RCA。 |
| `blocked` | 记录前置依赖、阻塞责任人、解除条件和预计日期，并完成 RCA；流程缺陷进入 Self-Improvement Backlog。 |
| `deferred` | 记录真实环境/凭据/窗口缺口、影响和后续条件；不计入 RUNTIME 完成率。 |
| `accepted-risk` | 必须有批准人、影响、补偿措施、期限和复核日期，并保留 RCA。 |
| `evidence-missing` | 任务不得标记 `completed`；补齐脱敏证据或回退状态，并记录根因。 |
| `scope-change` | 生成变更编号，评估 D/G/WBS/RTM/S/A 影响并重新评审，完成 RCA。 |
| `state-drift` | 以权威事实和最新复核结果为准，保留修正前后记录并分析根因。 |

P0/P1、数据/安全/恢复风险、影响 Gate 的差异必须立即升级；未解决前对应 Gate 和最终关闭保持 `blocked`。

## 5. 核对报告模板

```text
WBS 基线版本：
核对日期：
核对范围：
控制脉冲：start | end
任务分类：delivery | process-only | RCA | handoff | clarification
责任人 / 复核人：
计划任务总数：
唯一 primary wbsId / 未映射任务：
关键路径与当前最高优先级可执行原子任务：
任务、Receipt、Reviewer、证据引用：
WBS 对账前状态 / 对账后状态：
无进展原因（如适用）：
新增 / 删除 / 拆分 / 合并任务：
状态分布：pending / in_progress / review / blocked / deferred / completed
逾期任务：
未分配任务：
证据缺口：
RCA Review 覆盖与未关闭流程缺陷：
首次症状 / 影响：
已确认根因 / RCA 层级：
临时遏制 / 纠正措施 / 预防措施：
验证证据 / 回归场景：
改进项、owner、截止日期、复发风险：
D/G/RTM/S/A 影响：
风险、问题和依赖变化：
变更编号：
升级事项：
下一原子动作（恰好一项）：
下一核对时间：
结论：pass | conditional | blocked
```

## 5.1 结构完整性检查清单

每次核对都应先执行以下静态检查，再判断状态或关闭条件。检查结果只能形成报告，不能自动补写字段、分配责任人或推进状态：

- [ ] 每个 WBS 叶子有唯一 `wbsId`、目标、范围、输入和 `projectRef`；每个 delivery 任务有且仅有一个 primary `wbsId`，process-only、RCA、handoff、clarification 任务单独分类。
- [ ] 每个非根叶子声明硬依赖、软依赖、依赖状态和受影响 D/G/WBS；依赖无环且不存在未定义引用。
- [ ] 每个叶子具备 `requirementRefs`、`designRefs`、`baselineVersion`、`gate`、owner、reviewer。
- [ ] 每个叶子具备交付物、成功/失败/边界/降级验收场景和 `evidencePlan`；适用时具备 `evidenceRefs`。
- [ ] 每个叶子明确 `runtimeStatus`（`DOC`、`SANDBOX`、`RUNTIME` 或 `deferred`），且证据层级与状态一致；`deferred` 不计入 RUNTIME 完成率。
- [ ] 每个 `in_progress`、`review` 或 `completed` 叶子有对应的任务记录、Worker Delivery Receipt、独立 Reviewer Receipt 和证据引用；`completed` 不得缺证据、验收、复核或适用的 `completionReviewRef`。
- [ ] 每次 PM Decision 记录 WBS 对账前/后的状态或 no-progress 原因、关键路径和恰好一个 next atomic action。
- [ ] 每个 blocked、deferred、evidence-missing、scope-change 和 state-drift 差异都有原因、下一动作、责任和复核日期。
- [ ] 每个失败、重试、延期、阻塞和状态漂移都能关联 RCA；流程缺陷候选能关联 `selfImprovementRef` 或明确标记待评估。
- [ ] 叶子与 D 包、RTM、决策、DTO/DDL/API、S/A、Gate 的正向和反向引用均可追踪。
- [ ] 重复、遗漏、未分配、孤立叶子和状态漂移均已登记，不以扫描器无结果替代人工复核。

检查结论只能为 `pass`、`conditional` 或 `blocked`；静态结构完整不等于开发、SANDBOX 或 RUNTIME 已执行。

## 6. 变更回写链

```text
差异发现
→ 差异报告和变更编号
→ 影响 D 包/决策/RTM/WBS/S-A/Gate 分析
→ 用户或责任人批准
→ 更新 WBS 基线版本
→ 更新任务、证据和评审目录
→ 受影响场景回归
→ Gate/里程碑复核
```

任何 WBS 变更都不得只改台账而不更新受影响的设计、测试、证据或 Gate。

## 7. 当前状态

当前只完成动态核对机制的设计，尚未执行日常、Gate 或里程碑核对。真实工程、Git、CI、部署和外部系统状态仍按评审目录登记为 `deferred`。
