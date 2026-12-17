# RCA-2026-10-22：G4 关闭与 D 叶子关闭执行链 PDCA 复盘（残留复发 / PM 事实传播 / 任务卡漏项 / 回执协议）

> 本记录为 2026-10-22 执行链（G4 关闭登记 → G5 输入包 → D3-D9 叶子关闭 → D0/WBS 0.1 关闭）完成后的 PM 执行流程 PDCA 复盘。只登记执行事实、失败与重试链、流程根因和改进指向；不删除、不改写任何首次失败、changes_requested、外部增补或补全事实，不改变任何 Gate、D 包、WBS、`design_frozen` 或 `dev_eligible` 状态。

```yaml
rcaId: RCA-2026-10-22-PM-001
reviewId: RCA-2026-10-22-PM-001
eventType: gate-close-retry + pm-instruction-defect + taskcard-scope-gap + receipt-protocol + external-drift + precedent-over-standard + execution-hygiene（PDCA 复盘聚合，含实际执行过程回顾）
sourceId: G4-CLOSE-2026-10-22-001 / G5-INPUT-2026-10-22-001 / D-LEAF-CLOSE-2026-10-22-001 / D0-CLOSE-2026-10-22-001（聚合复盘，逐链任务 ID 见 sourceTaskId）
sourceTaskId:
  - G4-CLOSE-2026-10-22-001
  - G5-INPUT-2026-10-22-001
  - D-LEAF-CLOSE-2026-10-22-001
  - D0-CLOSE-2026-10-22-001
projectRef: admin-workbench
wbsId: WBS-0.4
gate: G4（主）；关联 G5 前置准备
requirementRefs: []
baselineVersion: D0-D9-INPUT-2026-10-22 / D10-INPUT-2026-10-22
owner: PM
reviewer: 独立 Reviewer 各 receipt（见 evidenceRefs）
dueDate: 2026-10-22

firstSymptom: G4 关闭登记独立复核 attempt 1 报出评审前措辞残留（同类缺陷在 G2 已登记 ACT-PM-006 并获批准落地后仍复发）；G4 修复轮 PM 任务卡将 PARAM-04 冻结归属误传；D0 关闭任务卡替换清单漏 G0 包 §1 同类占位行；补充替换首次派发后 Worker 未落盘即空闲；本 RCA 登记本身 attempt 1 因以先例为格式基准、未核对 02 模板/01 检查清单而缺 5 个必填字段被 Reviewer 拦截；实际执行过程中另有 agent 生命周期与任务跟踪卫生缺口（用户提问后才暴露）。
expected: ACT-PM-006 落地后 Gate 相关撰写/关闭任务不再出现评审前措辞残留；PM 任务卡中的事实引用（PARAM 归属、receipt ID）回源核验后写入；替换清单由全量占位词扫描驱动不漏项；Worker 完成判定以显式回执为准，空闲通知不视为交付；RCA 撰写以 02 模板/01 检查清单为唯一格式基准（先例仅供叙事参考）；PM 链收尾标准步骤含停止已完成 agents 并持续维护任务跟踪。
actual: E-1 残留类在 G4 关闭登记复发（attempt 1 changes_requested：2 blocking + 1 suggestion，attempt 2 pass）；E-2 PM 将 PARAM-04 冻结归属误写为 G2（实际为 2026-10-21 D1.10 补充评审），经补充回执纠正；E-3 D0 任务卡 15 处清单漏 G0 包 §1 reviewer 元数据占位行，PM 交付后核验发现并追加【16】；E-4 补充替换【16】首次派发后 Worker 未落盘即空闲，PM grep 核验发现并重发后完成；E-5 外部 Multica 增补 3 文件与一处交接尾部无关行登记为外部/来源待查观察项；E-6 本 RCA 以 08 先例为格式基准撰写，未先核对 02 模板/01 检查清单，attempt 1 缺 sourceId/wbsId/requirementRefs/baselineVersion/gate 五字段被 Reviewer 拦截（先例 07/08 同样缺该五字段）；E-7 各链完成后 agents 保持 idle 堆积，直到用户提问"为什么会有那么多agent没关闭"后才清理 10 个，且 TaskStop 一度使用错误名称按运行时列表纠正；E-8 前三个交付链（G4/G5 输入/D3-D9）未建 Task 跟踪，自 D0 链起才恢复；无错误事实进入权威文档或 Gate 登记。
outcome: completed
executionTrace:
  - E-1：REVIEW-G4-CLOSE-2026-10-22-001 attempt 1 changes_requested（blocking：G4 包 §7.2 标题残留评审前口径、冻结追踪 §3 引言行与已登记 pass 矛盾；suggestion：§3 末行口径），修复轮 3 处单行编辑后 attempt 2 pass。
  - E-2：G4 修复轮 Worker B 任务卡将 PARAM-04 冻结归属误写为 G2；Worker 执行未扩散错误，PM 以补充回执纠正并登记为 PM 指令缺陷，事实保留。
  - E-3：D0-CLOSE-2026-10-22-001 任务卡 15 处替换清单未含 G0 包 §1 `reviewer` 元数据行（与补齐后 §6.2 同文件矛盾）；Worker 自检发现但按授权范围未改，PM 复核后追加替换【16】。
  - E-4：替换【16】首次 SendMessage 后 Worker 进入空闲且未落盘（grep 核验 L33 仍为旧文本）；PM 重发并要求显式回执后完成，Worker 补发落盘核验回执。
  - E-5：G4 期间发现外部 Multica 增补 3 文件（06-1 §2.4/§2.5、03-1 §6.1、README §4.1），登记不回滚、留 D10/G5 裁决；D0 关闭后发现上一交接记录 HANDOFF-2026-10-22-D-LEAF-CLOSE-001 末尾存在与其内容无关的"复核人：g1-label-sync-reviewer"行，按只追加原则保留并登记来源待查。
  - E-6：本 RCA 撰写时直接沿用 08 先例的 yaml 字段集，未先打开 02-问题记录模板与 01 索引检查清单核对；REVIEW-RCA-2026-10-22-PM-001 attempt 1 changes_requested（1 blocking：缺 sourceId/wbsId/requirementRefs/baselineVersion/gate），PM 补齐后进入 attempt 2；先例 07/08 同样缺该五字段，登记为治理审计观察项，不回改历史。
  - E-7：G4、G5 输入、D3-D9 各链 Reviewer pass 后，相关 Worker/Reviewer agents 均保持 idle 未停止（累计 10 个），用户 2026-10-22 提问后才集中 TaskStop；过程中一次 TaskStop 使用记忆名称失败（实际名称以运行时列表为准纠正）；自 D0 链起执行"链闭合即停止"（d0-close-worker/d0-close-reviewer 在提交后立即停止）。
  - E-8：G4、G5 输入、D3-D9 三链执行期间未创建/维护 Task 跟踪（系统提醒后方在 D0 链创建任务 #6、PDCA 链创建任务 #1）；与 ACT-PM-005"任务跟踪丢失"同类复发。
  - 有效实践：G5 输入包与 D3-D9 叶子关闭均 attempt 1 一次通过（REVIEW-G5-INPUT-2026-10-22-001、REVIEW-D-LEAF-CLOSE-2026-10-22-001）；精确 old→new 替换清单（21 处 / 15+1 处）+ grep 自检 + git diff 边界核验模式有效；四要素决策备忘录继续有效（两次 AskUserQuestion 含推荐项均一次裁决）；独立 Reviewer 全链 100% 拦截残留；G4 Worker B 主动自报误删"## 2. 修复原则"标题并自恢复（Worker 红线自检生效）；外部增补由 Worker 主动上报而非静默处理；上下文压缩恢复后关键事实均重新 grep 回源核验再派发（符合交接重新核验要求）。
evidenceRefs:
  - ../00-项目总览与控制面/02-当前工作与会话交接.md（HANDOFF-2026-10-22-G4-CLOSE-001、HANDOFF-2026-10-22-G5-INPUT-001、HANDOFF-2026-10-22-D-LEAF-CLOSE-001、HANDOFF-2026-10-22-D0-CLOSE-001）
  - REVIEW-G4-CONTENT-2026-10-22-001（attempt 2，pass）
  - REVIEW-G4-CLOSE-2026-10-22-001（attempt 1 changes_requested → attempt 2 pass）
  - REVIEW-G5-INPUT-2026-10-22-001（pass）
  - REVIEW-D-LEAF-CLOSE-2026-10-22-001（pass）
  - REVIEW-D0-CLOSE-2026-10-22-001（pass）
  - KB 提交 34c9dc2（G4 关闭）、e44c768（G5 输入包）、dad16ca（D3-D9 关闭）、aaa37b6（D0/WBS 0.1 关闭）

symptom: 残留类缺陷在 ACT-PM-006 批准落地后仍于 G4 复发；PM 任务卡事实引用与替换清单各出现一次漏误；Worker 完成判定协议存在"空闲≠回执"空档；PM 自身 RCA 撰写以先例代替标准；agent 生命周期与任务跟踪卫生缺口在执行过程中存在但未被任何登记材料捕获（用户提问与系统提醒才暴露）；外部增补与来源不明追加行为需持续观察。
impact: E-1 造成 G4 关闭登记一轮 changes_requested 与修复轮；E-2 造成一次补充回执与事实纠正成本；E-3 造成一次任务卡外追加替换；E-4 造成一次重发与延迟；E-6 造成本 RCA 一轮 changes_requested；E-7 造成会话资源与认知负担（10 个 idle agents 堆积至用户提问）；E-8 造成前三链进度可见性依赖系统提醒；以上均未让错误事实进入权威文档、Gate 登记或 Sign-off。E-5 不造成事实错误，但增加 D10/G5 议程与治理审计负担。
rootCause:
  - E-1（重复发生，升级关注）：ACT-PM-006 落地载体为"Gate 阶段 3 关闭登记任务卡"，未覆盖评审输入包撰写与修复轮任务卡；批准落地与 G4 执行为同日，G4 任务卡未纳入全文残留词强制 grep 清单，残留由 Reviewer 兜底拦截。
  - E-2（PM 指令缺陷，与 P-3 同类）：PM 凭记忆构造 Worker 任务卡中的 PARAM 归属事实，未回源核验（与 RCA-2026-10-21-PM-001 P-3"基准值未交叉核对"同根，ACT-PM-003 仍 proposed 未落地）。
  - E-3（清单漏项残余形态，与 P-2 同类）：替换清单由占位词 grep 驱动，但扫描模式集不全（漏"待指定正式评审人/评审组"变体），ACT-PM-002 的模式清单未含该变体。
  - E-4（协议空档）：Worker 将邮箱补充消息处理完毕即空闲，未执行落盘亦未回执；协议未明确"空闲通知不等于交付回执"，靠 PM 落盘核验兜底。
  - E-5（外部因素，非流程缺陷）：外部工具/会话对 KB 的增补与来源不明追加不属本协议可控范围；现有"登记不回滚+留评审裁决"处置有效。
  - E-6（PM 标准偏离，与 E-2 同根的变体）：PM 撰写治理记录时以最近先例为格式基准，未回源核对 02 模板/01 检查清单；先例本身偏离标准（07/08 同缺五字段）使偏差被复制。
  - E-7（收尾步骤缺失）：PM 链收尾标准步骤（Reviewer pass → PM decision → handoff → commit）未含"停止已完成 agents"；agents 以名称寻址而 PM 凭记忆构造名称，未先查运行时列表。
  - E-8（执行纪律复发，ACT-PM-005 同类）：多链并行推进时 PM 未持续维护 Task 跟踪，依赖系统提醒恢复；与 ACT-PM-005 同根且该项仍 proposed 无落地载体。
causeCategory: orchestration
rcaLevel: L2

actualAttempts:
  - E-1：G4 关闭登记 attempt 1 changes_requested → 修复轮 3 处单行编辑 → attempt 2 pass；两轮结论与修复事实完整保留。
  - E-2：PM 签发补充回执纠正 PARAM-04 归属（2026-10-21 D1.10 补充评审冻结），Worker B 交付未被错误事实污染。
  - E-3：PM 交付后 grep 复核发现 §1 reviewer 行仍为占位，追加替换【16】并纳入同一授权范围。
  - E-4：首次派发未落盘 → PM grep 核验发现 → 重发并要求显式回执 → Worker 完成并补发含 grep 输出的回执；首次失败事实保留，不改写为一次成功。
  - E-5：Multica 增补登记于 G4 包 §7.2 与交接，留 D10/G5 裁决；交接尾部无关行登记观察项，保留原样。
  - E-6：PM 按 Reviewer finding 补齐五字段（sourceId/wbsId=WBS-0.4/gate=G4（主）/requirementRefs=[]/baselineVersion=D0-D9-INPUT-2026-10-22 / D10-INPUT-2026-10-22），进入 attempt 2；07/08 先例字段缺口登记治理审计观察项，不回改历史。
  - E-7：用户提问后 PM 集中停止 8 个 idle agents，D0 链闭合后再停 2 个；错误名称按运行时列表纠正后停止成功；未删除任何运行中 agent。
  - E-8：自 D0 链（任务 #6）与本 PDCA 链（任务 #1）起恢复 TaskCreate/TaskUpdate 跟踪。
failureOrUnknownCause: E-1～E-4、E-6～E-8 根因已定位，均为任务卡/PM 指令/协议/收尾步骤前置核验缺口；E-5 中交接尾部"复核人：g1-label-sync-reviewer"行来源未查明（疑似外部会话追加），登记为 unknown 观察项。
retryDecision: E-1 按 Reviewer findings 返工；E-2/E-3 由 PM 补充纠正；E-4 重发并强化回执要求；E-5 不回滚、留正式评审裁决；E-6 按 Reviewer finding 补齐字段；E-7/E-8 立即纠正并形成收尾纪律。所有首次失败、changes_requested、误传、未落盘与卫生缺口事实均保留。
finalResult: 四条交付链全部闭环（G4 关闭、G5 输入包、D3-D9 关闭、D0/WBS 0.1 关闭），独立 Reviewer 全链 pass（G4 经 attempt 2）；D0-D9 全部 COMPLETED，G5 硬前置"D0-D10 均 completed"仅剩 D10；无错误事实进入权威文档或 Gate 登记；`design_frozen` 未形成、`dev_eligible=false` 不变；idle agents 已清理，任务跟踪已恢复。
remainingProblem: ACT-PM-006 载体未覆盖输入包撰写/修复轮场景，残留类仍有复发空间；ACT-PM-001/003/004/005/008 仍 proposed，E-2/E-3/E-8 对应的 P-3/P-2/任务跟踪同类根因尚无落地载体；Worker"空闲≠回执"协议空档与"链闭合即停止 agents"收尾步骤未写入 workflow；先例 07/08 模板字段缺口待治理审计决定是否回改或豁免；E-5 交接尾部行来源待治理审计查明。

containment: 全部 changes_requested findings 在 Gate 登记前完成返工；误传事实在 Worker 交付扩散前以补充回执纠正；漏项替换由 PM 复核拦截后追加；未落盘事件在 Reviewer 分派前由 PM grep 核验拦截；RCA 字段缺失在登记闭环前补齐；idle agents 在用户提问当日集中清理；外部增补与无关行仅登记不扩散。
correctiveAction:
  - G4 修复轮完成 3 处残留消除并经 attempt 2 pass（本次纠正）。
  - PARAM-04 归属以补充回执纠正并写入交接（本次纠正）。
  - D0 任务卡漏项以追加替换【16】补齐（本次纠正）。
  - 本 RCA 按 attempt 1 finding 补齐 sourceId/wbsId/requirementRefs/baselineVersion/gate 五字段（本次纠正）。
  - 集中停止 10 个已完成链 idle agents；自 D0 链起执行"链闭合即停止"（本次纠正）。
  - 自 D0 链与本 PDCA 链起恢复 TaskCreate/TaskUpdate 跟踪（本次纠正）。
  - 登记 ACT-PM-009（PM 任务卡事实引用回源核验）、ACT-PM-010（Worker 显式回执协议与 PM 落盘核验）与 ACT-PM-011（PM 链收尾卫生：停止 agents、维护任务跟踪、标准优先于先例）。
  - 对 E-5 保留外部增补与无关行为观察记录，不升级为流程改进项。
preventiveAction:
  - ACT-PM-009：PM 构造 Worker 任务卡时，所有事实引用（Gate 归属、PARAM 状态、receipt ID、日期）必须回源 grep/Read 核验后写入；禁止凭记忆传播（与 ACT-PM-003 互补：003 管裁决备忘录基准值，009 管任务卡事实引用）。E-6 同根：撰写治理记录时格式基准必须回源 02 模板/01 检查清单，先例仅供叙事参考；该适用范围注记随 009 一并登记。
  - ACT-PM-010：Worker 任务卡必须要求"完成后显式回执（逐条结果+自检原始输出），空闲通知不等于回执"；PM 在收到 idle 通知后、分派 Reviewer 前，必须 grep/diff 核验落盘。
  - ACT-PM-011：PM 链收尾标准步骤固定为"Reviewer pass → PM decision → handoff → commit → 停止本链 agents"；多链并行期间持续维护 Task 跟踪（每链建任务、状态即时更新）；TaskStop 前以运行时列表核对 agent 名称，不凭记忆构造。
  - 建议（待治理 authority 裁决）：将 ACT-PM-006 载体从"Gate 阶段 3 关闭登记任务卡"扩展为"所有评审输入包撰写与修复轮任务卡"，并将"待指定正式评审人/评审组"等变体并入 ACT-PM-002 残留模式清单；治理审计决定 07/08 先例模板字段缺口回改或豁免；本建议批准前不改变 ACT-PM-002/006 现状与 07/08 原文。
verification:
  method: DOC：ACT-PM-009/010/011 经治理 authority 确认转 approved 并落地 workflow 文档后，在下一次 Worker 派发、回执处理与链收尾中执行回归；E-1 载体扩展建议如获批准，在下一批评审输入包撰写任务中验证首轮无残留 findings；E-5 继续观察；07/08 先例字段缺口待治理审计裁决。
  evidenceRefs:
    - ./04-Act Backlog.md（ACT-PM-009、ACT-PM-010、ACT-PM-011，状态 proposed）
    - REVIEW-G4-CLOSE-2026-10-22-001（attempt 1/2）
    - REVIEW-RCA-2026-10-22-PM-001（attempt 1 changes_requested：模板字段缺失）
    - HANDOFF-2026-10-22-D0-CLOSE-001（E-3/E-4 事实与保留声明）
  reviewer: 治理 authority / 独立 Reviewer（待下一批次验证）
  status: pending

processDefect: confirmed
selfImprovementRef: ACT-PM-009 / ACT-PM-010 / ACT-PM-011
improvementRef: 04-Act Backlog.md#ACT-PM-009～ACT-PM-011
followUpStatus: open
recurrenceRisk: high
nextAtomicAction: 将本 RCA 与 ACT-PM-009/010/011 提交治理 authority 确认（与 ACT-PM-001/003/004/005/008 一并裁决，含 ACT-PM-006 载体扩展与 07/08 先例字段缺口处置建议）；随后回到 G5 前置裁决（外部 Multica 增补处置、WBS 0.2 完成确认、正式 G5 评审方式）。
```

