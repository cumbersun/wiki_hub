# WBS-0.2 子链 D：Web 与用户交互详细方案

> **任务类型**：WBS-0.2 详细技术方案包（子链 D：Web 与用户交互）
> **任务标识**：`WBS-0.2-D-2026-10-24-001`
> **证据层级**：`DOC`
> **项目**：`admin-workbench` / 个人 Agent 工作台
>
> 本分册组织 D4 API/SSE 契约、D5 Provider/Companion 执行边界、D6 Web 交互设计和 D9 E2E/异常证据要求，作为 D10 跨文档审查输入。本文不是代码、构建配置、DDL、迁移、部署物、真实浏览器/API/外部系统运行记录、正式 Gate、Sign-off、`design_frozen` 或 `dev_eligible` 记录。当前 G5 仍受正式评审约束，真实运行证据保持 `deferred`。

## 1. 目的、范围与不可越界边界

### 1.1 目的

本分册定义 Web 看板从认证进入、读取服务端事实、展示 Task/候选/执行信息，到提交受用户确认的受控动作的交互协议：

```text
浏览器
  → Session Cookie 认证的 /api/v1 REST/SSE
  → API 契约、创建人、Project Registry、状态、revision 和幂等校验
  → 服务端事实/受控 Companion 能力
  → Web 视图、Pinia Store、URL 状态和降级提示
```

目标是：

1. 让页面只消费已认证、已校验、可追溯的服务端事实；
2. 让组件、Store、Composable 和 API client 的职责清晰分离；
3. 让 Task 状态、Session/Provider 执行状态、Worktree 状态和外部候选状态不互相冒充；
4. 让 SSE 断线、revision 冲突、契约漂移、Companion 不可用和外部失败都可见、可恢复且不伪造成功；
5. 将 D6 的 Web 交互映射到 D4/D5/D9、REQ-D0、WBS 和 S/A 场景，同时保持 DOC 与 SANDBOX/RUNTIME 证据边界。

### 1.2 当前范围

- Vue 3 + Vite + TypeScript + Pinia + Vue Router 的 Web 工程组织；
- Session Cookie 登录上下文、路由守卫、CSRF/Origin 失败呈现；
- 六泳道 Task 看板、卡片、详情抽屉和 URL 同步过滤；
- 软删除 Task 的默认隐藏、显式查看和资源保留语义；
- Requirement Inbox 候选查询、去重、用户确认和 Task 创建；
- Session、Provider、Worktree 和 Companion 的受控请求与事实展示；
- SSE Cookie 认证、`Last-Event-ID`、revision 合并、重连和全量补偿；
- 契约解析、错误状态、离线/降级状态、无障碍和性能要求；
- 安全、隐私、材料、路径和过程日志边界；
- S1-S12/A1-A12、REQ-D0-001/002/003/004/006/007/009/010/012 的 DOC 级追溯；
- 与 WBS-0.2 A/B/C/E 分册的接口边界和变更影响规则。

### 1.3 明确不包含

本分册不：

- 创建或修改前端源码、构建配置、依赖、数据库、迁移、部署或真实外部连接；
- 允许 Web 直接执行本地 Shell、Git、Provider CLI、文件读写、代码同步或任意命令；
- 允许 Web 读取、保存、转发或拼接 CLI Bearer Token；
- 允许 SSE 使用 query-token；
- 提供当前在线 Agent 对话、完整 Transcript、Web stop/cancel 或后台自动终止能力；
- 让候选需求自动创建 Task，或让 Agent/Provider/Companion 完成事实自动推进 Task；
- 建设 RBAC、assignee 模型、飞书/机器人、OpenID 映射、机器人代码查询或当前回调能力；
- 将 `PARAM-12`、`PARAM-13`、`PARAM-16` 的 `deferred/FUTURE` 语义改写为当前能力；
- 修改 D/G/WBS/PARAM/Gate/Sign-off/freeze tracking 或 `dev_eligible` 正式状态。

## 2. 权威输入、状态与引用约定

### 2.1 权威输入

