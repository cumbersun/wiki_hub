# G3 评审输入包：Web、测试与安全

> **项目**：`admin-workbench` / 个人 Agent 工作台
> **Gate**：G3：Web、测试与安全 Gate
> **输入版本**：`D6-D9-INPUT-2026-10-22`
> **状态**：`pass`（2026-10-22 正式评审通过；详见 §6.2 退出记录）
> **当前准入**：`dev_eligible=false`
> **证据层级**：本包只汇总 `DOC` 评审输入；真实浏览器/API 联调、Provider、Meegle/Codrive、Nimbus/CI、云主机、真实 Git/Worktree、备份恢复演练等外部验证 `RUNTIME deferred`。
> **WBS 关联**：主 `WBS-D6`、`WBS-D9`

本文件只组装 G3 的评审输入，不重新定义 D6/D9 设计正文，也不构成 G3 通过、D6/D9 完成、`design_frozen` 或任何 `dev_eligible` 变更。权威内容回链：

- [项目控制面索引](../00-项目总览与控制面/00-项目控制面索引.md)、[当前工作与会话交接](../00-项目总览与控制面/02-当前工作与会话交接.md)
- [设计一致性验证矩阵与质量门禁](./01-设计一致性验证矩阵与质量门禁.md)、[全链路集成联调与端到端验收方案](./02-全链路集成联调与端到端验收方案.md)、[证据规范与验收物料](./04-证据规范与验收物料.md)
- [G1 评审输入包（已冻结身份基线来源）](./05-G1身份领域与权限评审输入包.md)、[G2 评审输入包（已冻结规则/接口/资源基线来源）](./06-G2规则接口与资源评审输入包.md)
- D6：[workbench-web 看板 README](../06-模块设计与实现/02-workbench-web-看板/README.md)、[02-1 Web 前端工程架构与实时数据流](../06-模块设计与实现/02-workbench-web-看板/02-1-Web前端工程架构与实时数据流.md)、[02-2 六泳道看板与多维过滤系统](../06-模块设计与实现/02-workbench-web-看板/02-2-六泳道看板与多维过滤系统.md)、[02-3 Task 详情抽屉五大 Tab 规范](../06-模块设计与实现/02-workbench-web-看板/02-3-Task详情抽屉五大Tab规范.md)、[02-4 Requirement Inbox 候选需求流](../06-模块设计与实现/02-workbench-web-看板/02-4-Requirement-Inbox候选需求流.md)
- [原则与范围决策](../03-项目决策与基线/01-原则与范围决策.md)、[详细技术决策](../03-项目决策与基线/02-详细技术决策.md)
- [WBS 完全任务拆解与交付字典](../04-交付计划与WBS/01-WBS完全任务拆解与交付字典.md)
- [未决参数与运维冻结清单](../08-风险、差距与未决事项/04-未决参数与运维冻结清单.md)、[D0-D10 与 G0-G5 冻结追踪](../08-风险、差距与未决事项/02-D0-D10与G0-G5冻结追踪.md)、[运行时验证与 deferred 登记](../08-风险、差距与未决事项/03-运行时验证与deferred登记.md)、[Pilot 验证计划](../08-风险、差距与未决事项/06-Pilot验证计划.md)

---

## 1. G3 评审元数据

