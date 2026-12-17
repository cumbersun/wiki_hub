# 模块 06：Agent 适配与执行

> **模块定位**：为 Claude Code、Codex、Multica、Antigravity（AGY）提供统一的 Provider 适配、Task 上下文传递和 Session 执行记录。
>
> **当前边界**：Workbench 是控制面，不是 Agent 本身。Provider 的执行位置由 Provider 类型决定；Web 只发起受控请求并展示事实，不把 Agent 执行或业务状态判断下放给模型。

---

## 1. 当前架构原则

### 1.1 控制面与执行面

- Workbench 控制面负责 Task、Worktree、Session 元数据、Provider 选择、幂等和执行事实回写。
- Claude Code、Codex、AGY、Multica 当前均由用户本机的 Agent Companion 在开发者本地调度运行。
- Web 不直接执行 Agent、Git、Shell 或本地文件操作；所有 Agent 均由本地 Companion 代理执行，直接访问本地 Worktree。
- 一个 Session 必须同时绑定一个既有 Task 和该 Task 的唯一 Worktree；不提供脱离 Task 或 Worktree 的临时 Session。
- 同一 Task 可以有多个同时活动的 Session，也可以由用户为不同 Session 选择不同 Provider；并发文件覆盖、代码冲突和执行协调不在本模块当前原则中。

### 1.2 Provider 选择与恢复

- 创建 Session 时由用户明确选择 Provider，系统不得静默替换、降级或自动切换 Provider。
- 恢复 Session 必须继续使用该 Session 原记录的 Provider；原 Provider 不可用时明确失败，不改用其他 Provider。
- Provider 的执行状态（queued/running/completed/failed/unavailable）与 Task 业务状态（pending/coding/test/pre/done/blocked）物理隔离。
- Provider 完成不等于 Task 完成。Agent、Multica 和 Companion 不得直接修改 Task 业务状态。
- 状态推进由用户通过 Web/CLI 按 Task 状态规则完成；`pre → done` 仍由 Workbench API 校验生产 CI 成功事实。
- Agent/Multica 的执行流程只能通过受控 `task` CLI 回写 `progress`。`progress` 更新不等于状态推进。

### 1.3 Task 创建与外部失败

- Agent、Multica、Companion 默认只能提出创建 Task 的建议，不能直接调用内部创建接口；只有在用户当前操作明确触发时，Agent 才可通过固定白名单 `task` CLI 代为创建、删除 Task 或推进状态，服务端仍校验当前用户、创建人、幂等、`revision` 和状态机。
- 用户确认后，由 Web 或 `task` CLI 创建 `pending` Task；候选需求入口同样遵循逐条确认。
- 外部 Provider、CLI、CI、Git 或需求系统失败时必须返回明确失败原因、保留失败事实并阻断依赖该事实的后续动作，禁止用缓存或推测伪造成功。

---

## 2. 统一 Provider 适配器契约

共享契约包括 `ProviderAdapter`、`TaskContextEnvelope`、`ExecutionRef`、`ProviderCapability` 和 `SessionTelemetry`，建议维护在控制面共享契约目录（如 `packages/provider-contracts/`）。各 Provider 只实现执行适配，不复制 Task 状态机、权限或上下文规则。

```ts
export interface ProviderAdapter {
  readonly providerName: string;

  discover(): Promise<ProviderCapability>;
  createSession(input: {
    taskId: string;
    worktreeRef: string;
    context: TaskContextEnvelope;
    idempotencyKey: string;
  }): Promise<ExecutionRef>;
  resumeSession(ref: ExecutionRef): Promise<ExecutionRef>;
  getTelemetry(ref: ExecutionRef): Promise<SessionTelemetry>;
}
```

> `stop()` 不属于当前交付契约。在线对话和停止 Session 为 **FUTURE**，见第 5 节。旧文档中“Web 一键终止 Agent”作为当前能力的表述已 **REMOVED**。

### Provider 执行位置

| Provider | 当前执行位置 | Session 外部引用 | 说明 |
|---|---|---|---|
| Claude Code | 用户本机 Agent Companion | 本地 Session ID | Companion 调用本机已配置的 CLI |
| Codex | 用户本机 Agent Companion | Thread/Session ID | 由用户选择并在本机执行 |
| Multica | 用户本机 Agent Companion | 本地 Issue ID / Run ID | Companion 调用本机已配置的 Multica 代理/CLI 执行 |
| AGY | 用户本机 Agent Companion | Conversation ID | 由用户选择并在本机执行 |

### Session 记录最低字段

`task_sessions` 至少记录：`session_id`、`task_id`、`worktree_ref`、`provider`、`execution_ref`、状态、创建/开始/结束时间、摘要、产物索引和失败原因。Session 不保存完整 Transcript、工具日志或凭据。

---

## 3. Task Context Envelope

在创建或恢复 Session 前，控制面生成版本化、结构化且脱敏的上下文信封。信封只包含执行所需的 Task、Worktree、文档和治理信息，不把未经校验的网页输入直接拼接为 Prompt。

