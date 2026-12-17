# WBS 全览

> 本页是当前项目 WBS 的导航与结构摘要，不是第二套任务定义或 Gate 规则。WBS 工作包、叶子任务、交付物和验收正文唯一以 [WBS 完全任务拆解与交付字典](./01-WBS完全任务拆解与交付字典.md) 为准；Gate、动态核对、完成关闭和正式状态分别以对应权威文件为准。
>
> 本页的 `status` 是 **WBS 包编排状态**，不属于工作台业务 Task 状态。工作台业务 Task 的默认生命周期 `pending → coding → test → pre → done` 保持原样，继续以业务状态机设计为准；WBS 状态与业务 Task 状态不自动映射或双向写回。

## 1. 当前项目摘要

| 项目 | 当前摘要 |
|---|---|
| 项目 | `admin-workbench` |
| 当前阶段 | 详细设计与文档治理 |
| 当前 WBS 主包 | WBS 0：详细设计与冻结 |
| 当前开发准入 | `dev_eligible=false`；G5 未正式通过 |
| WBS 1-8 | 保持 `PENDING`（WBS 7.1/7.3 标记为 `deferred-future` 移出当前交付分母），硬依赖 G5 `dev_eligible` |
| 真实运行时验证 | 按既有证据规则登记为 `deferred`，不等于通过 |
| 状态权威 | 当前 D/G 状态见 [D0-D10 与 G0-G5 冻结追踪](../08-风险、差距与未决事项/02-D0-D10与G0-G5冻结追踪.md)；WBS 叶子定义见 [WBS 字典](./01-WBS完全任务拆解与交付字典.md) |

> **状态分层说明**：上表“G5 未正式通过”、`WBS 1-8=PENDING` 以及下方 `WBS-D10=PENDING` 均保留为旧导航/定义快照，不覆盖当前权威状态。当前 D/WBS/G5、`design_frozen` 与 `dev_eligible` 状态以 [D0-D10 与 G0-G5 冻结追踪](../08-风险、差距与未决事项/02-D0-D10与G0-G5冻结追踪.md) 和 [G5 评审输入包](../05-质量验证与验收/09-G5基线冻结与开发准入评审输入包.md) 为准。
>
> 全览页中的状态是便于 PM 导航的 WBS 快照。若与正式 Gate、Sign-off、冻结追踪或最新动态核对结果冲突，以正式权威记录为准，并登记状态漂移；不得从文件存在、Agent 自述或业务 Task 状态推断 WBS 已完成。

## 2. WBS 对象结构

每个 WBS 包使用以下最小结构。`id` 是 WBS 标识，不是工作台业务 `TASK-ID`。

```yaml
id: WBS-1.1
title: Task 核心契约与状态机 Schema
status: PENDING # PENDING | RUNNING | VERIFYING | COMPLETED | FAILED
deps: [WBS-D2, WBS-D3, WBS-D4]
executors: [contract_owner]
validators: [architecture_reviewer, qa_reviewer]
context_refs:
  - ../03-项目决策与基线/02-详细技术决策.md
  - ./01-WBS完全任务拆解与交付字典.md
verification_result:
  passed: null
  feedback: []
```

### 2.1 字段定义

| 字段 | 类型 | 说明 | 示例 |
|---|---|---|---|
| `id` | `string` | WBS 包唯一标识，统一使用 `WBS-` 前缀 | `WBS-1.1` |
| `title` | `string` | WBS 包目标名称 | `Task 核心契约与状态机 Schema` |
| `status` | `enum` | WBS 包编排状态：`PENDING`、`RUNNING`、`VERIFYING`、`COMPLETED`、`FAILED` | `VERIFYING` |
| `deps` | `array[string]` | WBS 硬依赖的 ID 列表；只有依赖满足后才可启动 | `["WBS-D4"]` |
| `executors` | `array[string]` | 负责执行该 WBS 包的角色或子 Agent ID 列表 | `["contract_owner"]` |
| `validators` | `array[string]` | 负责独立评审/质检的验证角色或 Agent ID 列表 | `["architecture_reviewer", "qa_reviewer"]` |
| `context_refs` | `array[string]` | 需求、决策、设计、Gate、正文和证据等上下文引用 | `["../03-项目决策与基线/02-详细技术决策.md"]` |
| `verification_result` | `object` | 结构化验证结果；未验证时 `passed: null` | `{ passed: null, feedback: [] }` |
| `verification_result.passed` | `boolean \| null` | 所有适用验证完成且通过为 `true`；明确失败为 `false`；尚未验证为 `null` | `null` |
| `verification_result.feedback` | `array[object]` | 每个验证者的反馈、结论和证据引用 | `[{ validator: "qa_reviewer", passed: true, summary: "..." }]` |