| 字段 | 当前值 |
|---|---|
| `projectRef` | `admin-workbench` |
| `gate` | `G3` |
| `inputBaselineVersions` | `D6-D9-INPUT-2026-10-22` |
| `wbsRefs` | `WBS-D6`（主）；`WBS-D9`（主） |
| `requirementRefs` | 质量矩阵 `R02`/`R03`/`R05`/`R06`/`R07`/`R09` 行（按矩阵 §3 实际 Gate 列逐行核对；`R01`/`R04` 归属 G1/G2/G4，`R08` 归属 G2/G4/G5，均不含 G3，不计入本包 requirementRefs）；D6、D9 追溯行 |
| `owner` | 主 Agent/PM |
| `reviewer` | 用户（治理 authority，2026-10-22 正式评审）；复核：g3-close-reviewer（REVIEW-G3-CLOSE-2026-10-22-001） |
| `evidencePlan` | `DOC`：输入完整性、追溯、S1-S12/A1-A12 覆盖、安全测试六域覆盖与 Gate 结构检查 |
| `runtimeStatus` | 所有真实浏览器/API 联调、Provider、Meegle/Codrive、Nimbus/CI、云主机、真实 Git/Worktree、备份恢复演练等外部验证 `deferred` |
| `currentDecision` | `pass`：2026-10-22 正式评审通过；允许进入 D10/G4 跨文档一致性准备；不允许 WBS 1-8 实施；`dev_eligible` 保持 `false` |
| `signOff` | 已形成：2026-10-22，签署人=用户（治理 authority），复核人=g3-close-reviewer（REVIEW-G3-CLOSE-2026-10-22-001）；详见 §6.2 |
| `dev_eligible` | `false` |

### 1.1 G3 准出规则（引自质量矩阵 §4 G3 行，本包不重新定义）

G3 通过必须同时满足：

1. D6、D9 评审完成；
2. 每个 S1-S12 有成功、失败、边界、降级、证据和责任人；
3. Mock 与真实事实边界清晰；
4. 安全测试覆盖 Token、Shell、路径、Origin、并发和权限；
5. 退出证据为 `DOC` 三层测试矩阵、安全矩阵、测试数据和环境前置清单。

G3 不通过时回到 D6/D9；不得进入冻结评审；不等于 G4/G5、`design_frozen` 或 `dev_eligible`。

---

## 2. 输入清单与完整性

| 输入 | 来源 | 当前完整性 | 需要评审确认的结论 |
|---|---|---|---|
| D6 模块定位与界面架构总览 | workbench-web README §1–§5 | `ready` | 看板/Inbox/详情抽屉五 Tab、技术栈、当前边界与 FUTURE 与子文档一致 |
| D6 前端工程架构与 SSE 实时数据流 | 02-1 §1–§6 | `ready` | 工程组织、SSE 架构、Cookie 认证、Companion 降级、当前能力与 FUTURE 边界清晰 |
| D6 六泳道看板与多维过滤 | 02-2 §1–§5 | `ready` | 六泳道、URL Query 同步过滤、卡片规格、操作边界、渲染性能要求完整 |
| D6 Task 详情抽屉五大 Tab | 02-3 §1–§4 | `ready` | 五大 Tab、Session 创建/恢复前置条件、FUTURE 边界清晰 |
| D6 Requirement Inbox 候选需求流 | 02-4 §1–§5 | `ready` | 候选来源、用户确认创建、去重、Companion 不可用降级边界清晰 |
| D9 三层测试模型（L1/L2/L3） | 02-方案 §1.1；质量矩阵 §1.2 | `ready` | DOC/SANDBOX/RUNTIME/deferred 四层语义与证据类型分层清晰 |
| D9 S1-S12 L1/L2/L3 覆盖矩阵 | 02-方案 §3/§4/§5 | `ready` | 每场景成功/失败/边界/降级/证据/责任人可逐项追溯 |
| D9 A1-A12 异常注入矩阵 | 02-方案 §4.1 | `ready` | 12 项异常主题、断言与关联场景完整 |
| D9 测试数据/fixture 与环境前置 | 02-方案 §2.1/§2.2、§6.1 | `ready` | fixture 注入器、测试数据样本、L2/L3 环境最低检查与真实环境登记要求明确 |
| D9 证据记录模板与保存规范 | 02-方案 §1.2；证据规范 §1–§5 | `ready` | 证据字段、层级、脱敏、失败/重试保留规则完整 |
| 安全测试六域覆盖映射（Token/Shell/路径/Origin/并发/权限） | 02-方案 §3/§4.1；质量矩阵 §4 G3 行、§5 | `ready` | Token→A3/S1；Shell→A3；路径→A3/S4/S11；Origin→A4/S1/S5/S11/S12；并发→A5/A9；权限→A2/S9/S10 |
| 已冻结基线（G3 测试输入约束） | 台账 §2 PARAM-01–PARAM-11/14/15/17 行；G1/G2 输入包 §5 | `ready` | PARAM-10/14/15/17（身份）与 PARAM-01/02/03/05/06/07/08/09/11（同步/部署/资源）作为 D6/D9 已冻结输入约束；具体冻结值以台账为准，本包不重复定义 |
| D6/D9/R 行质量矩阵追溯 | 质量矩阵 §2、§3、§4、§5 | `ready` | D6/D9 行、R02/R03/R05/R06/R07/R09 行、G3 Gate 行与 S/A 行已回链 |
| G3 签署字段 | 冻结追踪 §3 G3 行 | `complete` | 签署人=用户（治理 authority）、复核人=g3-close-reviewer（REVIEW-G3-CLOSE-2026-10-22-001）、日期=2026-10-22、证据位置见 §6.2 |
| G3 结构完整性自查 | 质量矩阵 §4.1 | `reviewed` | 本包逐条满足检查清单；2026-10-22 正式评审复核通过 |

