# 子计划 7.5：admin-workbench 平台开发仓库 Monorepo 工程规范与分发交付设计

> **所属模块**：07-系统集成方案  
> **设计目标**：规范工作台平台开发仓库 (`admin-workbench`) 的工程级 Monorepo 目录划分、依赖管理、多微服务联调拓扑以及向业务端 (`admin-workspace` 与 CLI) 的自动化编译与分发流水线。

---

## 1. 架构定位与双仓职责边界

工作台整体采用**双仓分离模型**，彻底隔离“平台系统研发”与“业务开发者日常使用”：

| 维度 | `admin-workbench` (平台开发仓库) | `admin-workspace` (业务使用仓库) |
| :--- | :--- | :--- |
| **目标受众** | 工作台核心平台研发团队 (Core Platform Team) | 全体业务线前端研发工程师 (几十/上百人) |
| **技术形态** | 完整工程级 **pnpm Monorepo** | 纯净的轻量化本地“研发作战室” |
| **依赖规模** | Fastify、Vue 3 + Vite、Drizzle ORM、Docker 等完整开发栈 | **零服务端依赖、零服务端源码**，仅轻量 CLI 与规则 |
| **运行场景** | 云端常驻微服务构建、容器编排、数据库迁移、跨端契约维护 | 本地 Cursor/VSCode 打开，挂载软链接、管理 Worktree 并行写业务代码 |
| **版本升级** | 标准 Git 工作流 + CI/CD 自动化构建镜像 | `./task` 随 admin-workspace Git 更新 |

---

## 2. Monorepo 目录结构规范 (`admin-workbench`)

平台开发仓根目录采用 `pnpm-workspace.yaml` 进行包管理与依赖共享：

```text
admin-workbench/
├── apps/                                 # 当前微服务与前端应用；FUTURE 组件单独标记
│   ├── workbench-api/                   # 核心控制面后端 (Fastify)
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── auth/                # 用户名/密码注册登录 / Session Cookie 与 CLI Bearer 鉴权
│   │   │   │   ├── tasks/               # 任务生命周期 CRUD、Drizzle ORM 模型与查询
│   │   │   │   ├── statemachine/        # 严格状态转移防御引擎 (pending->coding->test->pre->done)
│   │   │   │   ├── meegle/              # Meegle/Codrive 候选需求查询与外部关联
│   │   │   │   └── nimbus/              # Nimbus 门禁证据审查与发布事实校验
│   │   │   └── main.ts
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   ├── workbench-web/                   # 团队看板控制台 Web SPA (Vue 3 + Vite + TailwindCSS + Pinia)
│   │   ├── src/
│   │   │   ├── views/
│   │   │   │   ├── kanban/              # 六大状态泳道大盘
│   │   │   │   ├── inbox/               # Requirement Inbox 候选需求流弹窗
│   │   │   │   └── drawer/              # 近全屏 Task 详情抽屉 (五大 Tab 业务事实)
│   │   │   └── main.ts
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   └── claude-im/                       # FUTURE：飞书机器人占位，不进入当前装配或验收
│       ├── src/
│       │   ├── bridge/                  # Claude-to-IM 宿主 DI 适配层 (BridgeStore, LLMProvider, PermissionGateway)
│       │   ├── intent/                  # NLP 意图识别与任务/分支定位器
│       │   ├── cards/                   # 飞书互动卡片富文本渲染与审批回调
│       │   └── query/                   # 云端代码查询池读取引擎（只读反查，不触发按需 fetch）
│       ├── Dockerfile
│       └── package.json
│
├── packages/                            # ⭐️ 跨应用共享契约与公共内部库 (Internal Packages)

│   ├── task-contracts/                  # Task 领域实体、API 请求/响应 DTO、Zod/TypeBox 校验模型
│   ├── provider-contracts/              # Agent Provider 统一适配接口与上下文信封模型 (Claude/Multica/AGY)
│   ├── release-contracts/               # Nimbus 发布门禁规则、物证协议与 Tag 事实接口定义
│   └── core-rules/                      # 核心规则源本库 (统一维护 AGENTS.md / rules / skills)
│
├── tools/                               # ⭐️ 开发者本地客户端与分发构建工具
│   ├── task-cli/                        # 业务开发者本地使用的固定 ./task CLI（源码随 admin-workspace 维护）
│   │   ├── bin/task.ts                  # CLI 入口
│   │   ├── src/commands/                # login, list, add, update, show, worktree
│   │   └── package.json
│   └── workspace-scaffold/              # admin-workspace 脚手架与模板生成工具
│
├── infra/                               # ⭐️ 部署编排与运维基础设施
│   ├── docker/                          # 通用构建层与基础镜像 Dockerfile
│   ├── compose/
│   │   ├── docker-compose.prod.yml      # 云主机生产运行编排 (挂载外部 OPS MySQL；MySQL 为唯一正式事实源)
│   │   └── docker-compose.dev.yml       # 本地开发全功能联调编排 (含测试用 MySQL 8.0；Redis 仅为可选辅助容器)
│   └── nginx/                           # 云主机反向代理 Nginx 配置 (统一接入 80/443 网关)
│
├── scripts/                             # 自动化构建与运维流水线脚本
│   ├── db-migrate.sh                    # Drizzle ORM 物理数据库结构迁移脚本
│   ├── build-cli.sh                     # 构建单文件、免依赖的 task CLI 客户端
│   └── bundle-workspace.sh              # 编译并发布最新 admin-workspace 脚手架与规则产物
│
├── pnpm-workspace.yaml                  # pnpm 工作区定义
├── tsconfig.base.json                   # 统一 TypeScript 基础配置
└── package.json
```

