# 个人 Agent 工作台：产品设计初版（重构版）

> 文档状态：产品设计初版，尚未进入代码实现。
>
> 产品定位：Agent 核心执行器 + 工具集成 + Workflow 编排 + Task/证据记录。Task 看板只是观察和控制界面。
>
> 当前阶段范围：只实现 Workbench Web。Agent CLI、Lark 机器人 / claude-im 仅作为未来入口，不纳入本阶段原型和验收。

## 1. 产品定位

个人 Agent 工作台不是普通任务管理系统，也不是单纯的聊天页面。本阶段用户从 Workbench Web 发起请求，手动选择本地 Agent 或 Multica。Agent 根据场景加载 rules、prompt、skill 和 workflow，调用本地工具及外部系统完成查询、开发、Review、发布和回写。CLI 和 Lark/claude-im 不在本阶段实现。

```text
Workbench Web
  → 用户手动选择 Agent 或 Multica
  → Agent 场景识别
  → 加载 rules / prompt / skill / workflow
  → 调用工具和外部系统
  → 在 Worktree 或目标环境执行
  → 经过 Review / 审批 / 发布门禁
  → 回写 Task、Session、Transcript 引用、Evidence
```

工作台不重写每个外部工具，而是统一提供上下文、编排、安全边界、过程观察和事实记录。

## 2. 总体架构

```mermaid
flowchart TB
  subgraph Entry[本阶段入口层]
    WEB[Workbench Web]
  end

  subgraph Orchestrator[Agent 编排层]
    ROUTER[场景识别与路由]
    CONTEXT[Task Context]
    RULES[rules / prompt / skills]
    RUN[run-tasks\n场景 Workflow]
    ATOMIC[原子化 Workflow]
  end

  subgraph Execution[执行层]
    MULTICA[Multica\nAgent 执行编排]
    PROVIDER[Agent Provider\nClaude / Codex / AGY]
    SESSION[Agent Session]
    WORKTREE[Worktree]
    APPROVAL[Approval / Gate]
  end

  subgraph Tools[工具集成层]
    SOURCES[lark-cli / apifox-cli\nmeegle-cli / codrive MCP]
    CODE[glab / worktree-task-runner]
    RELEASE[nimbus-release / gate-cr]
    BROWSER[ego-browser]
    TASK[task 管理器]
  end

  subgraph Records[记录与事实层]
    TASKREC[Task]
    TRANSCRIPT[Transcript 引用]
    EVIDENCE[External Fact / Evidence]
    PROGRESS[最新 progress\nrevision]
  end

  WEB --> ROUTER
  ROUTER --> CONTEXT
  CONTEXT --> RULES
  RULES --> RUN
  RUN --> ATOMIC
  ATOMIC --> MULTICA
  MULTICA --> PROVIDER
  PROVIDER --> SESSION
  SESSION --> WORKTREE
  SESSION --> APPROVAL
  ATOMIC --> SOURCES
  ATOMIC --> CODE
  ATOMIC --> RELEASE
  ATOMIC --> BROWSER
  ATOMIC --> TASK
  SESSION --> TRANSCRIPT
  TASK --> TASKREC
  SESSION --> PROGRESS
  RELEASE --> EVIDENCE
  TASKREC --> CONTEXT
```

架构边界：入口负责提交意图，编排层负责选择 Workflow，工具层负责实际外部能力，执行层负责 Agent 和 Worktree，记录层负责 Task、Session、progress 与外部事实。工作台不替代工具本身。

### 2.1 Agent 执行闭环

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户
  participant I as Workbench Web
  participant A as Agent
  participant M as Multica
  participant W as Workflow
  participant T as 本地工具 / MCP
  participant G as Worktree / Git / CI
  participant R as Task / Session / Evidence

  U->>I: 发起查询、需求、Bug 或发布请求
  I->>A: 提交场景和初始上下文
  A->>W: 选择场景 Workflow
  W->>A: 注入 rules / prompt / skills
  A->>M: 提交执行计划和 Task Context
  M->>T: 调用 meegle、Codrive、Lark、Apifox 等工具
  T-->>M: 返回结构化结果或错误
  M->>R: 创建/关联 Task 与 Session
  M->>G: 创建 Worktree、修改代码、运行检查
  G-->>M: 返回 Commit、Review、CI 或发布事实
  M->>R: 回写最新 progress、Transcript 引用、Evidence
  R-->>I: 展示状态、结果和下一步建议