---

## 3. D6/D9 范围评审要点

### 3.1 必须确认的当前能力

- Web 认证感知：服务端 Session + HttpOnly/Secure/SameSite Cookie；REST/SSE 均同源携带 Cookie；不读取/不保存 CLI Token，不设置 `Authorization: Bearer`；
- 六泳道看板：`pending`/`coding`/`test`/`pre`/`done`/`blocked`；Project Registry 项目筛选、创建人筛选与"只看我的"、状态筛选、即时搜索、显式"包含已删除"筛选并标记；URL Query 同步；
- Task 详情抽屉五大 Tab：概览、Agent 执行、Worktree、交付发布、过程材料；创建/恢复 Session 前置校验（Task 存在未软删除、已有关联 Worktree、用户选 Provider、恢复原 Provider、幂等键）；
- Requirement Inbox：候选展示、逐条用户确认创建、外部关联去重、查询失败显示原因不使用旧缓存；
- SSE 局部刷新：`task_created`/`task_updated`/`session_updated` 事件触发局部或全量补偿；断线按 PARAM-11 冻结口径（15s keep-alive、100 条缓冲、Last-Event-ID、超 2 分钟全量合并）；
- 无 Companion 降级：看板、Task 创建/编辑/筛选、状态推进、Inbox 候选展示、详情查看继续可用；仅本地 Worktree/Agent Session 操作提示连接 Companion；
- 冲突与并发提示：`revision` 乐观锁，409 时提示刷新重试，不静默覆盖；
- 创建/恢复 Agent Session：仅在已有 Worktree 且用户明确选择 Provider 时发起；不提供在线 Agent 对话；
- D9 三层测试矩阵：L1 DOC 覆盖矩阵、L2 SANDBOX 成功/失败/边界/降级断言、L3 RUNTIME 全部 `deferred`；
- S1-S12 每场景具备成功、失败、边界、降级、证据位置与责任人；A1-A12 异常注入矩阵覆盖契约漂移、权限、注入、CSRF/Origin、并发、迁移、外部失败、SSE 补偿、Provider 并发、Worktree 清理、备份恢复与回滚；
- fixture 注入器提供 Token/Cookie/Secret/外部凭据，不进入日志、Context Envelope、截图或过程材料；
- deferred 登记：S1-S12/A1-A12 的 DOC/SANDBOX/RUNTIME 当前状态均在 deferred 登记中可见。

### 3.2 必须排除的语义

