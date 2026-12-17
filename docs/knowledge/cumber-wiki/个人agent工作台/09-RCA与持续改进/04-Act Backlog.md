# Act Backlog

> 仅登记已确认或正在验证的流程改进。业务任务、普通缺陷和未确认建议不应直接混入本表。

| improvementRef | 来源 RCA | 问题与影响 | 落地载体 | 风险等级 | owner | dueDate | 验证方式 | 观察窗口 | 状态 |
|---|---|---|---|---|---|---|---|---|---|
| `ACT-CAND-001` | 待建立 RCA：治理文档存在链接/入口、目标目录与规则范围不一致的候选缺口 | 当前 README、规则领域和仓库边界容易让执行者误以为设计目标已创建或混淆平台仓与业务工作区，可能导致错误派发和越权修改 | `admin_workbench/README.md`、`.gitignore`、`AGENTS.md`、`.agents/rules/*` | medium | 待确认 | 待确认 | URL 解码链接扫描、目标目录一致性检查、双仓边界复核 | 待确认 | proposed |
| `ACT-CAND-002` | 待建立 RCA：治理资料缺少统一的 WBS/Gate/RCA 结构检查入口 | 缺少结构化核对时，孤立条目、证据缺口、状态漂移和关闭条件缺失可能直到 Gate 或关闭审计才暴露 | WBS 动态核对、Gate 矩阵、RCA 索引中的新增检查清单 | medium | 待确认 | 待确认 | 以一批活动 WBS/Gate/RCA 记录执行静态字段、反向引用和证据层级回归；不改变状态 | 待确认 | proposed |
| `ACT-CAND-003` | 待建立 RCA：活动文档中重复标题/入口和旧路径命中需要分层复核 | 直接全文替换可能误伤 REMOVED、历史、评审负向断言；不处理则可能产生重复锚点或入口歧义 | V3 链接/标题/术语扫描规则与旧文档冲突索引 | medium | 待确认 | 待确认 | URL 解码后链接与锚点检查、重复标题扫描、活动/历史/REMOVED 分层人工复核 | 待确认 | proposed |
| `ACT-CAND-004` | `RCA-2026-10-14-PM-001` | PM→subagent→review→状态回写的历史缺口包括正式派发信封、共享文件锁/租约、独立 reviewer、Gate/证据 registry、回归和版本化回写协议，存在并行覆盖、越权写入、重复回写和 Gate 漂移风险；已批准纠正方向为简化主流程、四角色分工、最小任务卡、Worker 七条红线，并按需启用复杂控制 | `04-交付计划与WBS/02-实施方案与Agent工作流.md`、`04-交付计划与WBS/04-WBS基线与动态核对机制.md`、WBS 0.4/0.5、DOC 结构检查；DOC / 设计文档模式低并发且同一文件默认串行，G5+ IMPLEMENTATION 模式用于 Worktree、测试和高级控制 | high | 主 Agent/治理负责人待确认 | 待确认 | 先验证四角色、最小任务卡、七条红线及 DOC 串行默认；增加开发者指南、跨会话 checkpoint、读取顺序和交接回归；仅在实际需要时验证 Worktree、测试、锁/租约、证据链、revision/幂等和回滚控制；观察窗口内不得改变 Gate 状态 | 待确认 | proposed |
| `ACT-PM-001` | `RCA-2026-10-21-PM-001` | 用户裁决请求曾以裸决策点清单发出（P-1），决策上下文不足导致评审中断；四要素备忘录（不可变边界/选项/权衡/PM 建议）当场验证有效 | 仓库 `.agents/workflows/templates.md` 或 `01-pm-bootstrap.md` 增加评审备忘录模板节 | medium | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一次正式评审（G2）使用模板并记录裁决轮次是否一次通过 | 待确认 | approved |
| `ACT-PM-002` | `RCA-2026-10-21-PM-001` | PM 构造编辑清单凭 Worker 自报结构印象，漏残留矛盾点（P-2），造成两轮 changes_requested；清单构造前 grep 目标文件残留模式（pending/candidate/未形成/待填写/待补/未冻结）可前置消除 | 仓库 `.agents/workflows/02-doc-execution.md` 或 PM 自检清单（2026-10-22 并入"待指定正式评审人/评审组"残留模式变体） | high | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准最小集落地 | 下一批次回写任务首轮回无清单遗漏型 findings | 用户（治理 authority）2026-10-22 批准最小集落地 | approved |
| `ACT-PM-003` | `RCA-2026-10-21-PM-001` | PM 提供冻结基准值未交叉核对现有 Schema（P-3，actor_user_id 类型）；基准值构造前必须回源核对相关现有类型/口径 | PM 裁决备忘录模板增加「基准值交叉核对」必填行 | medium | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一批次冻结基准零类型/口径错误 | 待确认 | approved |
| `ACT-PM-004` | `RCA-2026-10-21-PM-001` | Worker 引用类交付物出现章节引用错误与 R 行遗漏（G2 输入包 O1/O2）；任务卡须强制「逐章打开核验引用存在性与内容匹配」 | 仓库 `.agents/workflows/02-doc-execution.md` Worker 任务卡模板 | medium | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一引用类交付物（G3/G4 输入包）复核无引用类 findings | 待确认 | approved |
| `ACT-PM-005` | `RCA-2026-10-21-PM-001` | PM 跨仓 shell 操作在错误 cwd 执行（git pathspec）；TaskCreate 任务跟踪两次丢失未维护；操作前确认 cwd、任务跟踪持续维护或显式放弃 | PM 操作自检（无文档载体，属执行纪律；如需载体写入仓库 AGENTS.md PM 自检节） | low | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一跨仓操作零 cwd 错误；任务跟踪无静默丢失 | 待确认 | approved |
| `ACT-PM-006` | `RCA-2026-10-21-PM-002` | Gate 阶段 3 关闭登记输入包曾残留评审前措辞（D-1），G2 两轮 changes_requested 后闭环；任务卡必须包含全文残留词强制 grep 清单，扫描结果附 Worker Receipt | 评审输入包撰写、修复轮与 Gate 阶段 3 关闭登记任务卡及 workflow 文档（2026-10-22 经用户批准载体扩展） | high | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准最小集落地 | 下一次 Gate 关闭登记执行全文 grep，Receipt 无残留词误命中（历史语境除外） | 用户（治理 authority）2026-10-22 批准最小集落地 | approved |
| `ACT-PM-007` | `RCA-2026-10-21-PM-002` | 交接追加 Worker 曾将任务卡指令残留写入文件末尾第 732 行（D-2），经一轮返工删除；追加类任务必须编辑后 tail/全文核验，末尾不得含指令残留或模板外文本 | 交接/文档追加类任务卡与 workflow 文档 | high | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准最小集落地 | 下一次追加任务提交 Worker Receipt，tail/全文核验无指令残留或模板外文本 | 用户（治理 authority）2026-10-22 批准最小集落地 | approved |
| `ACT-PM-008` | `RCA-2026-10-21-PM-002` | PM 复核指令“唯一变更”未限定本次任务目标文件，既有已审 G2 diff 混入导致 F1 误报（D-3）；模板必须明确两类范围边界 | PM 复核指令模板 / Reviewer 任务卡 | medium | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一次复核明确目标文件范围，既有已审 diff 不再触发误报 | 待确认 | approved |
| `ACT-PM-009` | `RCA-2026-10-22-PM-001` | PM 凭记忆构造 Worker 任务卡事实引用，G4 修复轮将 PARAM-04 冻结归属误传为 G2（E-2），经补充回执纠正；与 P-3 同根，任务卡事实引用（Gate 归属、PARAM 状态、receipt ID、日期）必须回源核验后写入 | 仓库 `.agents/workflows/02-doc-execution.md` Worker 任务卡模板增加「事实引用回源核验」必填行 | medium | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一批次 Worker 任务卡事实引用零误传（Reviewer 无事实类 findings） | 待确认 | approved |
| `ACT-PM-010` | `RCA-2026-10-22-PM-001` | D0 补充替换【16】首次派发后 Worker 未落盘即空闲（E-4），PM grep 核验拦截并重发；Worker 任务卡必须要求显式回执（逐条结果+自检原始输出），空闲通知不等于回执；PM 分派 Reviewer 前必须 grep/diff 核验落盘 | 仓库 `.agents/workflows/02-doc-execution.md` Worker 任务卡模板回执节 + PM 分派前自检 | low | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一批次无"idle 但未落盘"事件；PM 落盘核验记录随 Receipt 留证 | 待确认 | approved |
| `ACT-PM-011` | `RCA-2026-10-22-PM-001` | 各链 Reviewer pass 后 agents 保持 idle 堆积至 10 个、用户提问后才清理（E-7）；前三链未维护 Task 跟踪（E-8，与 ACT-PM-005 同类复发）；PM 链收尾标准步骤必须含"停止本链 agents"并持续维护任务跟踪，TaskStop 名称以运行时列表为准 | 仓库 `.agents/workflows/02-doc-execution.md` PM 自检节（链收尾步骤：Reviewer pass → PM decision → handoff → commit → 停止本链 agents） | low | 主 Agent/PM | 用户（治理 authority）2026-10-22 批准 | 下一批次链闭合后无 idle agent 堆积；任务跟踪无静默丢失 | 待确认 | approved |

