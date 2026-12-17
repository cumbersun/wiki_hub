# 平台开发仓库 AI 工作流与协同方案（简化主路径与高级实现附录）

> **所属模块**：实施过程  
> **适用范围**：本方案只描述 **`admin-workbench` 平台自身 Monorepo** 的 AI 协作方式，不改变业务使用仓库 `admin-workspace`、源代码、迁移、部署配置或运行时事实。

## 0. 当前状态与不可突破的约束

本文件是实施工作流说明，不是项目状态、Gate 状态或签署记录的权威来源。以下事实和硬约束必须原样保留：

- **G0 DOC remains pass**：G0 的 DOC 结论保持为 pass；本次简化不回写、不重判、不覆盖该状态。
- **当前只允许 D1/D2**：设计输入范围仅允许 D1、D2；不得借由本文件推断、推进或修改其他 D 状态。
- **`dev_eligible=false`**：在正式规则完成并签署前，开发资格保持 false；任何 PG、命令退出码或 Reviewer 结论都不能单独改变它。
- **G5 是实现准入前置条件**：在正式 G5 通过并完成规定签署前，严禁编码、数据库迁移、部署配置变更、部署，以及访问真实外部系统。
- **正式 Gate 的唯一权威**：D0-D10、G0-G5 的进入条件、退出证据、失败处置和正式签署，唯一以《设计一致性验证矩阵与质量门禁.md》为准。本文件中的 PG、脚本、检查结果和复核结论均不是正式 Gate。
- **证据必须如实分级**：
  - `DOC`：文档、设计分析、范围决策和文档级证据，不等于实现或运行成功；
  - `SANDBOX`：本地沙盒、Mock、隔离环境或黑盒模拟结果，必须标记 `L2_SANDBOX`，不得冒充生产交付；
  - `RUNTIME`：真实部署、真实依赖或真实外部系统行为。生产用户名/密码认证、生产 Nimbus 真实 CI 等未接入前，一律登记为 **`RUNTIME deferred`**；飞书/机器人属于 FUTURE。
- 本次重构只改变阅读顺序和协作入口，不修改项目状态、Gate 状态、sign-off 字段、freeze tracking、a-archive、源代码、迁移、部署配置或运行时事实。

---

## 一、双仓边界

| 比较维度 | **平台开发仓库 (`admin-workbench`)**（本方案管这里） | **业务使用仓库 (`admin-workspace`)** |
| :--- | :--- | :--- |
| 仓库定位 | 工作台平台自身源码仓库（大 Monorepo） | 业务线前端研发日常工作区 |
| 核心使命 | 构建平台系统自身（Fastify API、Vue3 看板、单文件 `./task`、Docker 编排；飞书 Bot 属于 FUTURE） | 使用工作台完成业务需求、查 Meegle、拉取 PRD、编写业务代码 |
| 团队性质 | 平台研发团队（建设者视角） | 业务研发团队（使用者视角） |
| Worktree 分支 | 平台编译用的临时技术构建分支，合流后销毁 | 绑定业务任务的长期任务分支目录 |

---

## 二、主路径：四个角色、一个任务卡、串行推进

### 2.1 四个角色

主路径只保留四个可见角色。角色是职责边界，不代表必须创建四个独立运行时 Agent。

| 角色 | 只负责什么 | 明确不负责什么 |
| :--- | :--- | :--- |
| **User** | 提出目标、补充事实、确认范围和关键取舍；接收结果并确认是否继续 | 不绕过 Gate 约束要求 Worker 直接实施；不把推测当事实 |
| **PM** | 把用户意图整理成任务卡，检查前置条件，安排 Worker，维护范围和状态，汇总结果 | 不越权修改业务源码；不以自身判断替代正式 Gate、签署或运行时证据 |
| **Worker** | 在任务卡允许的范围内完成一个原子动作，并提交可复核产物 | 不扩大范围、不私造契约、不修改状态或签署字段、不宣称 Gate 通过 |
| **Reviewer** | 独立、只读地复核任务卡、产物、证据等级和失败事实，指出缺口 | 不替代正式 Gate authority；不直接修复 Worker 产物；不把命令成功当成 Gate |