- 在线 Agent 对话、Web 发送消息、完整 Transcript、Web 停止本地 Agent Session 属于 FUTURE，不进入当前 D6/G3；
- 飞书回调、机器人、机器人代码查询、OpenID、卡片交互属于 FUTURE，不进入当前 D7/D9 验收；
- Web 不读取 CLI Token；Token 不出现在 URL/上下文/日志；Web 不直接执行 Git/Shell/CLI、不读取本地文件；
- Agent/Multica/Companion 不得绕过用户确认直接创建 Task；
- `DOC`/Mock/截图不能写成 `RUNTIME passed`；不预设不存在的脚本文件名或命令；不使用旧缓存冒充最新结果。

### 3.3 D6/D9 范围问题判定

| 检查项 | 当前判断 | 处置 |
|---|---|---|
| 范围遗漏 | 尚未发现 D6/D9 主能力域断链；S1-S12/A1-A12 覆盖映射完整 | 由评审逐项确认 |
| 范围膨胀 | FUTURE/REMOVED 边界在 README §4、02-1 §6、02-3 §4、02-4 §1 与台账 PARAM-16 显式分层 | 如有争议回退 D6 或 D9 |
| Mock/真实边界混淆 | 02-方案 §1.2/§5、证据规范 §1 明确 L1/L2 通过不等于 L3 | 出现误写按 P0 阻断 |
| 安全六域覆盖缺口 | Token/Shell/路径/Origin/并发/权限均映射至 S/A 用例 | 发现缺口按 P1 阻断 |
| 已冻结基线漂移 | G1/G2 已冻结 PARAM 作为 D6/D9 输入约束 | 发现漂移按 P1 阻断 |
| 运行时误宣称 | 全部真实外部验证保持 `deferred` | 任何误宣称立即阻断 |

---

## 4. 关键追溯索引

| 主题 | 决策/设计 | WBS | S/A | Gate/证据 |
|---|---|---|---|---|
| Web 认证感知与凭据边界 | 02-1 §3/§5；统一身份 §2；PARAM-14 | 6.1、8.1 | S1；A2/A4 | G1/G3；DOC/deferred |
| 六泳道看板与过滤 | 02-2 §1–§5；README §2.1 | 6.1–6.4 | S2/S9；A5 | G3；DOC |
| 详情抽屉五 Tab 与 Session 前置 | 02-3 §1–§4；README §2.3 | 6.2–6.4 | S5/S9/S10；A5/A9 | G3；DOC |
| Requirement Inbox 与外部关联 | 02-4 §1–§5；README §2.2 | 6.3 | S3；A3/A7 | G3；DOC/deferred |
| SSE 实时数据流与断线补偿 | 02-1 §2；PARAM-11；API §4 | 6.1、8.1–8.2 | S2/S6；A8 | G2/G3；DOC/deferred |
| Companion 检测与降级 | 02-1 §4；02-4 §5；统一身份 §4；PARAM-15 | 6.1、6.4 | S1；A4 | G1/G3；DOC/deferred |
| 三层测试模型与证据层级 | 02-方案 §1.1/§1.2/§2；证据规范 §1–§5；质量矩阵 §1.2 | 8.1–8.4 | S1-S12 全量 | G3/G4；DOC |
| S1-S12 成功/失败/边界/降级 | 02-方案 §3/§4/§5；质量矩阵 §5 | 8.1–8.4 回链 1.0–7.4 | S1-S12 | G3；DOC/deferred |
| A1-A12 异常注入矩阵 | 02-方案 §4.1 | 8.1–8.4 | A1-A12 | G3；DOC |
| 安全六域（Token/Shell/路径/Origin/并发/权限） | 02-方案 §3/§4.1；A2/A3/A4/A5/A9；质量矩阵 §4 G3 行 | 8.1–8.4 | S1/S4/S9/S10/S11/S12；A2/A3/A4/A5/A9 | G3；DOC/deferred |
| 测试数据、fixture 与环境前置 | 02-方案 §2.1/§2.2/§6.1；deferred 登记 §4 | 8.1–8.4 | S1-S12/A1-A12 | G3；DOC |
| Pilot 关系与边界 | Pilot 计划 §1–§7 | 8.3–8.4 | P1-P7 覆盖 S1/S2/S4/S5/S6/S8/S12/A7 | G3 后；deferred |