---

## 3. 依赖关系与依赖注入规范

为保证 Monorepo 各模块单向流动、不形成循环依赖：
1. **严格分层**：
   ```text
   apps/*  ──(依赖)──>  packages/*
   tools/* ──(依赖)──>  packages/*
   ```
2. **禁止横向直接调用**：
   `apps/workbench-api` 严禁直接导入 `apps/claude-im` 内部代码；生产环境中二者如需通信，默认通过 HTTP REST / SSE 与明确的数据契约，或将共享数据契约下沉至 `packages/task-contracts`。Redis 仅可作为本地开发可选的 cache/queue/event transport 候选，不作为生产跨应用通信的默认方案。
3. **正式事实源与 Redis 边界**：
   MySQL-only 作为 Task、Session、状态历史、外部关联及 CI 正式事实的唯一正式事实源。Redis 即使在本地启用，也不得承载、保存或裁决上述任何正式事实；不得以 Redis 中的缓存、队列、事件或消费状态替代 MySQL 记录。
   若未来采用 Redis 作为生产事件总线，必须另立 ADR，并单独定义可靠性、重放、一致性和运维边界；本设计当前不纳入该方案。
4. **Workspace 引用语法**：
   在各模块的 `package.json` 中统一使用 `workspace:*`：
   ```json
   {
     "dependencies": {
       "@workbench/task-contracts": "workspace:*",
       "@workbench/provider-contracts": "workspace:*"
     }
   }
   ```

---

## 4. 本地研发与微服务联调环境 (`docker-compose.dev.yml`)

为了让平台开发者在本地能秒级拉起完整的调试环境，`infra/compose/docker-compose.dev.yml` 内置开发专用的自包含拓扑：

```yaml
version: '3.8'

services:
  # 本地调试用 MySQL 8.0 (预置初始化表结构与测试数据)
  dev-mysql:
    image: mysql:8.0
    container_name: dev-workbench-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: workbench_db
    ports:
      - "33066:3306"
    volumes:
      - ./init-db:/docker-entrypoint-initdb.d

  # 本地开发可选 Redis，仅用于 cache/queue/event transport 候选
  # 禁止承载、保存或裁决 Task、Session、状态历史、外部关联或 CI 正式事实
  dev-redis:
    image: redis:7-alpine
    container_name: dev-workbench-redis
    ports:
      - "63799:6379"
```

平台开发者启动本地联调：
```bash
# 1. 启动本地测试数据库容器
docker compose -f infra/compose/docker-compose.dev.yml up -d

# 2. 执行数据库初始化迁移
pnpm --filter @workbench/api run db:migrate

# 3. 一键并行启动 API 与 Web 看板（飞书机器人属于 FUTURE，不进入当前启动拓扑）
pnpm dev
```

---

## 5. 向业务端分发的自动化构建闭环

平台开发仓通过自动化构建流水线向业务端持续输送高可用产物：

```text
admin-workbench (Monorepo)
  │
  ├─ 1. [云端微服务构建] (CI Trigger)
  │      └── docker build -> 镜像推送到私有 Registry -> 云主机 docker-compose.prod.yml 滚动重启
  │
└─ 2. [固定 ./task CLI]
       └── 随 admin-workspace Git 更新，不依赖 npm、私仓或独立安装器
       └── Worktree 统一通过 Companion 调用固定 `./task worktree ...` 子命令
  │
└─ 3. [规则与文档]
       └── 随 admin-workspace Git 版本维护；不提供 sync-rules 热更新或独立分发
```

---

> REMOVED：npm/私仓 CLI 分发、sync-rules 热更新、独立安装器及过强发布门禁。


## 6. 跨组件设计一致性与防漂移保障机制

工作台包含 `workbench-api`、`workbench-web`、`task-cli`、`agent-companion` 等独立开发但高度耦合的当前组件，以及 FUTURE 占位的 `claude-im`（不进入当前装配或验收）。为防止独立实现时出现字段命名漂移、状态流转不一致、鉴权协议分歧和本地 Mock 失真，制定以下闭环保障规范：