```json
{
  "envelope_version": "1.0.0",
  "task_metadata": {
    "id": "TASK-CUMBER-001",
    "project": "admin_market",
    "title": "秒杀抢购任务配置改造",
    "status": "coding"
  },
  "execution_context": {
    "worktree_ref": "admin_market:TASK-CUMBER-001",
    "target_branch": "feature/20261006-seckill",
    "frontend_repo_ref": "codes/admin_market",
    "backend_readonly_ref": "codes/admin_market_be"
  },
  "doc_references": {
    "prd_url": "https://company.feishu.cn/docx/...",
    "api_links": ["https://apifox.company.com/project/1024/apis/api-89211"],
    "spec_relative_path": "codes/admin_market/docs/2026-10-06-seckill-spec.md",
    "meegle_id": "24184959"
  },
  "governance_rules": {
    "backend_modification_allowed": false,
    "cloud_query_repo_readonly": true,
    "local_worktree_writable": true,
    "git_reverse_merge_allowed": false
  }
}
```

信封禁止包含 Token、Secret、Cookie、私钥、本地 Provider 凭据、Git 凭据或其他认证材料。凭据只在对应执行环境中配置和使用；Session 摘要、日志、过程材料和外部 Issue 同样不得回写凭据。

---

## 4. 上下文传递与过程记录

- 优先使用 Provider 支持的 API 请求体或 CLI `stdin` 传递信封，避免在命令行参数中暴露完整上下文。
- 子进程必须使用参数数组调用，禁止 Shell 字符串拼接。
- 只有 Provider 明确不支持 API/stdin 时，才允许使用受控临时文件作为兼容方案；临时文件必须随机命名、最小权限、执行后在 `finally` 清理，并设置过期清理和失败记录策略。
- 临时文件不是默认协议，也不是持久化上下文存储。旧文档中把 `/tmp/workbench-envelope-<TASK_ID>.md` 作为标准路径的表述已 **REMOVED**；可保留为兼容示例，但必须标注为兼容路径。
- Workbench 保存轻量 Session 元数据、摘要、产物索引和失败原因；Spec 仍是每个 Task 必须保留的过程材料。

### 4.1 生产级执行鲁棒性规范（借鉴 Multica 实践）`[FUTURE 技术储备，非本期交付基线]`

> **注意**：本节所述借鉴 Multica 实践的生产级执行鲁棒性机制（跨平台进程树负 PID 级联杀灭、双重看门狗与 AwakeClock、原生 CLI 防卡死核心参数注入等）统一明确标注为 `[FUTURE 技术储备，非本期交付基线]`，保留为后续 CLI 鲁棒性演进的技术储备，本期不作为交付验收硬性要求。

在后续增强本地 Companion 调度各类 CLI 时，可参考吸纳以下生产级防御机制：
1. **跨平台进程树杀灭（Process Tree Group Killing）**：
   - 子进程启动时创建独立 Process Group（POSIX `setsid` / Node.js `detached: true`）；终止时必须向**负 PID（`-pgid`）**广播信号；Windows 下统一调用 `taskkill /F /T /PID` 级联销毁，杜绝孤儿僵尸进程；
2. **双重自适应看门狗与 AwakeClock**：
   - 常规自主推理阶段启用 Idle Watchdog（10 分钟静默超时）；一旦捕获到 `tool_use: active`（正在跑耗时构建或单元测试），自动切换为 Tool Watchdog（30 分钟宽限预算）；
   - 所有计时器基于操作系统单调唤醒时钟（Awake Time），笔记本休眠合盖不计入超时时间；
3. **原生 CLI 防卡死关键参数注入**：
   - Claude Code 强制追加 `--disallowedTools AskUserQuestion`（杜绝无 TTY 终端交互死锁）与 `--permission-mode bypassPermissions`；
   - OpenAI Codex 采用 `codex app-server --listen stdio://` 常驻模式走 JSON-RPC 2.0 握手与 `turn/interrupt` 打断；
   - Antigravity (agy) 增加针对 1.0.14+ 偶发空 stdout 的逆向 transcript 日志兜底回溯；
4. **动态上下文文件分发与严格 MCP 隔离**：
   - 根据 Provider 在 Worktree 根目录动态分发 `CLAUDE.md` 或 `AGENTS.md`；
   - 注入临时 `--strict-mcp-config` 或受控 `$CODEX_HOME/config.toml`，坚决切断宿主开发者个人 MCP 插件的越权和串号污染。

---

## 5. FUTURE 与 REMOVED

### FUTURE：在线 Agent 对话与停止 Session

- Web 在线聊天、流式消息、完整对话恢复、Web“停止 Session”和远程取消属于最低优先级 **FUTURE**，不纳入当前交付。
- 未来实现前需要单独确定 Provider 协议、消息/工具事件模型、断线重连、取消语义、并发治理、权限审计和 Transcript 存储策略。
- 当前 Web 仅支持创建/恢复 Session、查看执行状态和摘要；不能把未来的聊天或停止按钮描述为当前能力。

### REMOVED：不得作为当前方案

- Provider 完成自动推进 Task 状态；
- Agent/Multica 直接调用 Task 状态变更 API；
- 无 Task/Worktree 的临时 Session；
- 恢复时自动切换或降级 Provider；
- 本地 Agent 与云端执行的拓扑边界混写（所有 Agent 均运行在本地）；
- 以临时文件作为默认上下文协议；
- Web 当前在线聊天或停止 Agent；
- 使用缓存或 Agent 自述替代外部系统成功事实。

---

## 6. 子文档索引

- [06-1-多Provider统一适配与上下文信封规范.md](./06-1-多Provider统一适配与上下文信封规范.md)：统一契约、Session 绑定、Provider 选择、上下文脱敏和回写边界。
- [06-2-Multica-CLI任务创建与Issue编排详细设计.md](./06-2-Multica-CLI任务创建与Issue编排详细设计.md)：本地 Multica 适配器的受控 API/CLI 接入、Issue 编排、遥测和失败处理。