---

## 5. P0/P1、未决项与 PARAM 评审议程

本包不冻结任何参数值；D6/D9 范围内当前无 `candidate`/`design_blocked` 状态的待冻结参数。以下议程仅逐项列出需要评审确认的口径与已冻结基线引用。

### 5.1 PARAM-13：真实验证窗口和物证（D9/D10，`deferred`）

- 当前状态：`deferred`（台账 §2）；云主机、用户名/密码认证、外部 API、Nimbus/CI、Git 和 MySQL 真实物证待安排；飞书/机器人属于 FUTURE，不进入当前验证窗口。
- 议程：评审确认 PARAM-13 的 `deferred` 口径与 deferred 登记（03-登记 §2/§3/§4）一致性；确认 S1-S12/A1-A12 的 RUNTIME 列全部保持 `deferred` 且所需真实条件已逐项登记；确认真实验证窗口、责任人、执行窗口、脱敏证据位置仍未排定，不得在本包写成已排定。
- 所需评审角色：QA、运维、治理 authority。
- 关闭条件（不在本包内完成）：登记环境、责任人、窗口和脱敏证据位置；真实验证未执行前保持 `deferred`。

### 5.2 PARAM-16：飞书回调身份与重放（D1/D7，`deferred` / FUTURE）

- 当前状态：`deferred` / FUTURE（台账 §2）；不进入当前 D1/D7 实现、Gate 或验收；未来重新立项时评审冻结并完成安全评审与 SANDBOX 测试。
- 议程：评审确认 D6/D9 范围与 S/A 用例中不包含飞书回调、机器人、OpenID、卡片交互；如未来重新立项，回到对应 D 包、RTM、WBS 与 Gate 重新评审。

### 5.3 已冻结基线作为 G3 测试输入约束

- PARAM-10/14/15/17（身份域，G1 冻结）：CLI Token 生命周期、Web Session/Cookie、Companion 握手、身份安全审计作为 D6/D9 测试输入约束；具体冻结值以台账 §2 与 G1 输入包 §5 为准，本包不重复定义。
- PARAM-08/09（Worktree/Provider，G2 冻结）：Worktree 清理、Provider/Multica 生命周期作为 D6 详情抽屉 Session 前置与 D9 S5/S10/A9/A10 测试输入约束。
- PARAM-01/02/03/05/06/07（同步/部署/备份/RPO-RTO/恢复演练，G2 冻结）：作为 D9 S11/S12/A6/A11/A12 测试输入约束；其中 PARAM-04（Drizzle 单向迁移/回滚，已于 2026-10-21 G2 冻结）与 A6 迁移失败、A12 回滚测试的约束关系，评审时须逐项核对。
- PARAM-11（SSE 重连与补偿，G2 冻结）：作为 D6 02-1 §2 与 D9 S2/S6/A8 测试输入约束。
- 议程：评审逐项核对上述已冻结值在 D6/D9 测试矩阵中的一致引用；发现漂移按 P1 阻断并回退对应 D 包。

### 5.4 当前不得默认为已关闭

- `PARAM-13` 保持 `deferred`；真实验证窗口、责任人、物证位置未排定；
- `PARAM-16` 保持 `deferred` / FUTURE；不进入当前实现或验收；
- G3 签署字段已形成（2026-10-22，签署人=用户（治理 authority），复核人=g3-close-reviewer（REVIEW-G3-CLOSE-2026-10-22-001）；冻结追踪 §3 G3 行已回写，详见 §6.2）；
- D6/D9 已经 2026-10-22 正式评审确认；G3=`pass`；`dev_eligible=false` 保持；
- 所有运行时外部验证保持 `deferred`。

### 5.5 G3 评审时必须确认的 P0/P1 规则

