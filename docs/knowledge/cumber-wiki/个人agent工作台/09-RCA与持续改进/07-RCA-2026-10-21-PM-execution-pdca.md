# RCA-2026-10-21：PM 执行流程 PDCA 复盘（评审引导 / 清单核验 / 基准核对缺陷）

> 本记录为里程碑/Gate review 驱动的 PDCA 复盘（G1 正式评审 pass、D1/D2 关闭后由用户显式发起）。只登记 PM 执行流程层的缺陷事实、根因与改进指向，不删除、不改写任何首次失败或返工事实，不改变任何 Gate、Sign-off、`dev_eligible` 或 WBS 状态。

```yaml
rcaId: RCA-2026-10-21-PM-001
reviewId: RCA-2026-10-21-PM-001
eventType: gate-failure + retry + evidence-gap（PDCA 复盘聚合）
sourceTaskId:
  - WBS-RECON-001
  - D1.8
  - D1.9
  - GOV-DRIFT-001
  - G1-INPUT-PREP-001
  - G1-PARAM-FREEZE-001
  - D1.10
  - D1-CLOSE-001
  - D2-CLOSE-001
  - G2-INPUT-PREP-001
  - KB 提交
projectRef: admin-workbench
owner: 主 Agent/PM
reviewer: 独立 Reviewer 各 receipt（见 evidenceRefs）
dueDate: 2026-10-21

firstSymptom: 用户在 G1 评审中拒绝 PM 发出的裸决策点清单，反馈「没有给足上下文，我没法决策」，评审中断。
expected: PM 在评审引导、编辑清单构造、冻结基准值构造三个前置环节即提供充分上下文与核验，一次性通过独立 Reviewer 与用户裁决。
actual: 三类 PM 规划/基准层缺陷均在执行中暴露，全部由独立 Reviewer 或用户在写入权威文档后、Gate 登记前捕获；当场纠正或 Reviewer 驱动返工后全部闭环，代价为 4 轮返工。
outcome: completed
executionTrace:
  - P-1：PM 以裸决策点清单发起 G1 裁决，用户拒绝；当场纠正为四要素备忘录（不可变边界/选项/权衡/PM 建议），PARAM-10/14/15/17、D1.10、PARAM-04 共 6 轮裁决全部一次通过
  - P-2：PM 构造 G1 登记编辑清单时凭 Worker 自报结构印象，漏 §1/§2/§5.5 三处；REVIEW-G1-CLOSE-2026-10-21-001/002 两轮 changes_requested（4+1 项），`-003` pass
  - P-3：PM 提供冻结基准值 actor_user_id BIGINT UNSIGNED，未交叉核对现有 Schema users.id VARCHAR(64)；Worker D attempt 2 修正，REVIEW-D1.10-FREEZE-2026-10-21-001 pass
  - P-4（次要，Worker 层）：G2 输入包 07-1 章节引用错误与 R04 遗漏，Reviewer 非阻塞观察，attempt 2 修正；D1.9 Worker E4 未 Read 被拒；PM git add 在错误 cwd 执行；TaskCreate 两次 Task not found
  - 全部缺陷闭环后 G1=pass、D1/D2=COMPLETED、G2 输入就绪，用户显式发起本 PDCA 复盘
evidenceRefs:
  - ../00-项目总览与控制面/02-当前工作与会话交接.md（HANDOFF-2026-10-21 各会话记录）
  - REVIEW-G1-CLOSE-2026-10-21-001 / -002 / -003
  - REVIEW-D1.10-FREEZE-2026-10-21-001
  - REVIEW-G2-INPUT-2026-10-21-*
  - REVIEW-D1-CLOSE-* / REVIEW-D2-CLOSE-*

symptom: 用户在 G1 评审中断裁决：裸决策点清单无选项、权衡与建议；后续独立 Reviewer 又捕获编辑清单遗漏与冻结基准值类型错误。
impact: 无错误事实入库——全部缺陷被独立 Reviewer 或用户在写入权威文档后、Gate 登记前捕获，Reviewer 机制 100% 捕获 PM/Worker 失误；代价为 4 轮返工与一次评审中断。
rootCause: PM 层三根因（均属流程性缺口，非单点失误）：
  - 评审引导结构缺失：裁决请求未强制携带不可变边界、选项、权衡、PM 建议四要素
  - 编辑清单构造缺 grep 核验步骤：凭 Worker 自报结构印象登记，未对目标文件残留模式（pending/candidate/未形成/待填写/待补/未冻结）做前置扫描
  - 冻结基准值构造缺交叉核对步骤：未回源核对相关现有 Schema 类型与口径即下发
causeCategory: orchestration
rcaLevel: L1

actualAttempts:
  - P-1：当场修正为四要素备忘录，6 轮裁决一次通过（保留首次被拒事实）
  - P-2：Reviewer 驱动返工两轮（4+1 项 findings），第三轮 pass（保留 001/002 changes_requested 事实）
  - P-3：Worker D attempt 2 修正类型为 VARCHAR(64) 对齐 users.id（保留 attempt 1 错误基准事实）
  - P-4：Worker attempt 2 修正引用与 R04；E4 被拒后按红线重执行；PM cwd 错误当场重执行；TaskCreate 丢失后放弃任务跟踪（全部保留首次失败）
failureOrUnknownCause: 无未知原因；三类根因均已定位到 PM 前置核验步骤缺失，且复核链路依赖 Reviewer 人工捕获而非 PM 前置自检。
retryDecision: P-1 当场修正；P-2/P-3/P-4 由 Reviewer 驱动返工；均保留首次失败与重试链，不删除原始阻断与 changes_requested 事实。
finalResult: 全部缺陷闭环；G1=pass（用户正式评审结论，独立于本 RCA）、D1/D2=COMPLETED、G2 输入就绪；无错误事实进入权威文档或 Gate 登记。
remainingProblem: 复核质量依赖 Reviewer 人工捕获；PM 前置核验步骤（评审引导模板、清单 grep 核验、基准值交叉核对）在 workflow 文档中缺失，属流程性缺口，需 Act Backlog 载体固化。

containment: 评审中断当场停止裸清单模式；所有 changes_requested findings 在 Gate 登记前完成返工，不带病推进。
correctiveAction: 登记 Act Backlog ACT-PM-001～ACT-PM-005，分别覆盖评审备忘录模板、清单 grep 核验、基准值交叉核对、引用类交付物逐章核验、PM 操作自检五类改进。
preventiveAction:
  - ACT-PM-001：仓库 templates.md 或 01-pm-bootstrap.md 增加评审备忘录四要素模板节
  - ACT-PM-002：02-doc-execution.md 或 PM 自检清单增加清单构造前 grep 残留模式核验步骤
  - ACT-PM-003：PM 裁决备忘录模板增加「基准值交叉核对」必填行
  - ACT-PM-004：02-doc-execution.md Worker 任务卡模板强制「逐章打开核验引用存在性与内容匹配」
  - ACT-PM-005：PM 操作自检纪律（cwd 确认、任务跟踪持续维护或显式放弃）
verification:
  method: DOC：Act Backlog 条目经治理 authority 确认转 approved 并落地仓库 workflow 文档后，按各条目验证方式在下一批次执行中回归。
  evidenceRefs:
    - ./04-Act Backlog.md（ACT-PM-001～ACT-PM-005，状态 proposed）
  reviewer: 治理 authority（待确认）
  status: pending

processDefect: confirmed
selfImprovementRef: ACT-PM-001 / ACT-PM-002 / ACT-PM-003 / ACT-PM-004 / ACT-PM-005
improvementRef: 04-Act Backlog.md#ACT-PM-001～ACT-PM-005
followUpStatus: open
recurrenceRisk: medium
nextAtomicAction: Act Backlog 条目经治理 authority 确认后转 approved，并落地到仓库 workflow 文档（templates.md / 01-pm-bootstrap.md / 02-doc-execution.md / AGENTS.md PM 自检节）。
```