```

## 3. 入口

### Agent CLI（后续阶段，不在本轮范围）

本地终端入口，能使用用户本地认证、代码目录、Git、Worktree、CLI 工具和配置。

### Workbench Web

用于任务看板、Requirement Inbox、Session 观察、过程材料、审批提示和外部事实核对。Web 不执行任意本地命令，通过受控 Agent Companion 传递上下文或唤起终端。

### Lark 机器人 / claude-im（后续阶段，不在本轮范围）

用于字段查询、Bug 提交、需求分析、发布协调和状态查询。敏感操作必须经过明确审批或确认。

## 4. 工具集成

| 工具 | 能力 | 场景 |
| --- | --- | --- |
| `lark-cli` | 读取 Lark 文档、PRD | 需求解析、字段查询 |
| `apifox-cli` | 读取接口定义和请求响应 | API 查询、适配、Bug 定位 |
| `meegle-cli` | 读取 Meegle 需求、Bug、状态 | 需求接入、Bug 修复 |
| `codrive MCP` | 读取 Codrive 需求、Bug | 需求接入、代码协作 |
| `glab` | 仓库、MR、Tag、CI | 开发提交、发布准备 |
| `nimbus-release` | CI、发布审批单、发布事实 | dev/test/pre/prod |
| `task` | Task 和过程材料管理 | 任务生命周期 |
| `claude-im` | Lark 对话接入 | 对话入口 |
| `worktree-task-runner` | Worktree 创建、执行、清理 | 隔离开发 |
| `ego-browser` | 浏览器页面访问 | 复现、查询、验收 |
| `gate-cr` | PR / 代码 Review | 质量门禁 |
| `run-tasks` | Workflow 编排入口 | 启动标准流程 |

集成原则：优先调用用户本地已安装、已配置、已认证的工具；应用不复制 Token、Cookie 或完整外部 API；工具不可用或结果不确定时，Agent 必须停止猜测并提示用户；副作用由工具和 Workflow 的权限边界控制。

## 5. Agent 运行模型

Agent 不是单一模型，其能力由以下部分组合决定：

- Multica：负责 Agent 执行编排、子任务分派、工具调用协调、执行上下文传递和结果汇总；
- Provider：Claude Code、Codex、AGY 等底层模型或 CLI 执行器；
- Tools：CLI、MCP 和外部命令；
- Skills：工具使用规则和领域知识；
- Rules：工作区边界、修改范围、分支和发布规范；
- Prompts：场景指令、上下文和输出格式；
- Workflow：步骤、门禁、重试和完成条件；不提供 Task 状态回退机制；
- 本地配置：认证、项目目录、Worktree 映射和工具版本。

每次执行前生成 Task Context：Task ID、项目、外部引用、PRD/API、分支、Worktree、当前状态、上次 progress、待处理问题和本次允许使用的工具。Multica 负责把 Context 分发给具体 Provider 和子 Workflow，并合并结构化结果。上下文必须脱敏，不发送 Token、Cookie、敏感 URL 参数和不必要的绝对路径。

### 5.3 Multica 的职责边界

Multica 是 Agent 执行链路中的编排主体，不等同于某一个模型 Provider，也不替代具体工具。它负责：

- 接收来自 CLI、Web 或 Lark 的 Agent 请求；
- 根据场景选择并启动对应 Workflow；
- 将 Task Context、rules、prompt 和 skills 注入执行链路；
- 按 Workflow 调度 Claude Code、Codex、AGY 等 Provider；
- 调用并协调本地 CLI、MCP 和受控工具；
- 管理子任务、依赖顺序、重试、暂停和失败收敛；
- 汇总工具结果、执行产物和外部事实；
- 将结果回写到 Task、Session、Transcript、progress 和 Evidence。

Multica 不应绕过工具自身权限，不应伪造 CI、Review、审批或发布事实，也不能因为某个 Provider 返回“完成”就直接推进 Task 状态。

## 6. 场景与 Workflow

支持场景：任务管理、需求发布、需求开发、Bug 修复、字段/接口/逻辑查询、代码 Review、CI/发布协调、外部事实查询和对账。

原子化 Workflow 不是一段长 Prompt，每个原子必须定义输入、工具权限、动作、输出、失败语义、副作用和可验证完成条件。典型原子：读取 Lark 文档、解析 Meegle/Codrive、读取 Apifox、创建 Task、创建 Worktree、编码检查、gate-cr Review、创建 MR/Tag、调用 nimbus-release、读取 CI/审批、回写 Evidence。

需求开发流程：

```text
Meegle/Codrive → Lark PRD → Apifox 接口 → Task → Worktree → Spec
→ 编码检查 → gate-cr → MR → dev/test 发布 → 回写事实
```

Bug 修复流程：

```text
Meegle/Codrive Bug → 关联需求/分支 → Task → Worktree
→ ego-browser/lark-cli/apifox-cli 定位 → 修复检查 → Review
→ MR → test/pre/prod → 验证 CI 和发布事实
```

字段或逻辑查询流程：识别项目 → 读取 PRD/API → 检索代码 → 输出字段、接口、数据流和证据引用。

## 7. Task：业务主记录与 Agent 执行上下文

Task 不是执行器，而是业务工作的主记录、Agent 的执行上下文入口，也是状态、过程材料和外部事实的关联索引。一个 Task 只对应一个项目或代码仓库；跨仓库需求必须拆分。

### 7.1 Task 定义

以下各自是一个 Task：一个 Meegle 工作项、一次 Bug 修复、一次发布协调、一个技术债清理事项或一个临时运营需求。`done` 后出现的新 Bug 新建 Task，原 Task 不重新打开，也不要求建立强制父子关联。

### 7.2 三种创建入口

1. **手动创建**：用户填写标题、类型和项目，可补充描述、链接、分支和 Worktree；创建后统一为 `pending`。
2. **Agent 对话创建**：Agent 根据用户描述整理标题、类型、项目和描述草案；用户确认前可修改标题和草案，确认后创建 `pending` Task。项目必须从固定列表选择，描述非必填。
3. **Requirement Inbox 接入**：外部正式需求的标题来自外部工作项，接入前不可修改；用户逐条确认项目和 PRD 后创建 `pending` Task。

### 7.3 字段

必填：标题、类型、项目、创建人、Task ID、状态。类型固定为 `feature`、`bug`、`optimization`、`other`。

可选：描述（非必填）、`meegle`、`codrive`、`prd_link`、分支、Worktree 引用。`meegle`、`codrive`、`prd_link` 必须分开保存，不新增通用 `source` 字段。若 Meegle/Codrive 直接包含正文，接入时在任务目录生成 `prd.md`；若有独立 PRD，只保存 `prd_link`。

系统字段：`progress`、`revision`、`created_at`、`updated_at`、`deleted_at`。不新增 `last_action`、`updated_by`、事件数组或独立 phase 状态机。

### 7.4 固定项目列表

普通用户只能从以下固定项目中选择，不能手动新增项目：

```text
admin_web
admin_market
admin_social
admin_rebate
admin_web3
admin_old_web
```

### 7.5 Task ID、归属与权限

Task ID 固定为 `TASK-[USER]-[NO]`，例如 `TASK-CUMBER-001`。USER 使用稳定 SSO 安全短名，每个用户独立递增，三位补零，逻辑删除后不复用。

创建人是唯一归属概念，不区分 owner 和 assignee。所有人可查看未逻辑删除 Task、修改普通信息，并可发起、继续、重试或停止 Agent/Multica 执行；状态由可验证事实自动变化，不提供任意手动改状态入口。只有创建人可逻辑删除；创建人创建后不可修改。

### 7.6 Progress 与展示

Progress 只能由 Agent 回写，用户不能直接编辑；只保留最新一条摘要，新摘要覆盖旧摘要，完整历史由 Session、Transcript 和过程材料保存。回写必须携带 revision，冲突时拒绝旧写入。

卡片展示 Task ID、标题、创建人、项目、类型、最新 progress、分支/Worktree 提示；状态由泳道表达，不在卡片重复显示。详情首屏展示 Task ID、标题、创建人、项目、当前状态、最新 progress 和下一步建议，并可进入 Session、Transcript、Evidence。

下一步建议由系统根据当前状态和流程事实实时计算，不单独存库、不作为独立状态机、不允许用户编辑。

## 8. 状态、事实与门禁

```text
pending
  → 创建并核验任务分支
  → coding