- 原则冲突、安全绕过、数据丢失、错误放行属于 P0，必须阻断；
- 契约、流程或恢复不可执行属于 P1，必须阻断；
- S1-S12 缺成功/失败/边界/降级/证据/责任人任一要素，或安全六域缺覆盖，均按 P1 阻断；
- Mock/真实边界混淆、`DOC`/Mock 写成 `RUNTIME passed` 按 P0 阻断；
- 未决参数不得用示例值或产品目标替代；`accepted-risk`、RCA 关闭、代码存在、Mock 成功、发布受理不能替代 Gate 退出证据；
- `blocked` 与 `deferred` 必须保留，不得为满足进度改写为 `completed`/`passed`。

---

## 6. G3 评审议程与输出

### 6.1 评审议程

1. 确认输入版本、项目标识、D6/D9 owner/reviewer 与证据计划；
2. 逐项评审 §3.1 当前能力与 §3.2 排除语义；
3. 核对 D6 五项设计文档（README、02-1、02-2、02-3、02-4）的界面、过滤、详情、Inbox、SSE、Companion 降级与 FUTURE 边界一致性；
4. 逐项核对 S1-S12 每个场景的成功、失败、边界、降级、证据位置与责任人覆盖，确认 L1/L2/L3 三层断言无断链；
5. 逐项核对 A1-A12 异常注入矩阵与 S 场景的关联，确认 Mock 与真实事实边界清晰，L3 RUNTIME 全部 `deferred`；
6. 核对安全测试六域（Token、Shell、路径、Origin、并发、权限）覆盖映射，确认每域至少一条 S 或 A 用例、断言与证据位置；
7. 核对测试数据/fixture 设计、fixture 注入器、L2/L3 环境前置清单与 deferred 登记一致性；执行 §5 PARAM-13/PARAM-16 口径确认议程；
8. 检查是否存在未关闭 P0/P1；形成 `pass`、`conditional` 或 `blocked` 结论；
9. 填写签署人、复核人、日期、证据位置与下一阶段允许性。

### 6.2 G3 退出记录模板

| 字段 | 正式记录 |
|---|---|
| 输入版本 | `D6-D9-INPUT-2026-10-22` |
| P0/P1 状态 | 无未关闭 P0/P1；F-001（02-2 §5 误引 React 生态库 `@tanstack/react-virtual`，与 Vue 3 基线不一致）评审步骤 3 发现，评审人裁决路径 A，Worker `G3-F001-FIX-001` 单行修复并经 PM 核验闭环，发现与修复事实保留 |
| D6 范围与交互结论 | 评审通过（2026-10-22）：五项设计文档交叉一致，12 项当前能力与 5 项排除语义经评审人逐项确认 |
| D9 三层测试矩阵结论 | 评审通过（2026-10-22）：L1/L2/L3 模型、证据模板、fixture、L2/L3 环境前置清单完整 |
| S1-S12 覆盖结论（成功/失败/边界/降级/证据/责任人） | 评审通过（2026-10-22）：12 场景成功/失败/边界/降级/证据/责任人三层无断链；L3 RUNTIME 全部 deferred |
| A1-A12 异常矩阵结论 | 评审通过（2026-10-22）：12 项异常断言与关联场景完整 |
| 安全六域（Token/Shell/路径/Origin/并发/权限）覆盖结论 | 评审通过（2026-10-22）：Token/Shell/路径/Origin/并发/权限均映射至 S/A 用例、断言与证据位置 |
| 测试数据/fixture 与环境前置清单结论 | 评审通过（2026-10-22）：fixture 注入器凭据边界、数据样本与 deferred 登记一致 |
| PARAM-13 `deferred` 口径与登记完整性结论 | 确认（2026-10-22）：保持 `deferred`；真实验证窗口、责任人、脱敏物证位置仍未排定，与 deferred 登记 §2/§3/§4 一致 |
| PARAM-16 FUTURE `deferred` 口径结论 | 确认（2026-10-22）：FUTURE deferred；D6/D9 范围与 S/A 用例不含飞书回调/机器人/OpenID/卡片交互 |
| 三层测试矩阵/安全矩阵/测试数据与环境前置清单证据位置 | `02-全链路集成联调与端到端验收方案.md` §1–§6；`03-运行时验证与deferred登记.md` §2–§4；`01-设计一致性验证矩阵与质量门禁.md` §4/§5 |
| G3 结论 | `pass` |
| 整改项与截止日期 | 无（F-001 已于评审中修复闭环） |
| 失败回退 D 包 | 无（若后续发现问题，按问题来源回退 D6 或 D9） |
| 签署人 | 用户（治理 authority，2026-10-22 正式评审） |
| 复核人 | g3-close-reviewer（`REVIEW-G3-CLOSE-2026-10-22-001`） |
| 日期 | 2026-10-22 |
| 证据位置 | 本输入包 §6.2；冻结追踪 §2/§3；REVIEW-G3-CLOSE receipts；交接记录 |
| 是否允许进入 D10 / G4 准备 | 是：允许进入 D10/G4 跨文档一致性准备 |
| 是否允许 WBS 1-8 实施 | 否，必须等待 G5 |
| `dev_eligible` | `false` |