## 1. 原始失败、误传与返工事实保留声明

- E-1 的 attempt 1 `changes_requested`（2 blocking + 1 suggestion）、E-2 的 PARAM-04 误传、E-3 的任务卡漏项、E-4 的首次未落盘、E-5 的外部增补与无关行、E-6 的本 RCA attempt 1 字段缺失、E-7 的 10 个 idle agents 堆积与 TaskStop 名称错误、E-8 的前三链任务跟踪缺失全部按原始记录保留，本 RCA 只做复盘登记，不改写历史。
- 本 RCA `outcome=completed` 表示复盘登记动作完成且本轮缺陷均已处置，不代表首次执行无失败；新增改进项为 `proposed`，`followUpStatus=open`。

## 2. 实际执行过程回顾（应用户要求补充，来源为会话执行事实而非仅登记材料）

本节回顾 PM 在本会话中的真实执行过程，覆盖登记材料（回执/交接/提交）之外的执行事实：

- **上下文压缩与恢复**：会话中段发生上下文压缩，PM 依自动摘要恢复后，对 G0 复核人身份、G0 包占位、WBS0.1 §11、交接 2026-10-14 记录等关键事实全部重新 grep/Read 回源核验，再派发 D0 任务卡——符合"交接快照只恢复目标与下一动作，事实回源核验"的要求；一次 ScheduleWakeup 兜底心跳尝试被运行时拒绝（非 /loop 模式），无影响，属 PM 对 harness 机制的认知缺口，已自知。
- **agent 生命周期（E-7）**：G4、G5 输入、D3-D9 链的 Worker/Reviewer 在各自 Reviewer pass 后均保持 idle，PM 未将"停止 agents"纳入收尾；累计 10 个 idle agents 直至用户提问"为什么会有那么多agent没关闭"才集中清理；其间一次 TaskStop 凭记忆使用错误名称（实际名称以运行时列表为准后成功）。自 D0 链起已执行"链闭合即停止"。
- **任务跟踪（E-8）**：前三个交付链执行期间未创建 Task 跟踪，进度可见性依赖系统提醒；D0 链（任务 #6）与本 PDCA 链（任务 #1）起恢复 TaskCreate/TaskUpdate。与 ACT-PM-005 同类复发，该项仍 proposed。
- **RCA 撰写过程（E-6）**：本 RCA 初稿直接沿用 08 先例的 yaml 字段集，未先打开 02-问题记录模板与 01 索引检查清单；attempt 1 被 Reviewer 拦截（缺 5 字段）。先例 07/08 同样缺该五字段——说明"先例驱动"会复制偏差，格式基准必须回源标准；07/08 缺口登记治理审计观察项，不回改历史。
- **决策边界保持**：三项 G5 前置裁决（外部 Multica 增补处置、WBS 0.2 完成确认、正式 G5 评审方式）与 ACT-PM 余项批准均上报用户，未自决；G4 的"pm你来"委托原话已逐字登记于 Sign-off 字段，PM 未冒充 Gate authority。
- **中断响应**：Stop hook 触发时 PM 正等待用户裁决，用户重定向至本 PDCA 复盘；执行链现场（任务 #6 已 completed、agents 已停止、提交 aaa37b6 已落盘）完整，无丢失。