正式 Gate authority 仍由《设计一致性验证矩阵与质量门禁.md》及其规定的正式评审/签署流程承担，不新增第五个“隐形角色”。

### 2.2 最小任务卡（Minimal Task Card）

每个任务只需要以下字段；高级调度字段见附录 A，不进入日常主路径。

```text
Task ID：唯一任务标识
目标：一句话说明要解决的问题
模式：DOC / G5+ IMPLEMENTATION
范围：允许读取、修改或验证的路径/对象
输入与约束：已确认事实、D/G 前置条件、禁止事项
原子动作：Worker 本次只做的一件事
交付物：文件、结论、命令结果或证据引用
验证：Reviewer 的复核方式与通过条件
证据等级：DOC / SANDBOX / RUNTIME（未接入时注明 RUNTIME deferred）
状态：待执行 / 执行中 / 待复核 / 阻塞 / 完成
```

任务卡不得写入或暗示新的 Gate、`dev_eligible`、sign-off 或 freeze 状态。缺少事实、路径、权限或契约时，状态应为“阻塞”，而不是由 Worker 猜测补齐。

### 2.3 标准串行流程

```text
User 提出目标
    ↓
PM 建立最小任务卡并检查模式与前置条件
    ↓
Reviewer 只读确认范围、约束和验证方式
    ↓
Worker 执行一个原子动作（默认一次一个任务）
    ↓
Reviewer 独立复核产物、证据等级和失败事实
    ↓
PM 记录结果并决定：完成 / 补充信息 / 阻塞 / 交给正式 Gate
    ↓
User 确认关键取舍或下一步
```

主路径同时运行三个轻量闭环，不新增另一条流水线：

1. **交付循环**：`Plan → Do → Check → PM Decision`。PM 建卡并确认前置条件，Worker 执行一个原子动作，Reviewer 独立检查，PM 记录状态决策和唯一下一动作。
2. **WBS 控制循环**：PM Decision 前后核对任务与唯一 `wbsId`、Worker/Reviewer Receipt、证据引用和状态漂移，选择当前最高优先级的可执行关键路径原子任务；发现漂移时保留前后状态，不静默覆盖。
3. **改进循环**：失败、用户纠正、证据缺口或状态漂移进入 RCA；确认的流程缺陷使用既有 `processDefect`，改进动作引用既有 `selfImprovementRef` 并进入 Act Backlog，不创建重复流水线。

将“继续”“继续推进”“按计划推进”“下一步”视为默认 PM 继续触发：PM 重新加载权威上下文，沿未改变的授权范围自动选择最高优先级、可执行的关键路径 WBS 原子任务并推进。只有涉及范围、权限、产品取舍、安全、Gate 决策，或存在无法由优先级消解的同级任务取舍时，才向 User 提问；该触发不突破 G5、业务 Task 状态或正式 Gate 边界。

每个交付任务必须有且仅有一个 primary `wbsId`。仅用于流程、RCA、handoff 或澄清的工作必须单独分类，并明确不计入交付进度；如后续产生交付物，须另建有 primary `wbsId` 的交付任务。PM Decision 必须执行一次轻量 WBS 对账，并记录 WBS 对账前/后的状态（或明确 no-progress 原因）、Receipt/Reviewer/证据引用和恰好一个 next atomic action。

默认不并发、不跨卡修改、不把多个阶段合并为一次“顺手完成”。只有进入 G5+ 实施模式、范围已冻结且 PM 明确记录并发理由时，才可启用附录中的高级并发编排。

---

## 三、两种工作模式

### 3.1 DOC / 设计文档模式（当前默认）

当前 `G0 DOC remains pass`、仅允许 D1/D2、`dev_eligible=false` 的状态下，所有主路径任务均按 DOC 模式处理：

1. 允许整理需求、核对 D1/D2 输入、补充文档、建立决策记录、登记不确定性和准备正式评审材料；
2. 不得编码，不得执行数据库迁移，不得修改部署配置，不得部署，不得访问真实外部系统；
3. 可以引用已有的 SANDBOX 或 RUNTIME 资料，但必须保留其原始证据等级；不能因文档重新组织而升级证据等级；
4. Worker 只产出文档级结果。命令结果若被引用，只能作为辅助事实，不能产生正式 Gate 或 `dev_eligible`；
5. 若任务目标需要 G5 之后的实施动作，PM 必须将其标记为“等待 G5”，而不是派发给 Worker。