`verification_result.feedback` 中每项至少包含：

```yaml
validator: string
passed: boolean
summary: string
refs: string[] # 可选，指向审查记录或证据
```

### 2.2 WBS 状态边界

```text
PENDING → RUNNING → VERIFYING → COMPLETED
                  └────────────→ FAILED
RUNNING ────────────────────────→ FAILED
FAILED ──(显式 retry，保留失败事实)→ RUNNING
```

- `PENDING`：已纳入 WBS 基线，但尚未满足启动条件或尚未开始。
- `RUNNING`：WBS 包正在执行。
- `VERIFYING`：交付物已形成，等待 validators 独立验证或正式评审。
- `COMPLETED`：交付、依赖、验证和关闭条件均满足；所有适用 validators 都有反馈且全部通过。
- `FAILED`：执行或验证明确失败；必须保留失败原因、反馈和重试事实。
- `deferred-future`：标记为 FUTURE 远期规划任务，移出当前交付分母与 Gate 范围，不计入当前完成率。
- 依赖未满足、正式 Gate 未通过、真实环境尚未执行等条件，不改写业务 Task 状态；通过 `deps`、`context_refs`、证据层级、Gate/差距台账和正文记录说明。
- 不允许从文件存在、Worker 自述、单次命令成功或业务 Task `done` 直接推断 WBS `COMPLETED`。

## 3. WBS 树形目录

> 树节点使用 canonical WBS ID。详细包正文集中在 WBS 字典，WBS 0.1 另有独立评审包；点击节点进入正文，不在本页复制任务目标、验收和风险。