| 输入 | 本分册使用内容 | 边界 |
|---|---|---|
| [D0 范围与验收基线](../../01-项目需求与用户旅程/04-D0范围与验收基线.md) | REQ-D0-001/002/003/004/006/007/009/010/012、S1-S12、A1-A12、CURRENT/FUTURE/REMOVED | 需求和场景唯一回链来源 |
| [WBS 完全任务拆解与交付字典](../../04-交付计划与WBS/01-WBS完全任务拆解与交付字典.md) | WBS-0.2、D6、D9、WBS 6.1-6.4 和 8/9 验收边界 | 定义交付目标，不在本文回写状态 |
| [01-数据与契约核心详细方案](./01-数据与契约核心详细方案.md) | MySQL 唯一事实源、REST/DTO/Zod、Cookie/Bearer、SSE、revision、错误包络 | D 只消费其 API/事件输入，不另造 schema |
| [02-执行面与外部适配详细方案](./02-执行面与外部适配详细方案.md) | Provider、Companion、Worktree、Registry、外部事实和失败反馈 | Web 不直接执行本地或外部操作 |
| [03-状态规则与运行编排详细方案](./03-状态规则与运行编排详细方案.md) | Task 状态机、progress-only、门禁、幂等、陈旧事实和补偿 | 页面状态不替代服务端状态规则 |
| [Web 前端工程架构与实时数据流](../02-workbench-web-看板/02-1-Web前端工程架构与实时数据流.md) | Vue 3 工程分层、Axios、SSE Composable、Cookie 认证和降级 | D6 交互输入 |
| [六泳道看板与多维过滤系统](../02-workbench-web-看板/02-2-六泳道看板与多维过滤系统.md) | 泳道、卡片、URL 过滤、删除可见性、性能 | 看板交互唯一细节输入 |
| [Task 详情抽屉五大 Tab 规范](../02-workbench-web-看板/02-3-Task详情抽屉五大Tab规范.md) | 详情、Session/Worktree、五大 Tab、FUTURE 边界 | 详情交互输入 |
| [Requirement Inbox 候选需求流](../02-workbench-web-看板/02-4-Requirement-Inbox候选需求流.md) | 候选查询、去重、逐条确认和失败行为 | 候选流唯一细节输入 |
| [全链路集成联调与端到端验收方案](../../05-质量验证与验收/02-全链路集成联调与端到端验收方案.md) | DOC/SANDBOX/RUNTIME、S/A 证据字段和 deferred | 验收方案唯一编号来源 |
| [G3 Web 测试与安全评审输入包](../../05-质量验证与验收/07-G3Web测试与安全评审输入包.md) | Web 安全边界、排除项、D6/D9 评审结论 | Web 安全回链 |
| [决策登记簿](../../03-项目决策与基线/00-决策登记簿.md) | MySQL-only、Web/SSE、无 RBAC、Registry、候选确认、Agent/飞书边界 | 决策索引，正文仍回链原文 |

### 2.2 当前状态和证据口径

- 本文是 `DOC` 设计组织和追溯材料，不是实现或运行成功证明。
- D6/D9 的设计输入和既有评审结论以权威冻结追踪、质量矩阵和输入包为准；本文不重复关闭 D 包。
- G5、`dev_eligible`、`design_frozen`、D10、WBS-0.2 和正式 Sign-off 不在本文变更；实现、真实浏览器、真实 API、Companion、Provider、MySQL、Git/Worktree、外部候选、Nimbus 和云环境证据保持 `deferred`，直到按正式流程执行。
- 来源中的 `pending`、`candidate`、`未冻结` 等历史/未决语义必须保留。本文只引用并标注其状态，不把候选或未决内容写成冻结实现默认。
- 真实证据需要在执行前登记环境、输入、预期、失败处理、责任人、复核人和证据位置；静态文档、Mock 或 Agent 自述不能替代 RUNTIME。

## 3. Web 工程边界与数据流

### 3.1 目录职责

```text
workbench-web/src/
├── api/          # API client、请求函数、错误归一化、契约 safeParse
├── assets/       # 静态资源
├── components/   # 无业务持久化的可复用视图组件
├── composables/  # SSE、过滤、权限提示、生命周期和交互组合逻辑
├── layout/       # 登录后壳、导航、全局状态提示、错误边界
├── views/        # 看板、Inbox、登录和详情入口页面
├── stores/       # Pinia 事实缓存、revision 合并、加载/错误状态
└── types/        # 从共享契约导出的视图辅助类型，不复制领域 DTO
```

职责规则：

1. API 层负责传输、认证凭据、响应解包和契约验证，不直接操作组件状态；
2. Store 负责已获取事实、加载状态、错误状态、revision 合并和刷新；不创建第二套 Task 状态机；
3. Composable 负责生命周期和交互编排，例如 SSE 订阅、URL 过滤同步和重连；不绕过 API 层写事实；
4. Component 只渲染 props/Store 事实并发出用户意图，不读取 Cookie、Token、本地文件或 Provider 配置；
5. View 负责页面组合、空态、错误态和用户确认流程，不直接执行 Shell/Git/Provider；
6. 所有网络入站数据使用共享契约的 `.safeParse(data)`；失败显示“契约版本不兼容”或脱敏错误，不让未捕获异常导致白屏。

### 3.2 API client 和身份上下文

基础配置使用 `/api/v1` 和 `withCredentials=true` 的 Session Cookie 请求。示意语义如下，不构成实现代码授权：

```text
REST:  /api/v1/* + protected Session Cookie
SSE:   /api/v1/events/tasks + protected Session Cookie
CLI:   Authorization: Bearer <token>，仅 CLI 使用
Web:   不读取 localStorage/sessionStorage 中的 CLI 凭据，不设置 Bearer header
```