### 6.3 G3 三种结论路径

- **若 `pass`**：记录正式 sign-off、输入版本、P0/P1 结论、整改项与证据位置；允许进入 D10/G4 跨文档一致性准备；不允许 WBS 1-8；`dev_eligible` 保持 `false`。
- **若 `conditional`**：记录条件项、owner、截止日期、重新评审条件和回退位置；仅明确允许的后续设计工作可继续；涉及原则、安全、数据丢失或错误放行的问题必须保持 `blocked`；不得以 conditional 解除 G5 前实施禁令。
- **若 `blocked`**：回退 D6 或 D9；在风险/差距台账新增或更新条目；保留失败、重试和复核记录；不得通过补写 RCA、接受风险或修改状态绕过阻断。

---

## 7. 当前 G3 结论

| 项目 | 当前值 |
|---|---|
| 输入是否完整 | `是：D6/D9 输入材料已形成并组装，且已经 2026-10-22 正式评审确认` |
| 是否已正式评审 | `是：2026-10-22 正式评审完成（治理 authority）` |
| G3 当前状态 | `pass` |
| G3 允许下一步 | 允许进入 D10/G4 跨文档一致性准备 |
| G3 不允许事项 | `dev_eligible` 保持 `false`；WBS 1-8 仍禁止实施，必须等待 G5；所有运行时外部验证保持 `deferred`；不得声明 `design_frozen`、G5 通过或 `dev_eligible=true`；不得进行代码、迁移、部署或真实外部接入 |
| G3 是否通过 | `是：2026-10-22 正式评审通过；不等于 design_frozen、G5 或 dev_eligible=true` |
| `dev_eligible` | `false` |
| RUNTIME | `deferred` |

---

## 8. 变更规则

G3 输入中的界面范围、六泳道/过滤/详情/Inbox 交互、SSE 实时数据流、Companion 降级、三层测试模型、S1-S12/A1-A12 覆盖、安全六域映射、fixture 与环境前置清单、已冻结 PARAM 引用、PARAM-13/PARAM-16 口径、证据层级或 Gate 结论发生变化时，必须同步更新 workbench-web README 与 02-1/02-2/02-3/02-4 子文档、02-全链路集成联调与端到端验收方案、01-设计一致性验证矩阵与质量门禁、04-证据规范与验收物料、原则/详细决策、未决参数台账、D0-D10/G0-G5 冻结追踪、运行时验证与 deferred 登记、Pilot 验证计划、WBS、S/A 用例与交接文件。纯导航修复不得静默改变 Gate 事实；任何 PARAM 从 `candidate/design_blocked` 转为 `frozen` 必须经正式评审并回写权威设计；`deferred` 项不得在未完成真实验证并取得授权前改写为 `passed`。