### 3.2 G5+ IMPLEMENTATION / 实施模式

只有正式 G5 通过、按权威规则完成签署且 `dev_eligible` 已由正式流程确认后，PM 才能把任务卡切换到 G5+ IMPLEMENTATION。该模式仍然遵守：

- 每张卡一个原子动作，默认串行执行；
- 明确允许路径、基线版本、验收条件和证据等级；
- 编码、迁移、部署和真实外部访问必须分别受到已批准范围约束，不能由“G5+”四个字符自动授权所有动作；
- Reviewer 独立复核，PG/脚本结果只能作为内部实施检查；
- 真实系统未接入时继续标记 `RUNTIME deferred`，SANDBOX 结果不得升级为 RUNTIME。

实施循环如下：

```text
确认 G5+ 前置 → 建立卡片 → Reviewer 复核
→ Worker 单卡执行 → Reviewer 复核
→ PM 记录内部检查与证据 → 下一张卡或正式 Gate 流程
```

---

## 四、Worker 的七条红线

1. **未到 G5，不做实施动作**：不得编码、迁移、部署、改部署配置或访问真实外部系统；当前 `dev_eligible=false` 时尤其如此。
2. **只做卡内范围**：只读写任务卡允许的路径、对象和版本；发现范围不足立即阻塞，不“顺手”修改相邻文件。
3. **不私造事实和契约**：缺字段、缺权限、缺输入或事实冲突时，向 PM 提交阻断；不得用假字段、默认值或猜测掩盖缺口。
4. **不冒充正式 Gate**：PG、测试、lint、构建、脚本退出码和 Reviewer 结论都不能单独产生 G0-G5、`dev_eligible` 或 sign-off。
5. **不混淆证据等级**：DOC、`L2_SANDBOX`、RUNTIME 必须原样标注；本地 Mock 不得声称真实生产链路通过，未接入系统必须 `RUNTIME deferred`。
6. **不越权改控制面事实**：不得修改项目状态、Gate 状态、签署字段、freeze tracking、a-archive 或运行时事实；不得静默覆盖版本冲突。
7. **失败必须可追溯**：停止并报告错误、尝试次数、变更和证据；不得删除首次失败事实、伪造成功、绕过 Reviewer，或在无明确授权时反复重试。

---

## 五、结果、证据与 Gate 的边界

### 5.1 结果记录规则

PM 的结果记录至少说明：任务卡 ID、任务分类（delivery / process-only / RCA / handoff / clarification）、唯一 primary `wbsId`（非 delivery 任务明确标记无此字段）、Worker 交付物、Reviewer 结论、证据等级、命令/检查的原始结果、未解决问题和下一步。PM Decision 同时完成轻量 WBS 控制循环：记录对账前/后的 WBS 状态，或记录 no-progress 原因；引用 Receipt、Reviewer 和证据；只指定一个 next atomic action。结果只能描述“该任务/该内部检查完成或失败”，不能改写为“正式 Gate 通过”。process-only、RCA、handoff 和 clarification 不计入交付进度。

### 5.2 PG 与命令的定位

PG-0 到 PG-6 是未来实施流水线的内部阶段标签；`bash scripts/gates/gate-*.sh` 的退出码是内部检查结果。它们：

- 不能替代《设计一致性验证矩阵与质量门禁.md》规定的 Gate；
- 不能替代独立 Reviewer、正式证据、签署或 `dev_eligible` 回写；
- 不能回写项目状态、Gate 状态、sign-off 或 freeze tracking；
- 即使退出码为 0，也只能在任务卡中记录为对应内部检查通过。

---

## 六、规则库与实施映射（主路径索引）

根目录 `AGENTS.md` 仍是平台开发仓库的专职项目经理规则；`.agents/rules/` 是未来派发给通用 Worker 的规则集。为避免主路径角色膨胀，规则文件不再作为日常可见角色，但其约束继续有效：