- Web 不读取、展示、复制或持久化 CLI Bearer Token；不接受页面输入的 Token 代替 Session 登录。
- Web 请求不同时携带 Cookie 和 Bearer；认证协商、用户不匹配或凭据缺失时在业务动作前短路。
- `401` 使当前请求停止并进入登录/Session 恢复提示；不使用旧缓存继续写入。
- unsafe method（创建、更新、删除、状态操作、Session/Worktree 操作）需配合 CSRF 和受控 Origin/CORS 校验。
- CSRF、Origin 或 Companion binding 失败为 `403`，不自动重放；用户可在明确提示后重新发起合法动作。
- Cookie 属性、Session 生命周期和 CSRF 细节以 D1/D4 既有权威方案为准；未执行浏览器验证仍保持 `RUNTIME deferred`。

### 3.3 路由与页面状态

路由至少区分：

- 未认证：登录、注册和认证失败提示；不挂载受保护 Task 数据；
- 已认证：看板、Requirement Inbox、Task 详情抽屉和可用的受控管理入口；
- Session 过期：清理页面临时编辑态，提示重新登录，不能把旧表单重放为成功；
- Companion 不可用：保持看板、Task 创建/编辑/筛选、候选历史显示和详情查看可用，依赖本地执行的按钮置为不可用并说明原因；
- 契约不兼容：保留页面壳和导航，隔离受影响数据区域，提供刷新/重新获取入口，不出现整页白屏。

路由守卫只判断认证上下文和页面访问前置，不承担 RBAC。当前不建设角色或项目 ACL；资源创建人和服务端业务规则决定可操作性。

## 4. Task 看板和过滤

### 4.1 六泳道

看板固定呈现以下六个业务泳道：

```text
pending → coding → test → pre → done
blocked（独立阻塞泳道，恢复目标由服务端事实决定）
```

- 泳道顺序和状态标签来自共享契约/服务端枚举；页面不得以 Provider、Session 或外部 Issue 状态改写泳道。
- 页面可展示向前跳步、blocked 原因、`blockedFrom`（若 API 契约提供）和 revision，但不自行判定可用迁移。
- `pre → done` 的生产 CI `SUCCESS` 由服务端核验；页面只能显示核验结果或待核验/失败，不接受客户端布尔值作为成功证据。
- Agent/Provider/Companion `completed`、Worktree cleaned、外部 Issue done、MR/Tag/审批和用户口述不自动移动 Task。

### 4.2 Task 卡片

卡片最小显示：Task ID、标题、项目、创建人/可见的创建信息、当前状态、更新时间、revision 相关冲突提示、阻塞原因摘要和必要外部关联。卡片不得显示或猜测 `assignee`，不得暴露 Worktree 物理绝对路径、凭据、完整 Transcript 或原始工具日志。

- 默认只显示未软删除 Task；删除事实不因缓存刷新而丢失。
- `include_deleted=true` 时以明显的 deleted 标记展示软删除 Task；删除 Task 不可创建新 Session/Worktree，不可由直接用户动作写 progress，但既有 Session/Worktree 仍可查询并按受控路径清理。
- 卡片按钮必须由服务端返回的资源条件、当前用户创建人关系和执行能力决定；按钮不可用时显示原因，不隐藏关键失败事实。
- Task 详情打开不触发本地文件读取或 Provider 执行，仅调用受保护 API 读取服务端事实。

### 4.3 URL 同步过滤

过滤条件写入 URL，至少包括：

| 参数 | 语义 |
|---|---|
| `project` | Project Registry 项目标识；不接受自由文本项目作为事实 |
| `creator_id` | 创建人过滤 |
| `only_me` | 当前登录用户创建的 Task 快捷过滤 |
| `status` | 一个或多个规范 Task 状态 |
| `include_deleted` | 显式查看软删除 Task |
| `search` | Task ID、标题或外部引用搜索 |

规则：

1. 首次进入从 URL 解析并经 schema 归一化；非法参数回退为安全空值并提示，而非拼接任意查询；
2. 用户改动过滤器时更新 URL，不把页面私有状态当作唯一可恢复来源；
3. 搜索使用 200ms debounce；取消上一次请求或按请求序列丢弃过期响应；
4. 过滤、软删除、SSE 更新采用增量更新，避免无必要整页重渲染；
5. 发生事件丢失、未知事件窗口、低于本地 revision 或契约不兼容时，执行全量 `GET /api/v1/tasks` 补偿；
6. 过滤条件只影响展示查询，不绕过服务端权限、删除和项目 Registry 校验。

### 4.4 空态、加载态和降级态

