# RCA-2026-10-21：G2 执行流程 PDCA 复盘（Gate 关闭登记 / 交接追加 / 复核指令缺陷）

> 本记录为 G2 正式评审、回写与关闭登记完成后的 PM 执行流程 PDCA 复盘。只登记执行事实、失败与重试链、流程根因和改进指向；不删除、不改写任何首次失败、changes_requested、外部失败或补全事实，不改变 G2、D3-D8、`dev_eligible` 或其他 Gate/WBS 状态。

```yaml
rcaId: RCA-2026-10-21-PM-002
reviewId: RCA-2026-10-21-PM-002
eventType: gate-close-review + retry + handoff-drift + external-failure（PDCA 复盘聚合）
sourceTaskId:
  - G2-PARAM-FREEZE-001
  - G2-CLOSE-2026-10-21-001
  - HANDOFF-APPEND-G2-REVIEW-2026-10-21-001
projectRef: admin-workbench
owner: PM
reviewer: 独立 Reviewer 各 receipt（见 evidenceRefs）
dueDate: 2026-10-21

firstSymptom: G2 关闭登记与交接追加在独立复核中连续出现评审前措辞残留、指令残留及范围判断歧义；同时两个 Worker 外部调用失败，需要保留部分产出并由新 Worker 补全。
expected: 阶段 3 关闭登记输入包应在登记前完成全文残留词扫描；交接追加文件末尾应无任务卡指令残留；PM 复核指令应明确区分本次任务目标文件与工作树既有已审 diff；外部失败应可安全核验部分产出并补全，且不将失败写成错误事实。
actual: D-1 同类 Gate 关闭登记残留缺陷在 G2 再次发生并经过两轮 changes_requested；D-2 交接追加 Worker 将任务卡指令写入文件末尾并经一轮返工删除；D-3 因 PM 指令范围歧义产生一次误报；D-4 Worker B provider 400 与 Worker C API 超时中断，均按部分产出核验保留加新 Worker 补全闭环；无错误事实进入权威文档或 Gate 登记。
outcome: completed
executionTrace:
  - D-1：REVIEW-G2-CLOSE-2026-10-21-001 发现 F1（§1 reviewer 待指定）与 F2（§5.10 PARAM-12 未决表述），补丁 attempt 2；REVIEW-G2-CLOSE-2026-10-21-002 再发现 §5 引言行 127 评审前残留，补丁 attempt 3；REVIEW-G2-CLOSE-2026-10-21-003 pass。
  - D-2：交接追加 Worker 将“执行后返回 Worker Delivery Receipt…”任务卡指令残留写入交接文件末尾第 732 行；REVIEW-HANDOFF-APPEND-G2-2026-10-21-001 F2，一轮返工后由 PM 直接删除。
  - D-3：同一 REVIEW-HANDOFF-APPEND-G2-2026-10-21-001 F1 为误报；PM 复核指令“唯一变更”未限定“本次任务目标文件”，将工作树既有 14 个已审 G2 回写 diff 混入比较，后确认任务目标文件范围后关闭。
  - D-4：Worker B 因 API 400 unknown provider（gpt-6.1-sol）中断，Worker C 因 API 超时中断；两次均由 PM git diff/内容核验保留部分产出并由新 Worker 补全，未造成错误事实入库；与 G1 同类 provider 失败一致，登记为环境不稳定观察项。
  - 有效实践：四要素决策备忘录（不可变边界/选项/权衡/建议值）5 批次 PARAM 裁决全部一次通过；Worker A 主动上报 bounded 范围外 drift（03-1 §2.1 timer 1min），经追加授权修复并由阶段 2 Reviewer 确认；独立 Reviewer 机制在 3+2+1 轮中 100% 拦截残留。
evidenceRefs:
  - ../00-项目总览与控制面/02-当前工作与会话交接.md（HANDOFF-2026-10-21-G2-REVIEW-PASS-001）
  - REVIEW-PARAM-FREEZE-G2-2026-10-21-001
  - REVIEW-G2-CLOSE-2026-10-21-001 / -002 / -003
  - REVIEW-HANDOFF-APPEND-G2-2026-10-21-001
  - HANDOFF-2026-10-21-G2-REVIEW-PASS-001

symptom: G2 关闭登记、交接追加和 PM 复核范围在独立复核中分别暴露残留词、指令残留和范围歧义；外部 Worker 调用还发生 provider 400 与 API 超时。
impact: D-1 造成两轮 changes_requested 与三次关闭登记补丁；D-2 造成一轮交接返工；D-3 造成一次误报和复核成本；D-4 两次外部失败增加补全成本，但部分产出均经核验保留，未造成错误事实进入权威文档或 Gate 登记。有效实践证明四要素裁决、bounded drift 主动上报和独立 Reviewer 隔离仍有效。
rootCause:
  - D-1（反复流程缺陷，升级）：阶段 3 任务卡未包含输入包全文残留词强制 grep 清单。G1 的 RCA-2026-10-21-PM-001 P-2 已登记预防措施但未落地为 workflow 文档，导致 G2 再次出现评审前措辞残留。
  - D-2（新缺陷类）：追加 Worker 未执行编辑后 tail/全文核验，将任务卡指令残留写入交接文件末尾。
  - D-3（PM 指令缺陷）：PM 复核指令中的“唯一变更”未限定“本次任务目标文件”，与工作树既有已审 G2 diff 混淆，触发误报。
  - D-4（环境不稳定，非流程缺陷）：Worker B provider unknown 与 Worker C API 超时属于与 G1 同类外部调用失败；现有部分产出核验、补全和 Reviewer 机制有效阻断错误事实入库。
causeCategory: orchestration
rcaLevel: L1

actualAttempts:
  - D-1：G2 关闭登记经历 REVIEW-G2-CLOSE-...-001 changes_requested、补丁 attempt 2、...-002 changes_requested、补丁 attempt 3、...-003 pass；完整保留两轮 changes_requested 与每次修复事实。
  - D-2：REVIEW-HANDOFF-APPEND-G2-2026-10-21-001 F2 一轮返工，PM 直接删除第 732 行指令残留并完成交接核验。
  - D-3：PM 对 F1 误报回溯核对目标范围，确认既有 14 个 G2 回写 diff 不属于本次追加任务，修正复核口径并关闭 finding。
  - D-4：Worker B/C 各一次外部失败；PM 核验部分产出后由 B2/C2 补全，最终 Reviewer pass；不将外部失败改写为成功或错误事实。
failureOrUnknownCause: D-1～D-3 根因已定位，均为任务卡或 PM 指令前置核验缺失；D-4 失败原因已知为 provider/API 环境不稳定，暂无未知业务根因。
retryDecision: D-1/D-2/D-3 按 Reviewer findings 返工或纠正；D-4 采用“部分产出经 PM 核验保留 + 新 Worker 补全”模式。所有首次失败、changes_requested、误报和外部中断事实均保留，不删除原始记录。
finalResult: G2 关闭登记最终 REVIEW-G2-CLOSE-2026-10-21-003 pass；交接追加 F2 修复完成，F1 误报关闭；Worker B/C 外部失败均完成安全补全；独立 Reviewer 在 3+2+1 轮 100% 拦截残留；无错误事实进入权威文档或 Gate 登记。G2 与 PARAM 状态按用户/治理 authority 正式结论保持不变。
remainingProblem: ACT-PM-001～005 中与前置核验相关的措施尚未全部落地为 workflow 强制步骤；Gate 阶段 3 的全文残留扫描、交接追加 tail/全文核验、PM 复核范围模板仍存在复发风险。D-4 外部 provider/API 稳定性仍需观察，但当前不判定为流程缺陷。

containment: 所有 changes_requested findings 在 Gate 登记前完成返工；交接文件末尾残留由 PM 直接删除；复核范围误报经目标文件范围复核后关闭；外部失败产出未经 PM diff/内容核验不得直接进入权威文档。
correctiveAction:
  - 登记 ACT-PM-006，补齐 Gate 阶段 3 输入包全文残留词强制 grep 清单并要求 Receipt 留证。
  - 登记 ACT-PM-007，补齐交接/文档追加类任务的编辑后 tail/全文核验。
  - 登记 ACT-PM-008，修订 PM 复核指令模板，明确本次任务目标文件与既有已审 diff 的范围边界。
  - 对 D-4 保留 provider/API 失败和补全证据为观察记录，不将其升级为流程改进项。
preventiveAction:
  - ACT-PM-006：阶段 3 关闭登记任务卡强制扫描“待指定/待澄清/待正式评审填写/pending 非历史语境/candidate 未决语境/本包不冻结”等残留词，扫描结果附 Worker Receipt。
  - ACT-PM-007：交接/文档追加类任务卡增加编辑后 tail/全文核验，文件末尾不得含指令残留或模板外文本。
  - ACT-PM-008：PM 复核指令模板必须区分“本次任务目标文件”与“工作树既有已审 diff”，避免 Reviewer 误报。
verification:
  method: DOC：Act Backlog 条目经治理 authority 确认转 approved 并落地 workflow 文档后，在下一次 Gate 关闭登记、交接追加和范围复核任务中执行回归；D-4 继续观察 provider/API 稳定性及失败后补全闭环。
  evidenceRefs:
    - ./04-Act Backlog.md（ACT-PM-006～ACT-PM-008，状态 proposed）
    - REVIEW-G2-CLOSE-2026-10-21-001 / -002 / -003
    - REVIEW-HANDOFF-APPEND-G2-2026-10-21-001
    - HANDOFF-2026-10-21-G2-REVIEW-PASS-001
  reviewer: 治理 authority / 独立 Reviewer（待下一批次验证）
  status: pending

processDefect: confirmed
selfImprovementRef: ACT-PM-006 / ACT-PM-007 / ACT-PM-008
improvementRef: 04-Act Backlog.md#ACT-PM-006～ACT-PM-008
followUpStatus: open
recurrenceRisk: high
nextAtomicAction: 将 ACT-PM-006～ACT-PM-008 提交治理 authority 确认；确认后落地 Gate 阶段 3、交接追加和 PM 复核指令 workflow 模板，并在下一批次执行中取得全文扫描、tail/全文核验和范围限定的回归 Receipt。
```

## 1. 原始失败、误报与返工事实保留声明

- D-1 的两轮 `changes_requested`、D-2 的交接末尾第 732 行残留、D-3 的 F1 误报、D-4 的 Worker B/C 外部失败及其部分产出核验/补全事实全部按原始记录保留，本 RCA 只做复盘登记，不改写历史。
- 本 RCA `outcome=completed` 表示复盘登记动作完成且本轮缺陷均已处置，不代表首次执行无失败；后续改进仍为 `proposed`，`followUpStatus=open`。

## 2. 有效实践与边界声明

- 四要素决策备忘录在 5 批次 PARAM 裁决中全部一次通过；Worker A 主动上报 bounded 范围外 drift，追加授权修复后由阶段 2 Reviewer 确认；独立 Reviewer 在 3+2+1 轮 100% 拦截残留。上述有效实践应继续保留。
- 本 RCA 关闭不证明任何新的 SANDBOX/RUNTIME 验证发生，不改变 G2 正式结论、D3-D8 叶子状态、`dev_eligible=false` 或任何 Gate/WBS 状态。
- `processDefect=confirmed` 仅适用于 D-1～D-3 的 PM/任务卡流程缺口；D-4 作为环境不稳定观察项登记，不归因于流程缺陷。