- `roles/role-architect.md`：契约、SSOT、扩展审批；
- `roles/role-developer.md`：限定范围内开发、TDD、缺字段阻断；
- `roles/role-qa.md`：独立黑盒验收、只读源码；
- `roles/role-release.md`：交付安全、依赖白名单、防外溢；
- `domains/domain-contracts.md`：纯 TS/Zod、状态机纯函数、变异测试约束；
- `domains/domain-backend.md`：Fastify/Zod、Drizzle 幂等迁移、`revision` 乐观锁；
- `domains/domain-frontend.md`：Vue 3/Vite/Pinia、数据校验、防白屏；
- `domains/domain-tools.md`：单文件打包、Shebang、看门狗回收；
- `domains/domain-im-sync.md`：代码同步 Linux/Mac 双模；飞书 Event-ID 防重放属于 FUTURE；
- `domains/domain-sandbox-audit.md`：S1-S12 黑盒沙盒断言、业务仓源码泄漏为 0。

WBS 与阶段目标仍保持原映射：契约先行、数据就绪、四端开发、打包穿透、沙盒验收、生产交付和 PDCA 复盘；详细的 Agent + Role + Domain 配方、PG 指标和 WBS 字典见附录 C。它们是 G5+ 的实施参考，不改变当前仅 D1/D2、`dev_eligible=false` 的事实。

---

## 七、轻量异常处理与持续改进

主路径只保留三种处置：

- **补充信息**：事实或范围不足，PM 返回 User；
- **阻塞升级**：契约缺字段、权限不足、证据冲突或超出卡片范围，Worker 停止，PM 记录并安排架构/正式评审；
- **人工接管**：重复失败或系统性风险时，PM 保留失败事实并请求人类工程师接管；恢复必须重新经过 Reviewer 和适用的正式 Gate。

不确定、延期、重试、阻塞、证据缺口、用户纠正、范围变更和状态漂移都进入 RCA Review。重试成功不能删除失败事实。低风险的文案或检查项可在复核后更新规则；状态机、契约、权限、数据模型和 Gate 变更必须架构评审，并重跑受影响的正式门禁。

---

# 附录 A：高级实现模式（默认不启用）

> 本附录保留未来需要真实调度器、并发 Worker 或审计控制面时的设计约束。它不构成当前任务卡的必填字段，也不表示已创建 Agent Session、Worktree、锁、租约或运行时任务。

## A.1 TaskAssemblyBlueprint

```typescript
export interface TaskAssemblyBlueprint {
  // 1. 派发、关联和版本信息
  dispatchId: string;
  attemptId: string;
  parentRunId?: string;
  correlationId: string;
  idempotencyKey: string;
  taskId: string;
  taskAlias: string;
  worktreeDir: string;
  repoRef: string;
  baseCommit: string;
  baseHash: string;
  allowedPaths: string[];
  denyPaths: string[];
  timeoutSeconds: number;                  // 候选值须经对应 D/G/SANDBOX 冻结
  maxRetryBudget: number;                  // 候选值；每次重试保留原 attempt 事实

  // 2. 共享文件互斥/租约
  lock?: {
    lockId: string;
    lockVersion: number;
    leaseExpiresAt: string;
    scope: string[];
  };

  // 3. 通用 Worker 的双层规则动态装配
  assembly: {
    workerType: 'task-worker';
    roleRulePath: string;
    domainRulePath: string;
    roleRuleVersion: string;
    domainRuleVersion: string;
    skillsRequired: string[];
  };

  prerequisiteContracts: string[];
  exitCriteria: string[];
}
```

每次执行还应产生结构化 `reviewEnvelope`、`regressionRun` 和 `statusWritebackEvent`。Reviewer 必须与执行者独立且至少只读目标范围；状态回写必须携带授权主体、before/after、expected revision、幂等键和不可变审计关联。版本冲突不得静默覆盖，失败重试不得删除首次失败事实。

## A.2 锁、租约与证据注册表

启用并发或共享文件写入时，才引入 `lockId`、`lockVersion`、作用域和到期时间。锁只控制并发互斥，不代表任务获得 Gate、部署或真实外部访问权限；租约过期、版本冲突和释放失败都必须阻塞并留下审计记录。