- 初次加载：显示可访问范围内的加载骨架和当前过滤条件；
- 空结果：区分“无匹配 Task”“无已登记项目”“候选查询无结果”和“查询失败”；
- 离线/网络失败：保留最后一次已核验快照并明显标注陈旧，不允许基于陈旧快照提交危险写动作；
- SSE 断线：显示实时同步已暂停，自动重连；重连失败或缓冲不可用时进行全量 GET；
- Companion 不可用：仅禁用执行依赖动作，不禁用核心看板和普通 Task 管理；
- `409`：显示当前事实已变化，要求重新加载后由用户决定是否重试，不自动覆盖；
- `422`：说明资源状态、脏 Worktree、已删除、不可恢复或契约条件不满足；
- `429`：提示稍后重试，保留用户输入但不自动高频重放。

## 5. Requirement Inbox 候选需求流

### 5.1 查询和展示

候选需求由受控 Companion/适配器查询 Meegle CLI 或 Codrive MCP；Web 只请求服务端候选接口并渲染外部 DTO。Web 不执行 CLI、MCP、Shell、文件读取或外部网络调用。

候选卡至少显示：来源、非敏感 external ID、标题/摘要、项目匹配、更新时间、关联状态和查询时间。不得把外部状态直接映射为 Task 状态，也不得把旧缓存伪装成当前查询成功。

- 去重键为 `(source, external_id)`；重复候选合并为一个可核对条目；
- 非法 DTO、权限失败、超时、空结果、外部不可用和陈旧结果分别提示；
- 查询失败不标记候选已关联，不自动重试创建动作；
- 飞书/机器人不参与当前候选查询、确认或回执。

### 5.2 用户确认后创建 Task

创建顺序固定为：

```text
用户选择候选
  → 选择“确认后创建”
  → 审阅/编辑标题
  → 从 Project Registry 选择项目
  → 审阅外部关联
  → 明确确认创建
  → POST /api/v1/tasks
  → 服务端创建 status=pending Task
  → 外部关联成功写入后才标记候选 associated
```

约束：

1. 候选展示、Agent 建议或页面加载都不创建 Task；
2. 项目只能从 Project Registry 选择，不接受自由文本项目作为正式身份；
3. 用户取消、返回或确认失败不得创建 Task；
4. 创建请求必须使用服务端生成 ID、当前认证用户作为 creator、幂等边界和统一 DTO；
5. Task 创建失败时不标记候选已关联；若外部关联已发生但本地回写失败，页面显示“待核对/关联失败”而不报告成功；
6. 创建成功后 Task 初始为 `pending`，由服务端发布带 revision 的事实；
7. 任何 Provider/Agent 完成或候选外部完成状态都不改变 Task 状态。

## 6. Task 详情抽屉与受控动作

详情抽屉固定包含五个 Tab：

1. **Overview**：标题、项目、创建人、Task 状态、revision、删除/阻塞事实、外部关联摘要；
2. **Agent Execution**：Session、Provider、执行状态、脱敏摘要、失败类别和能力可用性；
3. **Worktree**：逻辑 `worktree_ref`、分支/commit 引用、active/cleaned/失败事实，不展示物理绝对路径；
4. **Release**：生产 CI 核验、构建引用、pre/done 门禁事实和未核验原因；
5. **Materials**：Spec/API 链接、过程摘要、可追溯材料索引和安全过滤后的外部引用。

### 6.1 Session/Worktree 操作

Web 只能发起受保护 API 请求，服务端按以下顺序校验：

- Task 存在、未删除且当前用户满足创建人规则；
- Project Registry 项目和 active Worktree 事实可核验；
- Session 创建必须明确选择 Provider、携带幂等键，且使用脱敏 Context Envelope；
- Session restore 必须使用原 Provider 和原外部引用；
- 相同幂等键/相同指纹返回已有事实，不创建第二个 Session；不同指纹返回 `409`；
- Provider 不可用不得自动换 Provider；用户若选择另一 Provider，必须明确创建新的 Session；
- 删除 Task 不允许新建/恢复 Session 或 Worktree，但既有资源仍可查询和单独清理；
- 清理动作需创建人、资源状态、脏改动/活动 Session 和二次确认门禁；失败不得展示为 cleaned。

页面在请求处理中显示不可重复提交状态；请求成功只更新返回的 Session/Worktree 事实，不自行改变 Task 主状态。

### 6.2 FUTURE 能力显式边界

当前详情抽屉不提供：

- 在线 Agent 对话窗口；
- Web stop/cancel Session 控件；
- 完整 Agent Transcript、原始工具调用明细或实时终止进程入口；
- 飞书机器人确认、OpenID 映射、机器人代码查询。

内部 Provider 超时、进程回收和 cleanup 是执行域事实，不等于 Web 用户停止能力。页面可展示 unavailable/failed/unknown 和恢复建议，但不能声称已终止或自动修复。

## 7. SSE 实时数据流

### 7.1 连接和事件

SSE 端点使用受保护 Session Cookie，禁止在 URL query 中放置 Token。客户端 Composable 负责挂载、监听、重连和卸载：