coding
  → Nimbus dev 发布被受理
  → test

test
  → Nimbus pre 发布被受理
  → pre

pre
  → Nimbus prod 构建被受理
  → done
```

状态推进必须基于明确事实。Agent/Multica Run 完成、按钮点击或审批草稿不能单独证明推进条件。Agent 失败、Review 失败只更新 progress 和过程材料。

外部工具返回无法识别或相互矛盾的状态时进入 `unknown`，先执行 reconcile，不得自动推进；明确无法继续时可进入 `blocked` 并记录原因。`done` 后的新 Bug 创建新 Task，不重新打开原 Task，也不强制建立父子关系。

## 9. Session、Evidence 与安全

每次 Agent 执行产生 Session，记录 Multica 编排实例、Provider、Skill、Workflow、Task Context 摘要、结构化结果、状态、失败原因和 Transcript/本地终端引用。系统不保存完整 Transcript、工具调用明细或详细运行日志；这些内容保留在 Agent/Multica 端。Workbench 通过轮询 Companion 或服务端 Multica 执行摘要观察状态。若一次执行包含多个子任务或 Provider，Session 仍由对应执行编排统一关联和汇总。

Evidence 保存脱敏的 MR、Tag、Commit、CI、Nimbus、审批、Review 和 reconcile 引用及 provenance，不复制外部系统完整页面。生产发布、强制推送、删除远程分支、跨工作区写入和未授信网络变更必须暂停 Session，等待明确批准或外部审批。

## 10. Requirement Inbox

Requirement Inbox 保留为 Agent 的外部需求输入适配器，不是 Task 列表。页面中文名称可使用“候选需求”，英文副标题保留 Requirement Inbox：

```text
Agent 调用 meegle-cli / codrive MCP
  → 查询最近两周需求和 Bug
  → 候选记录
  → 用户确认项目、来源和 PRD
  → task 创建 pending Task
  → 进入场景 Workflow