未来的 evidence registry 至少登记：

- `taskId`、`dispatchId`、`attemptId`、基线 commit/hash；
- 证据来源、生成时间、生成者、文件/命令引用和不可变摘要；
- `DOC`、`SANDBOX`、`RUNTIME` 分类及 `RUNTIME deferred` 原因；
- Reviewer、复核时间、复核结论、失败事实和关联 RCA；
- 适用的内部 PG 标签与正式 Gate 引用（两者必须分栏，不能混写）；
- 状态回写的授权主体、before/after、expected revision 和幂等键。

证据注册表只记录事实，不授予权限，不改变 Gate 或 `dev_eligible`。

## A.3 阶段装配配方（未来实现参考）

| 流水线阶段 | 交付目标 | Role Rule | Domain Rule | 挂载技能 | 工作区绑定 | 内部 PG 标签 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 阶段 1 | 共享契约先行 | `role-architect.md` | `domain-contracts.md` | `contracts-compiler` | 共享根目录 | PG-1 |
| 阶段 2 | 数据与沙盒就绪 | `role-developer.md` | `domain-backend.md` | `sandbox-runner`、`db-migrator` | 共享根目录 | PG-2 |
| 阶段 3（并发） | 后端 API 实现 | `role-developer.md` | `domain-backend.md` | `sandbox-runner` | `.worktrees/agent-api` | PG-3 |
| 阶段 3（并发） | 前端看板实现 | `role-developer.md` | `domain-frontend.md` | `monorepo-linter` | `.worktrees/agent-web` | PG-3 |
| 阶段 3（并发） | 命令行与伴侣实现 | `role-developer.md` | `domain-tools.md` | `cli-bundler` | `.worktrees/agent-tools` | PG-3 |
| 阶段 3（并发） | 代码同步（机器人属于 FUTURE） | `role-developer.md` | `domain-im-sync.md` | `im-simulator` | `.worktrees/agent-im` | PG-3 |
| 阶段 4 | 静态检查与打包 | `role-release.md` | `domain-tools.md` | `cli-bundler`、`monorepo-linter` | 共享根目录 | PG-4 |
| 阶段 5 | 沙盒集成与混沌测试 | `role-qa.md` | `domain-sandbox-audit.md` | `e2e-tester`、`fault-injector` | 独立沙盒（只读源码） | PG-5 |
| 阶段 6 | 生产就绪与防外溢 | `role-release.md` | `domain-sandbox-audit.md` | `docker-builder` | 独立沙盒（只读源码） | PG-6 |

以上 PG 标签和挂载技能仅在正式 G5+ 实施模式中作为内部实现参考。

---

# 附录 B：PG-0 到 PG-6 与命令结果（内部检查，不是 Gate）

> 以下内容保留原有内部检查定义。所有脚本的退出码都必须按“内部检查结果”记录，不能被称为正式 Gate，也不能单独产生 `dev_eligible`。

| 内部检查 | 阶段对应 | 判定命令 | 客观检查标准 | 责任主体 | 未通过处置 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PG-0** | G5 后实施流水线准入前置检查 | `bash scripts/gates/gate-0.sh` | 退出码 0 仅表示内部检查通过；仍须满足正式 G5、review、证据和签署要求 | `lead-pm` | 阻断实施流水线，退回完善设计或内部前置条件 |
| **PG-1** | 阶段 1：契约冻结 | `bash scripts/gates/gate-1.sh` | 退出码 0；单测 100%；变异杀伤率 ≥ 85%；生成哈希 | 架构师实例 | 阻断阶段 2，打回架构重构 |
| **PG-2** | 阶段 2：数据沙盒 | `bash scripts/gates/gate-2.sh` | 退出码 0；MySQL ping 通；迁移执行 0 报错；种子写入正常 | 开发 Worker | 重置测试容器，检查 SQL 迁移 |
| **PG-3** | 阶段 3：四端实现 | `bash scripts/gates/gate-3.sh` | 退出码 0；核心覆盖率 ≥ 90%，前端 ≥ 80%；代码内 0 TODO、0 any | 开发 Worker（全员） | 提取报错，退回对应 Worker 重做 |
| **PG-4** | 阶段 4：打包穿透 | `bash scripts/gates/gate-4.sh` | 退出码 0；全仓 TS 0 报错；`./task` 无服务端依赖 | 发布实例 | 定位报错并排查打包配置 |
| **PG-5** | 阶段 5：沙盒验收 | `bash scripts/gates/gate-5.sh` | 退出码 0；S1-S12 全过（12/12）；A1-A12 全过（12/12）；耗时建议 ≤ 180s | 测试实例（QA） | 阻断发版，QA 提单追溯排查 |
| **PG-6** | 阶段 6：生产交付 | `bash scripts/gates/gate-6.sh` | 退出码 0；Docker Compose 语法正常；业务仓 0 服务端代码残留 | 发布实例 | 阻断归档，清理构建产物 |