- 使用事件 `id`、`event`、经契约验证的 `data` 和 `schema_version`；
- Task 变化事件必须包含 Task ID 和新 `revision`；
- `Last-Event-ID` 只用于服务端事件回放，不承载认证；
- keep-alive 和连接错误只影响同步通道，不改变业务事实；
- 事件 payload 不含 Token、Cookie、Secret、私钥、完整 Transcript、任意绝对路径或未过滤外部原文。

### 7.2 Store 合并和补偿

事件消费步骤：

```text
收到事件
  → safeParse(schema)
  → 校验 schema_version / id / Task ID / revision
  → 与 Store 当前 revision 比较
  → 新 revision 才 patch；低 revision 丢弃并记录陈旧提示
  → 事件未知、丢失、回放失败或解析失败时 GET 全量补偿
```

- `task_created`：按当前 URL 过滤放入或刷新对应 Task；
- `task_updated`：只 patch 返回的高 revision 字段；
- `session_updated`/`worktree_updated`/`release_updated`：更新详情依赖的事实或触发受控重取，不把执行状态映射为 Task 状态；
- 删除事件：更新 deleted 标记并按 `include_deleted` 决定可见性；
- 事件 revision 小于 Store 版本时丢弃，不能倒灌旧事实；
- 断线超过 2 分钟、`Last-Event-ID` 超出服务端 bounded buffer、schema 不兼容或无法确定事件连续性时，必须全量 GET；
- 全量补偿完成前显示同步恢复中；补偿失败保留陈旧/离线状态，不自动写入或推进 Task。

## 8. 契约、错误与恢复交互

### 8.1 统一错误处理

API 使用统一 `code/data/message` envelope。Web 仅消费稳定错误类别和脱敏消息，不能展示内部堆栈、用户存在性、凭据、Token、Cookie、数据库连接串、外部秘密或本机路径。

| HTTP | 典型语义 | Web 行为 |
|---:|---|---|
| `401` | Session 缺失/过期、用户禁用、Token/认证上下文失败 | 停止当前动作，进入重新登录/Session 恢复提示 |
| `403` | CSRF、Origin、权限、Companion binding、协议/挑战失败 | 不自动重放，提示校验失败和可操作下一步 |
| `404` | 资源不存在或当前上下文不可见 | 刷新资源范围，避免泄露资源存在性 |
| `409` | revision、幂等、状态、并发或终态冲突 | 重新读取，展示差异，由用户决定重试 |
| `422` | DTO、状态、脏 Worktree、Registry、路径或清理条件无效 | 保留表单输入，指出需修复的条件 |
| `429` | 限流 | 显示稍后重试，不高频自动重放 |
| `502/503/504` | Provider、Companion、Registry、外部 API、Nimbus 或网络不可用/超时 | 标记依赖不可用，核心只读能力继续可用 |

错误恢复不得改变服务端事实：

- 不以本地缓存覆盖高 revision；
- 不以用户自报、Agent 自述或页面乐观状态代替服务端成功；
- 不用旧 CI SUCCESS、旧候选、旧 Session 或旧同步结果放行当前动作；
- 重试必须带原资源、原 Provider/来源和明确幂等边界；首次失败保留可追溯记录。

### 8.2 契约漂移和 safeParse

响应或 SSE 事件通过 `.safeParse` 失败时：

1. 停止将该 payload 写入 Store；
2. 显示“契约版本不兼容”或对应脱敏错误；
3. 记录 schema version、请求/事件引用和失败类别，不记录原始秘密或完整响应；
4. 尝试一次受控全量 GET（仅在契约版本允许时）；
5. 仍失败则隔离该区域并保持页面壳可用；不得白屏、自动猜字段或继续写动作。

## 9. 无障碍、性能和隐私边界

### 9.1 无障碍

- 泳道、卡片、Tab、抽屉、过滤器、错误提示和确认对话框具有语义化标签、键盘可达顺序和焦点回收；
- 状态颜色必须配合文本/图标，不能只靠颜色表达；
- SSE、网络错误、冲突和成功提示使用可访问的 live region，避免重复播报；
- 删除、创建 Task、创建 Session、清理 Worktree 等不可逆或影响资源动作必须明确说明影响并要求用户确认；
- Loading/disabled 状态不能让键盘用户失去当前上下文；
- 屏幕阅读器可区分正常 Task、软删除 Task、阻塞原因、陈旧数据和 Companion 不可用。

### 9.2 性能

- 单卡 DOM 节点目标不超过 15；
- 单泳道超过 50 个 Task 时使用虚拟滚动或等效窗口化；
- 搜索 200ms debounce，取消或淘汰过期请求；
- SSE 和过滤变化采用增量 patch，不重复拉取无关详情；
- 大型 Materials/过程摘要分页或按需加载；
- Store 仅保留必要的脱敏事实和 revision，不缓存完整外部响应、Transcript 或工具日志；
- 性能测试属于 SANDBOX/RUNTIME 计划，本文只定义设计约束，未执行的真实指标保持 `deferred`。

### 9.3 数据、秘密和路径

禁止进入 Web 状态、Context Envelope、材料、遥测、URL、日志和错误提示：