### 6.1 契约先行 (Contract-First) 与单一事实源

1. **统一契约包定义**：
   在 `packages/task-contracts` 中集中维护所有跨端数据协议，包内**仅包含纯 TypeScript 类型与 Zod 校验 Schema**，严禁引入 Fastify、Drizzle、Vue 等重型框架依赖：
   - **实体 DTO 与 Schema**：Task 创建/更新参数、详情结构、关联结构；
   - **状态机与流转矩阵**：`TaskStatus` 枚举、合法流转判定函数、阻塞原因规范；
   - **实时通信事件**：SSE 事件载荷 `TaskEventPayload` 定义；
   - **全局标准错误码**：`ErrorCode` 枚举与错误响应体契约。
2. **强制单向依赖**：
   ```text
   packages/task-contracts (单一事实源)
         │
         ├─► apps/workbench-api   (服务端：实现业务逻辑与持久化)
         ├─► apps/workbench-web   (前端：消费 API 与监听 SSE 事件)
         ├─► apps/claude-im       (FUTURE：机器人占位，不进入当前契约消费或验收)
         └─► tools/task-cli       (CLI：参数解析与薄客户端请求)
   ```
   **红线规则**：任何消费端严禁在自身应用目录中私自声明 Task、Session 或鉴权的核心 Interface，必须全部从 `@workbench/task-contracts` 导入。

### 6.2 运行时双向 Schema 守门 (Runtime Bidirectional Validation)

仅靠编译期 TypeScript 类型检查不足以阻断脏数据与运行时字段缺失：
1. **服务端输出校验 (Response Validation)**：API Controller 在向客户端响应前，调用 `TaskDtoSchema.parse(data)` 进行结构化过滤与类型固化。若 API 漏传必填字段，在服务端第一时间抛出异常，杜绝残缺数据下发。
2. **客户端接收反序列化 (Parse on Ingress)**：Web 看板与 CLI 在收到 REST 响应或 SSE 推送时，使用 `safeParse` 解包。契约不符时明确提示“接口契约版本不兼容”，杜绝静默失败与 `Cannot read properties of undefined`。

### 6.3 契约变更阻断机制与 CI 全量类型门禁 (Breaking Change Gate)

1. **两阶段提交规范**：
   - **Phase 1（契约确认）**：接口变动必须率先向 `packages/task-contracts` 提交变更。评审重点关注字段命名是否符合规范、是否保持向后兼容。
   - **Phase 2（各端跟进）**：契约确认合并后，API、Web、CLI 才能分别拉取最新版本展开业务编码。
2. **CI 联动类型检查 (`pnpm check:all`)**：
   Monorepo CI 门禁执行跨 package 全量类型检查。若契约包发生 Breaking Change，而 Web 或 CLI 尚未适配导致编译报错，API 自身的合并请求将被强制阻断，确保所有消费端同步对齐。

### 6.4 统一本地开发沙箱联调 (Local Sandbox)

1. **禁止各组件私写静态假 Mock**：
   Web 前端与 CLI 开发者本地联调时，严禁在各自项目中手写硬编码的 Mock 数据源。
2. **基于 Docker Compose 的统一轻量联调栈**：
   运行 `docker compose -f infra/compose/docker-compose.dev.yml up -d` 启动本地测试数据库与基础种子数据，各端均连接本地真实 `workbench-api`，确保所有消费端验证的都是相同的状态机与校验逻辑。

### 6.5 面向 AI Agent 独立开发的防漂移硬约束

针对 Claude Code、Codex、AGY、Antigravity 等独立执行子任务的 AI Agent，建立防幻觉与防漂移红线：
1. **只读契约信封挂载**：在派发给 Agent 的任务上下文信封中，强制附带 `@workbench/task-contracts` 作为权威只读依赖。
2. **严禁发明字段红线**：
   > `[CONSTRAINT]`：严禁在当前组件中自行声明 Task、Session 或鉴权相关的 API 请求/响应接口！必须从 `@workbench/task-contracts` 引入现有类型。如果发现缺少所需字段，必须停止生成代码并显式向主 Agent 汇报“需要扩展公共契约”，禁止擅自假定或发明新字段。

---

## 7. 平台红线约束

1. **零生产业务代码托管**：
   `admin-workbench` 是控制面代码仓，**严禁引入任何业务前端或后端项目的源码**；业务项目一律通过软链接或查询池引用。
2. **契约先行 (Contract-First)**：
   任何 API 字段、状态机规则变动，必须先在 `packages/task-contracts` 更新 DTO 与类型，再分别在 API 服务与 CLI 工具中落地。
3. **严格屏蔽服务端依赖外溢**：
   分发给业务开发者的 `task-cli` 和 `admin-workspace` 必须保持绝对干净，禁止将 Fastify、Drizzle、Docker 等后端依赖外溢给业务端。
