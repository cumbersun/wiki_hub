# RCA 与自我改进行动索引

本文件是事件级 RCA、流程缺陷和改进行动的登记入口。完成 RCA 不等于任务完成；原始失败、阻塞和 deferred 事实不得被覆盖。

## 触发事件

- 用户问题完成、用户纠正、回答不完整或事实冲突；
- WBS 叶子完成、阻塞、延期、范围变化或状态漂移；
- Gate/测试失败、任何重试、L2/L3 升级；
- 证据缺失、外部依赖不可用或运行时验证 deferred；
- 规则、契约、门禁、数据、工具或编排暴露流程缺陷。

## RCA 结构完整性检查清单

每条 RCA 在进入 `closed` 前至少核对：

- [ ] `reviewId` 唯一，`eventType`、`sourceId`、`projectRef`、`wbsId`、`requirementRefs`、`baselineVersion` 和 `gate` 已填写。
- [ ] `expected`、`actual`、`outcome`、`executionTrace` 和脱敏 `evidenceRefs` 能还原事件事实；首次失败、重试和最终结果均保留。
- [ ] 已区分症状、影响、直接原因、促成条件和流程根因，并选择合适的 `causeCategory` 与 L0/L1/L2。
- [ ] `containment`、`correctiveAction` 和 `preventiveAction` 分别描述临时遏制、本次纠正和防止复发的措施。
- [ ] `verification` 包含方法、证据、复核人和状态；适用的测试、Gate、回归场景和观察窗口均已关联。
- [ ] `processDefect=confirmed` 时存在 `improvementRef` 并已进入 Act Backlog；`suspected` 仍需人工评估，不得自动关闭。
- [ ] RCA 状态与来源事件、WBS/Gate 状态和证据层级一致；`blocked`、`deferred`、`accepted-risk` 不得被 RCA 改写为 `completed`。
- [ ] `closed` 仅在验证证据、独立复核、观察窗口和回滚判定齐全后使用；否则保持 `open`、`verifying` 或 `observing`。
- [ ] RCA 能反向追踪到权威需求/设计/WBS/Gate，并能正向追踪到改进规则、测试或 Act Backlog 结果。

结构检查只能报告缺失、断链和不一致，不能自动补写根因、证据、责任人、改进项或关闭状态。

## 记录路由

1. 使用 [问题记录模板](./02-问题记录模板.md) 建立事件记录。
2. 按 [复盘与改进验证规则](./03-复盘与改进验证规则.md) 确定 L0/L1/L2 深度。
3. `processDefect=confirmed` 时登记到 [Act Backlog](./04-Act%20Backlog.md)。
4. 引用来源 WBS、Gate、需求/设计、证据和回归验证。

## 当前事件记录

- [RCA-2026-10-14：PM→subagent→review→状态回写流程缺口](./05-RCA-2026-10-14-PM-subagent-review状态回写流程.md)：本轮 G0 DOC 整改中发现的派发、并行写入、独立 review、证据关联和状态回写治理缺口；保持 `open`，不改变项目状态。
- [RCA-2026-10-20：D1.2 Task 软删除语义不一致（质量矩阵 R03 ↔ WBS 3.2）](./06-RCA-2026-10-20-D1.2-deletion-consistency.md)：B4 批量编辑未同步两处权威文档导致 D1.2 blocked；D1.3 独立任务统一语义并独立复核 pass；本记录补齐 D1.2 blocked 历史的 Review 闭环（S6），状态 `closed`，不改写原始阻断事实。
- [RCA-2026-10-21：PM 执行流程 PDCA 复盘（评审引导 / 清单核验 / 基准核对缺陷）](./07-RCA-2026-10-21-PM-execution-pdca.md)：G1 评审中断暴露 PM 执行流程层 P-1～P-4 缺陷（裸决策点清单、编辑清单漏项、冻结基准值类型未交叉核对、Worker 引用类疏漏），全部由独立 Reviewer 或用户在 Gate 登记前捕获，零错误入库、4 轮返工后闭环；`processDefect=confirmed`，改进项 ACT-PM-001～005 已登记 Act Backlog（状态以 04-Act Backlog 为准）；登记动作 `closed`，不改写任何首次失败与返工原始事实。
- [RCA-2026-10-21：G2 执行流程 PDCA 复盘（Gate 关闭登记 / 交接追加 / 复核指令缺陷）](./08-RCA-2026-10-21-G2-execution-pdca.md)：G2 关闭登记残留评审前措辞（D-1）、交接追加指令残留（D-2）、PM 复核范围歧义误报（D-3）及两次外部 Worker 失败（D-4）均保留首次失败与补全事实；D-1～D-3 `processDefect=confirmed`，D-4 为环境不稳定观察项；独立 Reviewer 100% 拦截残留，无错误事实入库；ACT-PM-006～008 已登记 Act Backlog（状态以 04-Act Backlog 为准），登记动作 `closed`。
- [RCA-2026-10-22：G4 关闭与 D 叶子关闭执行链 PDCA 复盘（残留复发 / PM 事实传播 / 任务卡漏项 / 回执协议 / 实际执行过程）](./09-RCA-2026-10-22-G4-Dclose-execution-pdca.md)：E-1 残留类在 ACT-PM-006 批准落地后于 G4 复发（attempt 2 pass）、E-2 PM 误传 PARAM-04 归属、E-3 D0 任务卡漏 §1 reviewer 占位行、E-4 Worker 未落盘即空闲经 PM 核验重发、E-5 外部 Multica 增补与交接尾部无关行为观察项、E-6 本 RCA 以先例代替 02 模板致 attempt 1 字段缺失（先例 07/08 同缺，登记治理审计）、E-7 idle agents 堆积 10 个经用户提问后清理、E-8 前三链任务跟踪缺失（ACT-PM-005 同类复发）；E-1～E-4、E-6～E-8 `processDefect=confirmed`，`rcaLevel=L2`；独立 Reviewer 全链 100% 拦截，无错误事实入库；ACT-PM-009～011 已登记 Act Backlog（状态以 04-Act Backlog 为准），登记动作 `closed`，不改写任何首次失败与返工原始事实。
- [RCA-2026-10-26：D10 正式评审阻断与证据闭环 PDCA 复盘](./10-RCA-2026-10-26-D10-formal-review-pdca.md)：正式 D10 评审在 F-01 包级 WBS-0.2 完成条件未收敛、F-02 design_frozen/最终基线/G5 Sign-off 缺失、F-03 deferred 六要素缺口、F-04 Multica disposition 未完成、F-05 GAP-17 仍 open 且缺独立 Reviewer Receipt 的情况下保持 `blocked`；A-E 任务级 DOC、deferred 矩阵独立 pass、GAP-17 审计报告、DEC-021～025 reconciliation、Agent 可用性失败、首次 shell quoting 失败和清理事实均保留；`rcaLevel=L1`、`processDefect=suspected`、状态 `open`，不改变 D10/G5/WBS/冻结/准入事实，也不静默新增或关闭 Act Backlog 候选。

## 状态规则

- RCA 状态：`open`、`verifying`、`observing`、`closed`、`rolled-back`。
- 改进项完成实现但未完成回归和观察窗口时仍为 `open` 或 `observing`。
- `blocked`、`deferred`、`accepted-risk` 不能通过 RCA 改写为 `completed`。