- Access/Bearer Token、API Key、Cookie、Session 原文、私钥、密码、Git/Provider 凭据；
- 任意 Shell、未校验命令、绝对本机路径和 `..` 穿越路径；
- 完整 Agent Transcript、原始工具调用、未脱敏环境变量、数据库连接串和完整外部响应；
- 可推断其他用户秘密、内部服务地址或不可控外部原文的材料。

Worktree 只显示逻辑引用、项目、分支和 commit 等最小非敏感事实；Project Registry 是项目身份、仓库、分支基线和代码池引用的唯一来源。Web 不直接访问文件系统。

## 10. 成功、失败、边界、降级与恢复矩阵

| 交互域 | 成功断言 | 失败/边界断言 | 降级与恢复 | 当前证据 |
|---|---|---|---|---|
| 登录/Session | 认证请求返回受保护 Web Session，页面进入已认证壳 | 401、Cookie/Bearer 混用、CSRF/Origin 失败不进入业务写操作 | 重新登录；不使用 CLI Token | DOC；浏览器 RUNTIME deferred |
| Task 看板 | 服务端 Task DTO 校验通过，六泳道和 revision 正确展示 | 契约失败、过滤非法、软删除越权不写 Store | 隔离区域、全量 GET、保留陈旧提示 | DOC；SANDBOX deferred |
| Task 创建 | 用户明确确认、Registry 项目合法，服务端创建 `pending` Task | 取消、重复、非法项目、持久化失败不创建成功 | 按幂等/错误提示重试；候选不标关联 | DOC；API/MySQL deferred |
| URL 过滤 | project/creator/status/include_deleted/search 可恢复并影响查询 | 任意查询、旧响应覆盖新响应、自由文本项目事实 | 归一化安全空值，重取 | DOC；浏览器 deferred |
| Candidate Inbox | 外部 DTO 合法、按 `(source,external_id)` 去重、用户确认后创建 | 外部失败、重复、非法 DTO 不自动建 Task | 展示失败/陈旧；恢复后重新查询 | DOC；外部 API deferred |
| Details | 五 Tab 展示服务端脱敏事实 | 不泄露路径、Transcript、凭据；删除 Task 禁止新建资源 | 既有资源仍可查询/清理 | DOC；Provider/Git deferred |
| Session/Provider | Task+active Worktree+用户选择 Provider+幂等校验通过 | 不可用 Provider、不同指纹、删除 Task、改 Provider 恢复均拒绝 | 同 Provider 明确重试或新建 Session | DOC；Companion/Provider deferred |
| SSE | Cookie 认证、事件 schema/revision 正确，Store 高版本优先 | query-token、断线、回放缺失、safeParse 失败 | 重连或全量 GET；不自动写业务状态 | DOC；SSE RUNTIME deferred |
| Revision/409 | 页面重新读取后由用户决定是否重试 | 不自动覆盖、低 revision 不倒灌 | 显示差异和当前事实 | DOC；SANDBOX deferred |
| Soft delete | 默认隐藏，显式 include_deleted 明确标记 | 删除 Task 不可直接 progress/新建资源 | 查询/清理既有资源 | DOC；API/DB deferred |
| Companion 降级 | 看板、Task 基础管理、筛选、候选显示、详情仍可用 | 执行依赖动作不伪造可用 | 禁用执行按钮并提示稍后重试 | DOC；Companion deferred |
| Release | 显示服务端生产 CI 核验事实 | 运行中、失败、非生产、旧缓存不放行 done | 保持原状态，重新核验 | DOC；Nimbus RUNTIME deferred |
| 错误/离线 | 错误类别、影响和下一步脱敏可读 | 不泄露 Secret/路径/堆栈，不用旧缓存写入 | 陈旧只读、重连、用户重试 | DOC；运行指标 deferred |

## 11. S1-S12/A1-A12 与证据分层

### 11.1 场景责任映射

| 场景 | Web 责任 | 关键边界 | 证据状态 |
|---|---|---|---|
| S1 | 登录、Session、Companion 不可用提示和核心能力降级 | Cookie-only、无 CLI Token、无 RBAC/飞书当前能力 | DOC；认证/Companion RUNTIME deferred |
| S2 | Task 创建确认、pending 卡片和 SSE 更新 | Registry、幂等、revision、断线补偿 | DOC；MySQL/SSE deferred |
| S3 | Inbox 查询、去重、逐条确认、取消不创建 | 不自动建 Task、失败不标关联 | DOC；Meegle/Codrive deferred |
| S4 | Worktree 状态与创建/清理确认展示 | 不展示物理路径，一 Task 一 Worktree | DOC；Git deferred |
| S5 | Session 创建/恢复、Provider 选择和错误 | 原 Provider 恢复、不自动切换 | DOC；Provider deferred |
| S6 | progress 摘要、revision 冲突和 SSE 更新 | progress-only 不推进 Task | DOC；CLI/DB/SSE deferred |
| S7 | 状态动作确认、blocked/门禁反馈 | 普通回退和客户端自判 done 均拒绝 | DOC；规则运行 deferred |
| S8 | Release Tab 展示生产 CI 核验结果 | 只有服务端核验 prod `SUCCESS` 才可放行 | DOC；Nimbus deferred |
| S9 | 软删除可见性、既有资源查询/清理提示 | 删除不自动停 Session/清理 Worktree | DOC；API/DB deferred |
| S10 | Worktree cleanup 结果、脏改动和失败呈现 | cleanup 失败不显示 cleaned | DOC；Git deferred |
| S11 | Registry/代码同步状态和 stale 提示 | 查询只读，不触发 fetch | DOC；云主机同步 deferred |
| S12 | 外部失败、重试、恢复、回滚提示 | 不伪造成功，不以旧事实放行 | DOC；真实外部 deferred |