> 本表新增的 `ACT-CAND-*` 均为本轮静态审计产生的候选，尚未确认对应 RCA、流程缺陷或责任归属；不得据此标记 `approved`、`closed` 或改变任何 Gate/WBS 状态。
> `ACT-PM-001～ACT-PM-008` 来源于 `RCA-2026-10-21-PM-001/002`（PM 执行流程 PDCA 复盘）；`ACT-PM-002/006/007` 已于 2026-10-22 批准并落地 `.agents/workflows/02-doc-execution.md`；`ACT-PM-001/003/004/005/008` 已经用户（治理 authority）2026-10-22 批准转 approved（与本批 009～011 同次裁决），回归验证完成前观察窗口保持"待确认"，不得据此改变任何 Gate/WBS 状态。
> `ACT-PM-009～ACT-PM-011` 来源于 `RCA-2026-10-22-PM-001`（G4 关闭与 D 叶子关闭执行链 PDCA 复盘，含实际执行过程回顾），已经用户（治理 authority）2026-10-22 批准转 approved。同 RCA 登记的两条建议同次裁决：① ACT-PM-006 载体扩展至评审输入包撰写/修复轮任务卡、ACT-PM-002 残留模式清单并入"待指定正式评审人/评审组"变体——已批准并落地 `.agents/workflows/02-doc-execution.md`；② 先例 RCA-2026-10-21-PM-001/002（07/08 文件）缺 02 模板五字段（sourceId/wbsId/requirementRefs/baselineVersion/gate）——裁决豁免、不回改历史，登记为先例偏差观察项；自 RCA-2026-10-22-PM-001 起格式基准强制回源 02 模板/01 检查清单。

- `proposed`：已提出，待评估或审批。
- `approved`：已批准，待实施。
- `implementing`：正在更新规则、测试、Gate、契约或工具。
- `verifying`：正在执行回归验证。
- `observing`：验证通过，处于观察窗口。
- `closed`：观察完成且无回归。
- `rolled-back`：改进无效或产生不可接受影响，已回滚。

每个条目必须引用来源 RCA；没有回归证据和观察窗口结论时不得标记 `closed`。