## 1. 原始失败与返工事实保留声明

- P-1 裸清单被拒、P-2 两轮 changes_requested、P-3 attempt 1 错误基准、P-4 Worker 层引用错误/未 Read/cwd 错误/TaskCreate 丢失等全部首次失败事实均按原始记录保留，本 RCA 只做复盘登记，不改写历史。
- 本 RCA `outcome=completed` 表示**复盘登记动作完成**且缺陷均已闭环，不代表首次执行无失败；attempt/修正链已在 `executionTrace` 与 `actualAttempts` 中按时间顺序保留。

## 2. 边界声明

- 本 RCA 关闭不证明任何业务任务完成、任何 Gate 通过或任何运行时验证发生。
- G1=pass 系用户正式评审结论，与本 RCA 独立；本 RCA 不据此改变 G1 Sign-off、D1/D2 状态、G2 及以后 Gate 状态或 `dev_eligible=false`。
- 本 RCA 不修改 `a-archive/` 任何内容，不删除任何历史失败事实。

## 3. 流程缺陷判断

- `processDefect=confirmed`：三类根因均属 PM 执行流程缺口（评审引导结构、清单核验步骤、基准核对步骤），非单点失误。
- Reviewer 机制本次 100% 捕获 PM/Worker 失误，证明现有 `PM → Worker → Reviewer → PM decision` 隔离有效；缺口在 PM 前置自检，改进载体为 ACT-PM-001～ACT-PM-005。
- `recurrenceRisk=medium`：在 Act 条目落地为 workflow 文档强制步骤前，同类缺陷仍可能复发；`followUpStatus=open`，待治理 authority 确认后推进。