- [WBS-0：详细设计与冻结](./01-WBS完全任务拆解与交付字典.md#三wbs-0d0-d10-详细设计阶段) — `RUNNING`
  - [WBS-D0：范围、用户旅程和验收基线](./01-WBS完全任务拆解与交付字典.md#三wbs-0d0-d10-详细设计阶段) — `COMPLETED`
  - [WBS-0.1：技术架构与架构基线评审](../02-架构与技术设计/08-WBS0.1技术架构与架构基线评审包.md) — `COMPLETED`
  - [WBS-0.2：详细技术方案设计与冻结输入](./01-WBS完全任务拆解与交付字典.md#三wbs-0d0-d10-详细设计阶段) — `COMPLETED`
  - [WBS-0.3：工作区初始化与配置就绪](./01-WBS完全任务拆解与交付字典.md#三wbs-0d0-d10-详细设计阶段) — `PENDING`
  - [WBS-0.4：项目管理控制与交付治理](./01-WBS完全任务拆解与交付字典.md#三wbs-0d0-d10-详细设计阶段) — `RUNNING`
  - [WBS-0.5：WBS 动态核对与变更闭环](./01-WBS完全任务拆解与交付字典.md#三wbs-0d0-d10-详细设计阶段) — `RUNNING`
  - [WBS-D1：身份、权限、凭据和 Companion 绑定](./01-WBS完全任务拆解与交付字典.md#d1身份权限凭据和-companion-绑定) — `COMPLETED`
  - [WBS-D2：领域模型、MySQL、ORM 和迁移](./01-WBS完全任务拆解与交付字典.md#d2领域模型mysqlorm-和迁移) — `COMPLETED`
  - [WBS-D3：状态机、规则、幂等和审计](./01-WBS完全任务拆解与交付字典.md#d3状态机规则幂等和审计) — `COMPLETED`
  - [WBS-D4：Fastify API、SSE、CLI 和事件契约](./01-WBS完全任务拆解与交付字典.md#d4fastify-apissecli-和事件契约) — `COMPLETED`
  - [WBS-D5：Worktree、Companion、Provider、Multica](./01-WBS完全任务拆解与交付字典.md#d5worktreecompanionprovidermultica) — `COMPLETED`
  - [WBS-D6：Vue 3 + Vite Web 详细交互](./01-WBS完全任务拆解与交付字典.md#d6vue-3--vite-web-详细交互) — `COMPLETED`
  - [WBS-D7：Registry、外部适配器、代码同步和 Nimbus](./01-WBS完全任务拆解与交付字典.md#d7registry外部适配器代码同步和-nimbus) — `COMPLETED`
  - [WBS-D8：部署、监控、备份、恢复和安全运维](./01-WBS完全任务拆解与交付字典.md#d8部署监控备份恢复和安全运维) — `COMPLETED`
  - [WBS-D9：测试、异常、恢复矩阵和 UAT](./01-WBS完全任务拆解与交付字典.md#d9测试异常恢复矩阵和-uat) — `COMPLETED`
  - [WBS-D10：跨文档审查、评审和设计冻结](./01-WBS完全任务拆解与交付字典.md#d10g4-后最终跨文档审查评审和设计冻结) — `PENDING`（旧导航快照；当前状态以冻结追踪/G5 输入包为准）

- [WBS-1：共享契约、规则与 Project Registry](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-1.1：Task 核心契约与状态机 Schema](./01-WBS完全任务拆解与交付字典.md#11-task-核心契约与状态机-schema) — `PENDING`
  - [WBS-1.2：Provider/Context Envelope 契约](./01-WBS完全任务拆解与交付字典.md#12-providercontext-envelope-契约) — `PENDING`
  - [WBS-1.3：Release/Nimbus 契约](./01-WBS完全任务拆解与交付字典.md#13-releasenimbus-契约) — `PENDING`
  - [WBS-1.4：规则源本与 Registry 契约](./01-WBS完全任务拆解与交付字典.md#14-规则源本与-registry-契约) — `PENDING`

- [WBS-2：MySQL、ORM、迁移与基础设施](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-2.1：MySQL/Drizzle 物理模型与迁移](./01-WBS完全任务拆解与交付字典.md#21-mysqldrizzle-物理模型与迁移) — `PENDING`
  - [WBS-2.2：本地 Docker Compose 开发沙盒](./01-WBS完全任务拆解与交付字典.md#22-本地-docker-compose-开发沙盒) — `PENDING`
  - [WBS-2.3：生产部署编排和 Nginx 设计落地](./01-WBS完全任务拆解与交付字典.md#23-生产部署编排和-nginx-设计落地) — `PENDING`

- [WBS-3：Fastify API 控制面](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-3.1：身份、平坦权限和凭据管理](./01-WBS完全任务拆解与交付字典.md#31-身份平坦权限和凭据管理) — `PENDING`
  - [WBS-3.2：Task CRUD、软删除、状态机和 Progress](./01-WBS完全任务拆解与交付字典.md#32-task-crud软删除状态机和-progress) — `PENDING`
  - [WBS-3.3：Project Registry 服务](./01-WBS完全任务拆解与交付字典.md#33-project-registry-服务) — `PENDING`
  - [WBS-3.4：Meegle/Codrive 与 Nimbus 适配器](./01-WBS完全任务拆解与交付字典.md#34-meeglecodrive-与-nimbus-适配器) — `PENDING`
  - [WBS-3.5：SSE 事件总线](./01-WBS完全任务拆解与交付字典.md#35-sse-事件总线) — `PENDING`

- [WBS-4：`task` CLI 与 Worktree](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-4.1：CLI 核心、配置和登录](./01-WBS完全任务拆解与交付字典.md#41-cli-核心配置和登录) — `PENDING`
  - [WBS-4.2：Task/Meegle 全量命令](./01-WBS完全任务拆解与交付字典.md#42-taskmeegle-全量命令) — `PENDING`
  - [WBS-4.3：Worktree、分支、Husky 和依赖软链接](./01-WBS完全任务拆解与交付字典.md#43-worktree分支husky-和依赖软链接) — `PENDING`
  - [WBS-4.4：CLI 打包与随 workspace 交付](./01-WBS完全任务拆解与交付字典.md#44-cli-打包与随-workspace-交付) — `PENDING`

- [WBS-5：Companion、Provider 与 Multica](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-5.1：Loopback Companion、CORS 和探活](./01-WBS完全任务拆解与交付字典.md#51-loopback-companioncors-和探活) — `PENDING`
  - [WBS-5.2：Claude/Codex/AGY/Multica Provider 适配](./01-WBS完全任务拆解与交付字典.md#52-claudecodexagymultica-provider-适配) — `PENDING`
  - [WBS-5.3：Worktree 代理和 Progress 回写](./01-WBS完全任务拆解与交付字典.md#53-worktree-代理和-progress-回写) — `PENDING`

- [WBS-6：Vue 3 + Vite Workbench Web](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-6.1：认证感知、全局状态和 Companion 网桥](./01-WBS完全任务拆解与交付字典.md#61-认证感知全局状态和-companion-网桥) — `PENDING`
  - [WBS-6.2：六泳道看板、过滤和 SSE 局刷](./01-WBS完全任务拆解与交付字典.md#62-六泳道看板过滤和-sse-局刷) — `PENDING`
  - [WBS-6.3：Requirement Inbox](./01-WBS完全任务拆解与交付字典.md#63-requirement-inbox) — `PENDING`
  - [WBS-6.4：Task 详情抽屉和五大 Tab](./01-WBS完全任务拆解与交付字典.md#64-task-详情抽屉和五大-tab) — `PENDING`

- [WBS-7：机器人、代码池与同步](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-7.1：飞书长连接、解密和 OpenID 映射](./01-WBS完全任务拆解与交付字典.md#71-飞书长连接解密和-openid-映射future) — `deferred-future`
  - [WBS-7.2：Project Registry 代码池查询](./01-WBS完全任务拆解与交付字典.md#72-project-registry-代码池查询) — `PENDING`
  - [WBS-7.3：卡片渲染、状态回调和错误回执](./01-WBS完全任务拆解与交付字典.md#73-卡片渲染状态回调和错误回执future) — `deferred-future`
  - [WBS-7.4：10 分钟代码同步和 systemd timer](./01-WBS完全任务拆解与交付字典.md#74-10-分钟代码同步和-systemd-timer) — `PENDING`

- [WBS-8：集成、UAT、部署验证和批准后真实部署](./01-WBS完全任务拆解与交付字典.md#四wbs-1-8-叶子任务字典) — `PENDING`
  - [WBS-8.1：静态契约、类型和规则检查](./01-WBS完全任务拆解与交付字典.md#81-静态契约类型和规则检查) — `PENDING`
  - [WBS-8.2：本地 Docker 多服务集成联调](./01-WBS完全任务拆解与交付字典.md#82-本地-docker-多服务集成联调) — `PENDING`
  - [WBS-8.3：全生命周期 UAT/E2E](./01-WBS完全任务拆解与交付字典.md#83-全生命周期-uate2e) — `PENDING`
  - [WBS-8.4：部署设计验证与批准后的真实部署执行](./01-WBS完全任务拆解与交付字典.md#84-部署设计验证与批准后的真实部署执行) — `PENDING`

- [WBS-9：完成度确认、交付关闭与运营移交](./01-WBS完全任务拆解与交付字典.md#wbs-9完成度确认交付关闭与运营移交) — `PENDING`
  - [WBS-9.1：叶子任务完成度审计](./01-WBS完全任务拆解与交付字典.md#91-叶子任务完成度审计) — `PENDING`
  - [WBS-9.2：分层 100% 完成率计算](./01-WBS完全任务拆解与交付字典.md#92-分层-100-完成率计算) — `PENDING`
  - [WBS-9.3：最终 Gate 与交付签署](./01-WBS完全任务拆解与交付字典.md#93-最终-gate-与交付签署) — `PENDING`
  - [WBS-9.4：运营移交与知识转移](./01-WBS完全任务拆解与交付字典.md#94-运营移交与知识转移) — `PENDING`
  - [WBS-9.5：项目关闭与归档](./01-WBS完全任务拆解与交付字典.md#95-项目关闭与归档) — `PENDING`

## 4. 关联权威文档

- [WBS 完全任务拆解与交付字典](./01-WBS完全任务拆解与交付字典.md)：唯一 WBS 包、叶子任务、交付物和验收定义。
- [交付映射与 Gate 计划](./03-交付映射与Gate计划.md)：WBS、Gate、交付物与证据路径映射。
- [WBS 基线与动态核对机制](./04-WBS基线与动态核对机制.md)：基线快照、状态核对、差异升级和变更回写。
- [完成度与交付关闭标准](./05-完成度与交付关闭标准.md)：五维完成度和 WBS 9 关闭条件。
- [D0-D10 与 G0-G5 冻结追踪](../08-风险、差距与未决事项/02-D0-D10与G0-G5冻结追踪.md)：当前 D 包和 Gate 状态。
- [生命周期与 WBS 差距台账](../08-风险、差距与未决事项/01-生命周期与WBS差距台账.md)：阻塞、证据缺口和未决差距。

## 5. 变更规则

全览页新增节点、链接或结构字段时，必须先更新 WBS 字典或对应权威正文，再同步本页；不得只改导航页制造新任务、依赖、验收或完成事实。WBS 包状态变更必须保留验证反馈和上下文引用，并按既有 Gate、动态核对和交付关闭规则回写。