---

# 附录 C：高级异常恢复协议

## C.1 L1-L3 处理

```text
Worker 执行并跑内部检查
    ├─ 通过：提交结构化物证，PM 组织 Reviewer 复核
    └─ 失败：保留失败事实并判断是否可安全重试
         ├─ L1：当前会话提炼核心报错，就地排查
         ├─ L1：保留代码，重置上下文，仅注入 diff 与报错
         ├─ L2：契约缺陷/缺字段，暂停相关任务，架构规则重入
         └─ L3：项目风险熔断，挂起流水线，人工接管
```

### 契约缺陷与缺字段（L2）

1. Worker 登记 `CONTRACT_EXTENSION_REQUEST` 并退出当前任务；
2. PM 暂停受影响的并发 Worker，保留现场和失败事实；
3. 装配 `role-architect` + `domain-contracts`，扩充契约并递增小版本；
4. 若涉及表结构，另建明确的数据迁移任务，并在 G5+ 前置和范围允许时执行；
5. Reviewer 复核新契约及受影响任务后，才恢复后续工作。

### 人工接管与恢复（L3 HITL）

1. PM 挂起流水线，标记 `SUSPENDED`，不删除已通过或失败事实；
2. 输出受阻阶段、规则、Worktree、核心报错和证据引用；
3. 人类工程师在授权范围内修复并提交；
4. 使用受控恢复指令，例如 `./task resume-pipeline --phase 3 --task WBS-3.1-BACKEND-API`；
5. PM 重新组织适用的内部检查和 Reviewer 复核；正式 Gate 仍须回到权威质量门禁流程。

---

# 附录 D：PDCA、RCA 与 WBS 映射

## D.1 PDCA

```text
交付循环：Plan → Do → Check → PM Decision
WBS 控制循环：任务/Receipt/Reviewer/证据/状态对账 → 选择关键路径下一原子任务
改进循环：失败/用户纠正/状态漂移 → RCA → Act Backlog → 规则或任务改进
```

1. **Plan**：读取 Act Backlog，把已验证的参数经验放入任务卡或高级派发蓝图；为交付任务指定且仅指定一个 primary `wbsId`，并区分 process-only、RCA、handoff、clarification 工作。
2. **Do**：在适用模式和前置条件下派发 Worker；一次只执行任务卡中的一个原子动作。
3. **Check**：采集交付物、Worker/Reviewer Receipt、证据、耗时、重试和状态漂移；轻量 WBS 对账确认任务映射、关键路径和前后状态。
4. **PM Decision**：记录 WBS 对账前/后的状态或 no-progress 原因、引用 Receipt/Reviewer/证据，并给出恰好一个 next atomic action。若无可执行进展，明确阻塞、deferred 或待 User 决策原因。
5. **Act**：失败、用户纠正、证据缺口或状态漂移形成 RCA；确认流程缺陷使用既有 `processDefect`，改进动作引用 `selfImprovementRef` 并进入 Act Backlog。状态机、契约、权限、数据模型和 Gate 变更必须走架构评审和受影响门禁。

改进项必须包含来源事件、RCA 类别、影响范围、纠正/预防动作、验证证据、复发风险、owner、截止日期、状态和关联载体；验证和观察窗口完成前保持 `open`。当前既有基线和后续规划保持不变：