| 异常 | Web 防护/呈现 |
|---|---|
| A1 契约漂移 | safeParse 失败隔离、版本提示、全量补偿，不白屏 |
| A2 权限/软删除 | 401/403/404/422 短路，删除资源新建门禁 |
| A3 Token/Shell/路径 | 不进 URL、状态、材料、日志；不提供任意命令/绝对路径 |
| A4 CSRF/CORS/Origin/binding | 403、不自动重放、显示脱敏原因 |
| A5 revision/幂等并发 | 409、重新读取、用户决定重试 |
| A6 迁移失败 | Web 不执行迁移；展示服务端不可用/维护事实 |
| A7 CI/同步外部失败 | stale/unverified/failed 明示，阻断依赖动作 |
| A8 SSE 断线/补偿 | Last-Event-ID、重连、全量 GET、revision 合并 |
| A9 多 Provider/Session | 显示独立执行事实，不自动切换、不覆盖原 Session |
| A10 Worktree 清理失败 | 保留失败和现场，不显示 cleaned/可重建 |
| A11 备份/恢复 | Web 只显示受控状态和结果，不把受理写成成功 |
| A12 回滚 | 显示失败/恢复事实和下一步，不自称发布成功 |

### 11.2 证据层级

- **DOC**：本文及引用文档的设计覆盖、边界、追溯和错误呈现规则。
- **SANDBOX**：获得正式授权后，以脱敏 fixture/Mock/隔离环境验证 safeParse、Store revision、SSE 补偿、过滤、确认流、错误分支和无障碍/性能约束；不证明真实外部系统成功。
- **RUNTIME**：真实浏览器 Cookie/SSE、API、Companion、Provider、Git/Worktree、MySQL、Meegle/Codrive、Nimbus、云主机和同步环境的物证；当前未执行，保持 `deferred`。
- **deferred**：必须登记方法、环境、输入、预期、失败处理、责任人和证据位置，不能写成通过、冻结或可实施默认。

## 12. RTM 与 WBS 追溯

| 需求 | 本分册章节 | D/WBS | S/A | 证据边界 |
|---|---|---|---|---|
| REQ-D0-001 统一身份、Web/CLI/SSE 凭据隔离 | §3.2、§8.1、§11 | D1/D4/D6；WBS 1.1/3.1/6.1 | S1/S5/S9/S11；A3/A4 | DOC；浏览器/认证 deferred |
| REQ-D0-002 Task 标识、项目、创建人和过程材料 | §4、§6、§8 | D2/D4/D6；WBS 2.1/3.2/4.2/6.2 | S2/S6/S9；A1/A5 | DOC；DB/API deferred |
| REQ-D0-003 Project Registry 唯一来源 | §4.3、§5.2、§6.1 | D2/D7/D6；WBS 1.4/3.3/6.3/7.2 | S2/S3/S4/S11；A2/A7 | DOC；Registry runtime deferred |
| REQ-D0-004 状态单向推进、blocked、revision | §4.1、§4.3、§8.1、§10 | D3/D4/D6；WBS 1.1/3.2/4.2/6.2 | S6/S7/S12；A5/A8 | DOC；规则/SSE deferred |
| REQ-D0-006 CLI/API 统一边界对 Web 的影响 | §3.2、§6.1、§8.1 | D4/D6；WBS 4.1/4.2/6.1 | S2/S6/S9；A3 | DOC；CLI/API deferred |
| REQ-D0-007 看板、详情、候选、Session/摘要 | §4-§7 | D4/D5/D6；WBS 6.1-6.4 | S1/S2/S3/S5/S6/S9 | DOC；SANDBOX deferred |
| REQ-D0-009 Session 绑定和 Provider 恢复 | §6.1、§10 | D5/D6；WBS 1.2/5.1-5.3/6.4 | S5/S12；A9/A10 | DOC；Provider/Git deferred |
| REQ-D0-010 候选展示、用户确认后建 Task | §5 | D7/D6；WBS 3.4/6.3 | S3/S12；A7 | DOC；外部 API deferred |
| REQ-D0-012 证据分层和失败可追溯 | §8-§11 | D9/D10/D6；WBS 8.1-8.4/9 | S1-S12/A1-A12 | DOC；SANDBOX/RUNTIME deferred |