```

每次重新查询当前范围；同步失败时提示失败且不展示上次候选；不自动创建 Task；未接入候选继续保留；已接入候选进入“已接入”页签并关联已创建 Task；接入时逐条确认项目和 PRD；以来源类型 + 外部工作项唯一 ID 去重；外部已有分支、Commit、CI 或发布进度不改变 Task 初始 `pending` 状态。

应用服务端定时任务不能直接读取用户电脑上的本地 CLI 和认证。最近两周扫描应由本地 Agent Companion 或本地 Agent Workflow 发起；服务端只处理已提交候选、幂等同步和同步状态。

## 11. 对象关系

```text
Scenario Workflow → Atomic Workflow → Skill / Rule / Prompt / Tool Adapter
                  → Agent Session → Task Context / Tool Calls / Transcript / Evidence
Requirement Inbox ──确认接入──> Task ──绑定──> Worktree
Task ──产生──> Session / Progress / Evidence
Session ──调用──> Tool / CLI / MCP
```

## 12. 演进顺序

1. **Workbench Web 基础**：建立 Task Context、Session、执行引用和摘要轮询；本阶段不实现 Agent CLI、Lark/claude-im 入口。
2. **Requirement Inbox 和查询 Workflow**：接入 meegle-cli、codrive MCP、lark-cli、apifox-cli，支持候选去重、手动同步和逐条接入。
3. **Worktree 开发和 Review**：接入 task、worktree-task-runner、gate-cr，记录 Spec、检查、Review、Transcript 和 progress。
4. **发布与事实聚合**：接入 glab、nimbus-release，记录 dev/test/pre/prod、审批和完成门禁。

## 13. 明确不做

- 不在应用内重写 Meegle、Codrive、GitLab、Nimbus、Lark 或 Apifox；
- 不保存外部 Token、Cookie 或本地认证信息；
- 不把全部逻辑塞进一个超长 Prompt；
- 不让 Web 接收任意路径和任意 Shell 命令；
- 不因工具调用成功就假设业务事实成立；
- 不自动把 Requirement Inbox 候选创建成 Task；
- 不让普通按钮绕过 Review、发布或审批门禁。

## 14. 待确认问题

1. 各工具的标准命令、版本和 JSON 输出契约是否固定？
2. codrive MCP 由本地 Agent 直接调用，还是由 Companion 桥接？
3. run-tasks 是否是所有场景 Workflow 的唯一入口？
4. rules、prompt、skill、workflow 的版本是否固定记录在 Session？
5. 哪些工具调用免审批，哪些必须暂停确认？
6. Requirement Inbox 中文名称是否使用“候选需求”？
7. Companion 是否负责最近两周扫描和候选上传？
8. Web 是否只做观察、确认和证据管理，不提供第二套完整 Web Agent 执行器？

## 15. 初版验收标准

- Workbench Web 能让用户手动选择 Agent 或 Multica 并发起、继续、重试和停止执行；
- Agent 能加载对应 rules、prompt、skill、workflow；
- 工具不可用时停止猜测并给出可理解提示；
- 每次执行有 Session、Task Context 和结果摘要；
- 高风险操作需要授权或外部审批；
- Requirement Inbox 接收最近两周候选且不自动建 Task；
- Task ID、权限、状态事实和 progress revision 规则一致；
- Worktree、Review、MR、CI、审批和发布事实可关联回 Task；
- Web 不允许任意路径执行或外传凭据；CLI 和 Lark/claude-im 不纳入本阶段验收。