| 轮次 | 改进项 | 来源/RCA | 落地载体 | 验收成效标准 | 当前状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 第 0 轮（基线） | 根目录 `AGENTS.md` 专职 PM + 通用 Worker 动态装配 Role/Domain Rule | 基线架构 | 仓库根规范、本文档 | 控制面专职稳定，执行面轻量 | 已验证落地 |
| 第 0 轮（基线） | 并发期缺字段的架构师规则重入规程 | `role-architect.md` | 杜绝假字段和代码漂移 | 已验证落地 |
| 第 0 轮（基线） | L3 后标准化人工接管与受控恢复 | PM 调度规程 | 不盲目从头重跑 | 已验证落地 |
| 第 0 轮（基线） | 变异测试范围收敛至状态机纯函数 | `domain-contracts.md` | 契约测试耗时控制在 300 秒以内 | 已验证落地 |
| 第 1 轮（后续） | 根据历史 metrics 动态计算开发任务超时阈值 | 运行数据 | PM 调度引擎 | 避免固定超时假死 | 规划中（FUTURE） |
| 第 1 轮（后续） | 用户问题和 WBS 事件统一 RCA，并纳入受控 Self-Improvement Loop | 用户纠正、任务偏差、Gate/重试事件 | `AGENTS.md`、规则、WBS、测试、Act Backlog | RCA 覆盖率 100%，无静默规则修改 | 规则已定义，运行时待实现 |

## D.2 WBS 交付映射

| 流水线阶段 | 主要参与方式 | 产出物 | 对应 WBS | Gate/前置说明 | 验证级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 准入准备 | PM 按根目录 `AGENTS.md` 核验 | 设计冻结核验证书、签名记录 | WBS 0 | G0-G5 / D10；仅正式 G5 后允许 `dev_eligible` | DOC；正式状态以质量门禁为准 |
| 阶段 1：契约先行 | Worker + `role-architect` + `domain-contracts` | 契约源码、类型、单测、SHA-256 哈希 | WBS 1.1-1.4 | G5 后；受 D4/G2 设计输入约束 | DOC/SANDBOX；真实执行按 RUNTIME 登记 |
| 阶段 2：数据就绪 | Worker + `role-developer` + `domain-backend` | 表定义、迁移脚本、MySQL 探针物证 | WBS 2.1-2.2 | G5 后；受 D2/G1、D8/G2 设计输入约束 | SANDBOX；真实数据库按 RUNTIME 登记 |
| 阶段 3：四端开发 | Worker 按任务卡执行；未来可并发四实例 | API、Web、CLI/companion、IM/sync 产物 | WBS 3.1-3.5、4.1-4.3、5.1-5.3、6.1-6.4、7.1-7.4 | G5 后；受 D3-D7/G2-G3 设计输入约束 | SANDBOX；真实外部接入按 RUNTIME 登记 |
| 阶段 4：打包穿透 | PM 静态排查 + Worker + release 规则 | `./task`、依赖白名单、类型检查报告 | WBS 4.4、8.1 | G5 后；受 D4/D6/D10 约束 | SANDBOX；真实产物按 RUNTIME 登记 |
| 阶段 5：沙盒验收 | Worker + `role-qa` + sandbox-audit | S1-S12、A1-A12 沙盒物证 | WBS 8.2-8.3 | G5 后；受 D9/D10 约束 | SANDBOX；真实链路仍为 RUNTIME/deferred |
| 阶段 6：生产交付 | Worker + release/sandbox-audit | Compose 检查、业务仓 0 外溢审计 | WBS 2.3、8.4 | G5 后；真实部署另需批准窗口 | DOC/SANDBOX；真实部署为 RUNTIME/deferred |
| PDCA 复盘 | PM 主导 | 度量 JSON、复盘、Act Backlog | 全生命周期 | PDCA-Act，不是正式 Gate | L1 文档/元层 |

代码同步模块继续采用生产 Linux `systemd timer`、开发者本地 Mac Node 容器模拟的跨平台双模方案；研发阶段的双模验证必须如实标记 SANDBOX，真实生产行为仍需 RUNTIME 证据；飞书机器人属于 FUTURE，不进入当前实施配方。