本文不替质量矩阵、D10、WBS 或正式治理 authority 回写需求状态、验收结果、Gate 或准入状态。

## 13. 与 A/B/C/E 分册的边界

| 分册 | 其权威职责 | 本分册消费/提供 | 禁止交叉 |
|---|---|---|---|
| A：数据与契约 | MySQL、实体、DTO、错误、SSE 字段、身份传输 | 消费 DTO、revision、错误包络和事件 schema；反馈视图需求 | 不复制第二套 DTO/状态值，不改变 API/事件契约 |
| B：执行面与外部适配 | Provider、Companion、Worktree、Registry、外部 DTO、同步和进程生命周期 | 展示能力/事实、发起受控 API 请求、呈现失败和 stale | Web 不执行 Shell/Git/Provider/文件操作，不自动换 Provider |
| C：状态规则与运行编排 | Task 状态、blocked 恢复、progress、门禁、幂等和补偿 | 展示服务端判定、收集用户确认、按 revision 提交意图 | 页面不自行推进状态、判定 done 或修复冲突 |
| E：部署、测试、运维与验收 | Docker/systemd/Nginx、运行测试、备份恢复、RUNTIME 证据 | 消费维护/不可用/证据状态和验收回链 | Web 不创建部署配置、不执行验收、不把 DOC 写成 runtime |

跨分册出现状态值、错误码、Provider、SSE、权限、路径、候选或证据冲突时，保留双方引用并停止扩展冲突区域，由 PM/D10/G5 按正式变更流程裁决。

## 14. 变更影响、未决与 FUTURE 保留

以下变化必须重新评估本分册及受影响 A/B/C/E、RTM、WBS、S/A、契约版本和证据计划：

1. Web/CLI/SSE 认证上下文、Cookie、CSRF、Origin 或 Session 规则；
2. URL 过滤字段、Task 卡片、泳道状态、软删除可见性或 `assignee` 边界；
3. 候选去重、用户确认、Registry 项目来源、外部关联和失败补偿；
4. Session/Provider/Worktree 创建、恢复、清理、幂等、路径或用户确认门禁；
5. SSE 事件、`Last-Event-ID`、缓冲、revision 合并、全量补偿或契约 schema；
6. 错误码、safeParse、错误脱敏、离线/Companion 降级和重试行为；
7. 五 Tab、在线对话、stop/cancel、Transcript、机器人/飞书、RBAC 或 assignee 范围；
8. S1-S12/A1-A12 的责任人、证据层级、SANDBOX/RUNTIME 方法和 deferred 六要素。

保留以下现有边界，不在本文自行裁决：

- D4 中明确标记的候选/未冻结路由、协商和部分精确错误语义；
- Token 哈希、实现期迁移/指纹细节及其他权威台账未决项；
- `PARAM-12`（FUTURE 机器人输入/大文件能力）、`PARAM-13`（真实验证窗口/物证）和 `PARAM-16`（FUTURE 飞书回调身份/重放）保持既有 `deferred/FUTURE` 口径；
- Feishu/机器人、在线 Agent 对话、Web stop/cancel、机器人代码查询和当前不在范围的事件订阅；
- 多活动 Session 对同一 Worktree 的文件覆盖/锁治理，若权威来源仍未解决则保持未决/`deferred`；
- 任何未执行的真实浏览器、API、认证、SSE、Companion、Provider、Git、MySQL、外部候选、Nimbus、云主机、同步、备份恢复证据。

## 15. 交付声明

- 本分册是 WBS-0.2 子链 D 的 `DOC` 设计交付，覆盖 Web 工程边界、认证、看板、过滤、候选确认、详情、Session/Worktree、SSE、错误/降级、无障碍、性能、隐私、S/A 和 RTM 回链。
- 本文不创建代码、构建配置、DDL、迁移、部署、真实浏览器/API/外部连接，不修改正式 Gate、Sign-off、freeze tracking、WBS、PARAM 或 `dev_eligible`。
- Web 不直接执行本地 Shell/Git/Provider/file 操作；不读取 CLI Bearer Token；SSE 不使用 query-token；Agent/Provider/Companion 完成不推进 Task；候选不自动创建 Task；Project Registry 是唯一项目来源；当前不提供在线对话或 Web stop/cancel；当前不建设 RBAC 或飞书/机器人能力。
- `G5`、`dev_eligible`、`design_frozen`、D10、WBS-0.2 和运行证据状态仍由权威治理记录决定；本文不作正向状态声明或回写。
- 本文成功标准是设计边界完整、引用可回链、失败/降级/恢复可审、DOC 与 SANDBOX/RUNTIME/deferred 清晰分离，而不是实现、运行或开发准入成功。