## 3. PDCA 对照

- **Plan**：用户三次方向裁决（G4 委托"pm你来"、D 叶子关闭登记、D0 口径处理）→ PM 拆分为四个绑定 WBS 的交付链并逐链建任务卡；本 PDCA 链为用户第四次重定向。
- **Do**：四条链执行，KB 提交 34c9dc2 / e44c768 / dad16ca / aaa37b6；Worker 均按授权边界交付，越界项（外部 Multica 增补、§1 reviewer 占位）主动上报而非静默处理。
- **Check**：独立 Reviewer 全链复核（与 Worker 不同 actor/context）；G4 经 attempt 2、其余三链 attempt 1 pass；本 RCA 登记经 attempt 1 changes_requested 后补齐；Reviewer 对残留、口径矛盾与模板字段缺失 100% 拦截，零错误入库。
- **Act**：本 RCA 登记（含实际执行过程回顾）；ACT-PM-009/010/011 proposed；ACT-PM-006 载体扩展与 07/08 先例字段缺口处置建议待治理 authority 裁决；G5 前置裁决项（Multica 增补、WBS 0.2、评审方式）上报用户。

## 4. 有效实践与边界声明

- 精确 old→new 替换清单 + grep 自检 + git diff 边界核验、四要素决策备忘录、Worker 红线自检（G4 Worker B 误删标题自报自恢复）、独立 Reviewer 隔离、压缩恢复后回源核验在本链全部验证有效，应继续保留。
- 本 RCA 关闭不证明任何新的 SANDBOX/RUNTIME 验证发生，不改变 G0-G4 正式结论、D0-D9 叶子状态、G5=`blocked`、`design_frozen` 未形成或 `dev_eligible=false`。
- `processDefect=confirmed` 适用于 E-1～E-4、E-6～E-8 的 PM/任务卡/协议/收尾步骤缺口；E-5 作为外部与来源待查观察项登记，不归因于流程缺陷。
- `rcaLevel=L2` 依据：E-1 残留类在改进项批准落地后重复发生；E-2/E-3 与已登记 P-3/P-2 同根复发；E-8 与 ACT-PM-005 同类复发。各项均已有或新增对应 Act Backlog 载体。
