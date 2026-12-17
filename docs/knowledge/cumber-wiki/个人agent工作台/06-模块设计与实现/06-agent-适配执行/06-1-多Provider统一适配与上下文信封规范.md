# 子计划 6.1：多 Provider 统一适配与上下文信封规范详细设计

> **所属模块**：06-agent-适配与执行模块  
> **设计目标**：统一 Claude Code、Codex、Multica、Antigravity（AGY）的受控接入，确保 Session 绑定既有 Task 与 Worktree，隔离执行事实和 Task 业务状态。
>
> 本文遵循《03-项目决策与基线/01-原则与范围决策.md》。在线 Agent 对话和停止 Session 不在当前交付；旧方案保留处均显式标为 **REMOVED** 或 **FUTURE**。

---

## 1. 范围与执行位置

| Provider | 当前执行位置 | 发起方 | Session 外部引用 |
|---|---|---|---|
| Claude Code | 用户本机 Agent Companion | Web 经 Companion 或用户本机 CLI | 本地 Session ID |
| Codex | 用户本机 Agent Companion | Web 经 Companion 或用户本机 CLI | Thread/Session ID |
| Multica | 用户本机 Agent Companion | Web 经 Companion 或用户本机 CLI | 本地 Issue ID / Run ID |
| AGY | 用户本机 Agent Companion | Web 经 Companion 或用户本机 CLI | Conversation ID |

Web 不直接执行本地 Shell、Git、Provider CLI 或文件操作。所有 Agent（Claude Code、Codex、Multica、AGY）统一由用户本机 Agent Companion 在开发者本地调度运行，天然直接访问该 Task 绑定的本地 Worktree。Provider 凭据保留在开发者本机执行环境，不传给 Web、Task 上下文或过程材料。Companion binding 只传递非敏感的 binding reference、协议版本、能力和撤销状态；不得把 CLI Token、Cookie、私钥或本地认证文件放入执行输入、Telemetry、Session 摘要或 Context Envelope。绑定失效、用户禁用或证明不匹配时，执行必须拒绝并回传脱敏错误类别。

---

## 2. Session 创建、绑定和恢复规则

### 2.1 必要前置条件

创建 Session 前，控制面必须验证：

1. Task 存在且未软删除；
2. Task 已绑定且可用的唯一 Worktree 存在；
3. 请求来自该 Task 的创建人；
4. 用户明确选择 Provider；
5. Provider 能力探测成功；
6. 传入的幂等键在 `(task_id, idempotency_key)` 范围内未创建其他 Session，或返回已存在 Session。

一个 Task 只能有一个 Worktree，但可同时具有多个活动 Session；所有这些 Session 均绑定该 Task 和同一 `worktree_ref`。当前不定义多个 Agent 并发改同一工作区时的文件覆盖和代码冲突治理，调用方必须明确展示并发风险。

### 2.2 Provider 选择与恢复

- Provider 只能由用户在创建 Session 时选择；不得自动切换、降级或按失败回退。
- `task_sessions.provider` 是 Session 的不可变归属。
- 恢复只调用该 Session 原 Provider 的 `resumeSession`。原 Provider 不可用、不支持恢复或外部引用失效时，返回明确错误（如 `PROVIDER_UNAVAILABLE`、`SESSION_NOT_RESUMABLE`、`EXTERNAL_SESSION_NOT_FOUND`）。
- 恢复失败后不得使用其他 Provider 代替。用户如需新 Provider，应显式创建一个新 Session。
- Session 完成、失败或不可恢复均不改变 Task 状态。

### 2.3 统一适配器接口

```ts
export type ProviderName = 'claude' | 'codex' | 'multica' | 'agy';

export interface SessionLaunchInput {
  taskId: string;
  worktreeRef: string;
  context: TaskContextEnvelope;
  idempotencyKey: string;
}

export interface ExecutionRef {
  provider: ProviderName;
  localSessionId?: string;
  issueId?: string;
  runId?: string;
}

export interface SessionTelemetry {
  sessionId: string;
  provider: ProviderName;
  status: 'queued' | 'running' | 'completed' | 'failed' | 'unavailable' | 'unknown';
  summary?: string;
  modifiedFiles: string[];
  durationSeconds: number;
  failureReason?: string;
}

export interface ProviderAdapter {
  readonly providerName: ProviderName;
  discover(): Promise<ProviderCapability>;
  createSession(input: SessionLaunchInput): Promise<ExecutionRef>;
  resumeSession(ref: ExecutionRef): Promise<ExecutionRef>;
  getTelemetry(ref: ExecutionRef): Promise<SessionTelemetry>;
}
```

`stop()` 不在当前接口中。Web 在线聊天、取消和停止会话为 **FUTURE**，不得以接口已定义或 Provider CLI 支持为由描述为当前交付能力。

### 2.4 Provider 会话生命周期与跨平台进程树管理（PARAM-09；2026-10-21 G2 评审裁决冻结）

- **本期交付基线**：单会话 30 分钟 wall-clock 硬超时，不可续期；到点触发优雅终止；不主动探活，退出码即事实；CLI 重启读 `~/.workbench/sessions.json` 校验基础 pid 存活，失活标记 `terminated`；启动回收扫描 `running` 但 pid 不存在的记录进行标记；Session 输出缓冲 `~/.workbench/sessions/<id>.log`，随 cleanup 删除；30 天孤儿日志由清理 SOP 处理；本地运行态持久化在 `~/.workbench/sessions.json`。
- **跨平台进程树杀灭（Process Tree Killing，借鉴 Multica 实践）`[FUTURE 技术储备，非本期交付基线]`**：
  > **注意**：负 PID 级联杀灭与 Process Group 广播等特性属于 FUTURE 技术储备，非本期交付基线。本期保留单会话 30 分钟超时与基础 pid 存活校验作为最简边界。
  - 现代 Agent CLI 会深层派生测试/编译子进程（如 `claude -> bash -> npm test -> jest`）。若仅调用 `kill(pid)`，顶层 CLI 退出后孙进程会被 OS `init (PID 1)` 接管泄露为孤儿，长期霸占端口和内存；
  - **POSIX (macOS / Linux)**：子进程拉起时开启 `setsid`（或 Node.js `detached: true`）创建独立 Process Group；终止时向负 PID 发送信号（如 `process.kill(-pgid, 'SIGTERM')`，5 秒后若未退出则 `process.kill(-pgid, 'SIGKILL')`），迫使信号广播覆盖整棵进程树；
  - **Windows**：调用系统级 `taskkill /F /T /PID <pid>`（`/T` 参数强制级联杀死所有子进程）；
- 启动回收（进阶进程组杀灭）：扫描 `running` 但 pid 不存在/不属本机 Process Group 的记录，先 SIGTERM → 5 秒 → SIGKILL 再标记；回收失败写错误但不阻断启动（进阶进程组级联清理作为后续增强）。

### 2.5 三大原生 CLI 生产级适配与防卡死核心参数规范（借鉴 Multica 实践）`[FUTURE 技术储备，非本期交付基线]`

> **注意**：三大原生 CLI 生产级防卡死关键参数注入（如 `--disallowedTools AskUserQuestion`、Codex `app-server` JSON-RPC 交互、AGY 空输出容错兜底等）明确标注为 `[FUTURE 技术储备，非本期交付基线]`，保留为后续 CLI 鲁棒性技术储备，本期不强求注入防挂死参数。

在实现具体的 `ProviderAdapter` 时，可参考各 CLI 的非交互后台运行特性注入关键防御参数，杜绝静默挂起：

1. **Claude Code 适配器 (`claude`)**：
   * **启动命令行规范**：
     ```bash
     claude -p \
       --output-format stream-json \
       --input-format stream-json \
       --verbose \
       --permission-mode bypassPermissions \
       --disallowedTools AskUserQuestion \
       [--resume <session_id>] \
       [--strict-mcp-config]
     ```
   * **核心避坑点**：
     - **`--disallowedTools AskUserQuestion`（强制必填）**：Claude Code 默认会在不确定时抛出交互式提问等待终端敲键盘。在无 TTY 管道模式下，会导致 CLI 永久死锁直至 30 分钟超时，必须显式禁用该工具；
     - **管道通信**：通过 `stdin` 传入 JSON 格式用户指令，从 `stdout` 逐行扫描解析 `tool_use`、`assistant` 文本片段与 Token 开销。

2. **OpenAI Codex 适配器 (`codex`)**：
   * **启动模式规范**：
     ```bash
     codex app-server --listen stdio://
     ```
   * **协议交互规范（JSON-RPC 2.0）**：
     - Codex 建议以常驻 `app-server` 模式运行，Companion 与其通过标准 I/O 走全双工 JSON-RPC 2.0 协议交互；
     - 握手序列：`initialize` → `thread/start`（新会话）或 `thread/resume`（恢复已有上下文）→ `turn/start`；
     - **优雅打断优势**：当任务被取消或异常退出时，发送 `{"method": "turn/interrupt"}` 优雅打断，直接在 `turn/completed` 中结算已发生的 Token 消耗，避免暴力 `SIGKILL` 导致账单与状态丢失。

3. **Google Antigravity 适配器 (`agy`)**：
   * **启动命令行规范**：
     ```bash
     agy -p "<prompt>" \
       --dangerously-skip-permissions \
       --output-format stream-json \
       --print-timeout 30m \
       --log-file /tmp/workbench-agy.log \
       [--conversation <session_id>] \
       [--add-dir <worktree_dir>]
     ```
   * **空输出容错兜底机制（Empty-stdout Recovery）**：
     - `agy 1.0.14+` 的打印模式偶发已知缺陷：工具修改已生效但 stdout 返回 0 字节；
     - 适配器在进程退出后检测 stdout，若为空，自动逆向扫描 `~/.gemini/antigravity-cli/brain/<conversation-id>/transcript.jsonl` 获取最后的 `PlannerResponse`，避免用户看到空白执行结果。

### 2.6 双重自适应看门狗与 AwakeClock 防休眠误杀（借鉴 Multica 实践）`[FUTURE 技术储备，非本期交付基线]`

> **注意**：双重自适应看门狗与 AwakeClock 唤醒时钟体系明确标注为 `[FUTURE 技术储备，非本期交付基线]`。本期生命周期以单会话 30 分钟硬超时和基础退出码/pid 校验为基线。

为避免因长时间工具构建误杀 Agent，同时防止开发者笔记本合盖休眠引发误判，引入细粒度看门狗时钟：

1. **双重自适应看门狗（Dual Watchdog）**：
   * **Idle Watchdog（常规推理看门狗）**：仅在 Agent 自主推理或生成阶段生效，若连续 10 分钟无 stdout 输出且无活动，判定为假死并触发终止；
   * **Tool Watchdog（工具执行豁免看门狗）**：一旦捕获到 `tool_use: active`（如正在执行 `npm install`、`docker build` 或耗时单元测试套件），**自动挂起 Idle Watchdog**，动态放宽至专属的超长预算时钟（如 30 分钟），等待 `tool_result` 到达后再恢复常规监控，彻底解决耗时编译被误杀的问题。
2. **AwakeClock 唤醒时钟体系**：
   * 开发者中途合上笔记本电脑屏幕（Suspend/Sleep），系统时间在流逝但 CPU 并不运转；
   * 所有看门狗时钟必须采用操作系统单调递增的“唤醒时钟”（Awake Time，如 macOS 的 `mach_continuous_time` 或系统挂起剔除时钟），**休眠期间不计入超时预算**，防止开盖瞬间被误杀。

---

## 3. Task Context Envelope

### 3.1 信封模型

控制面组装、验证并版本化上下文；Provider 只接收已验证的信封，而非原始 Web 表单文本。路径使用逻辑引用和相对引用，避免泄露执行环境物理路径。

```ts
export interface TaskContextEnvelope {
  envelope_version: '1.0.0';
  task_metadata: {
    id: string;
    title: string;
    project: string;
    status: 'pending' | 'coding' | 'test' | 'pre' | 'done' | 'blocked';
  };
  execution_context: {
    worktree_ref: string;
    target_branch?: string;
    frontend_repo_ref: string;
    backend_readonly_ref?: string;
  };
  doc_references: {
    prd_url?: string;
    api_links?: string[];
    spec_relative_path: string;
    external_requirement_ids?: string[];
  };
  governance_rules: {
    backend_modification_allowed: false;
    cloud_query_repo_readonly: true;
    local_worktree_writable: true;
    git_reverse_merge_allowed: false;
  };
}
```

### 3.2 安全过滤

以下内容严禁进入信封、Provider 输入、Session 摘要、日志、过程材料或 Multica Issue：

- Access Token、Bearer Token、API Key、Cookie、Session ID；
- 私钥、SSH/Git 凭据、Provider 登录配置和本机认证文件；
- 未脱敏的环境变量、数据库连接串和服务端密钥；
- 不可信原始命令、任意本地绝对路径和未经校验的外部文本。

外部链接、项目标识、分支、Worktree 引用和文档相对路径均须按 Project Registry、Task 关联和允许格式校验。后端仓库若被引用，必须在治理规则中保持只读，不得把修改后端作为 Agent 执行目标。

---

## 4. 上下文传递优先级

完整信封禁止拼接进命令行参数。传递方式按以下优先级选择：

1. Provider 服务/API 的受控请求体；
2. CLI 支持的 `stdin`；
3. **兼容方案**：仅在前两者均不可用且 Provider 明确要求文件输入时，使用受控临时文件。

临时文件兼容方案要求：

- 用随机文件名创建在受限目录，设置最小权限；不得按 Task ID 使用可预测的固定 `/tmp` 文件名；
- 内容必须先完成与 API/stdin 相同的 schema 与敏感信息检查；
- 子进程使用 `execFile`/`spawn` 参数数组调用，禁止 Shell 字符串拼接；
- 在 `finally` 中删除，并提供过期文件清理；删除失败应记录安全失败事实但不泄露文件内容；
- 临时文件不作为持久化上下文、副本、调试日志或跨 Session 恢复来源。

**REMOVED（旧示例）**：`/tmp/workbench-envelope-<TASK_ID>.md` 作为默认传递路径已移除。仅可在上述兼容约束下使用随机临时文件。

### 4.1 面向 Agent 独立编码的防漂移约束

当调度 Agent（Claude Code、Codex、AGY 等）进行平台应用或客户端编码时，必须防止 Agent 自由发挥或幻觉生成不兼容的接口字段：
1. **只读契约注入**：任务上下文信封中必须包含 `@workbench/task-contracts` 与 `@workbench/provider-contracts` 作为权威只读接口定义；
2. **严禁臆造字段**：Agent 严禁在各自组件内自行声明 Task/Session 领域模型或接口 DTO，必须直接从共享契约包导入；
3. **扩展阻断机制**：若组件实现确需新增字段或枚举，Agent 必须停止自行生成并向主 Agent 汇报“请求更新公共契约”，严禁私自硬编码或假设字段存在。

### 4.2 动态上下文文件注入与 MCP 插件隔离规范（借鉴 Multica 实践）

1. **自动生成专有上下文规范文件**：
   - 不同的 Agent 对上下文指引文件的识别惯例不同。Companion 启动子进程前，必须在任务对应的 Worktree 根目录下动态生成结构化的引导文件（任务结束后随 Worktree 清理）：
     * 对 **Claude Code**：自动生成 Worktree 根目录下的 `CLAUDE.md`；
     * 对 **Codex / 通用 Agent**：自动生成根目录下的 `AGENTS.md`；
   - 文件内容包含：任务标题、Spec 路径、代码修改范围、禁止改动后端的治理规则，以及通过受控 `./task` CLI 回写 progress 的说明。
2. **严格 MCP 配置隔离（Strict MCP Isolation）**：
   - 开发者本地通常配置有个人私有的 MCP（Model Context Protocol）插件（如个人数据库连接、第三方工具）；
   - 为防止 Agent 在执行工作台任务时误调用开发者私有插件造成污染或数据泄漏，Companion 启动 Agent 时**严禁继承宿主全局 MCP 配置**；
   - 必须通过动态注入临时 MCP 配置文件（如 Claude 传入 `--mcp-config <temp_path> --strict-mcp-config`，Codex 注入隔离的 `$CODEX_HOME/config.toml`），强制切断宿主全局插件，实现工具链白盒受控。

---

## 5. 会话记录与受控回写

### 5.1 轻量落库

`task_sessions` 保存：Task/Worktree/Provider 绑定、外部执行引用、状态、时间、摘要、产物索引、失败原因和幂等键。数据库不保存完整 Agent Transcript 或工具调用明细。

```ts
export async function recordSessionTelemetry(
  db: MySQLClient,
  sessionId: string,
  telemetry: SessionTelemetry,
) {
  await db.query(
    `UPDATE task_sessions
       SET status = ?, summary = ?, failure_reason = ?, ended_at = CASE
             WHEN ? IN ('completed', 'failed', 'unavailable') THEN NOW()
             ELSE ended_at
           END
     WHERE id = ?`,
    [
      telemetry.status,
      telemetry.summary ?? null,
      telemetry.failureReason ?? null,
      telemetry.status,
      sessionId,
    ],
  );
}
```

实际 SQL、ORM 和字段迁移以 Task/MySQL 设计为准；示例不得绕过 API 的身份、Task、Worktree、revision 或幂等验证。

### 5.2 执行域与业务域隔离

```text
Provider / Session 事实                 Task 业务状态
queued / running / completed            pending / coding / test / pre / done / blocked
failed / unavailable                    由用户通过 Web/CLI 按规则推进
         │                                           ▲
         └── 可经受控 task CLI 回写 progress ────────┘
                       （不是状态变更）
```

- Agent、Multica、Companion 不得直接调用 Task 状态变更接口，不得修改 Task 的创建人、主项目、标题或 CI 成功事实。
- Agent/Multica 可以通过受控 `task` CLI 回写 `progress`；CLI 必须携带 `revision`，冲突返回失败，不得静默覆盖。
- Session `completed` 仅是执行事实；用户仍需通过 Web/CLI 显式推进 Task 状态。`pre → done` 必须由 API 查询并确认生产 CI 构建成功。
- 外部轮询、CLI 调用、Provider 探测或回写失败时，记录 `failed/unavailable` 和可展示原因；不得写入“已完成”、不得推进 Task 状态，也不得使用旧结果冒充最新状态。

---

## 6. Task 创建建议

Provider 可以在摘要中提出“建议新建 Task”，但不得直接调用 Task 创建接口或写入数据库。流程固定为：

```text
Agent/Multica 提出建议 → Web/CLI 展示建议 → 用户明确确认
→ Web/CLI 创建 pending Task → （用户另行创建 Worktree 与 Session）
```

没有用户确认时，建议只作为 Session 摘要或过程材料，不能产生 Task 编号、Worktree 或新 Session。

---

## 7. FUTURE / REMOVED

### FUTURE

以下能力不纳入当前交付，需独立设计后再实现：

- Web 在线 Agent 对话、流式输出、完整 Transcript 浏览和消息恢复；
- Web 停止/取消 Session、Provider 取消协议和残留进程回收；
- 多 Session 并发修改同一 Worktree 的冲突检测、文件锁与合并治理。

### REMOVED

以下旧表述不得作为当前能力：

- `stop(ref, reason)` 作为当前 Web 可调用能力的旧表述已 REMOVED；Web 停止/取消 Session 与 Provider 取消协议属于 FUTURE；
- Agent/Provider `completed` 自动将 Task 置为 `done`；
- 旧文档中把 `pre → done` 绑定到“CI 已触发/受理 + Release Tag”的表述已 REMOVED；当前唯一硬门禁为生产 CI 构建成功；
- Session 可不关联 Task 或 Worktree；
- 恢复失败时自动改用其他 Provider；
- 任意上下文默认以固定临时文件传递；
- 任何 Token、Cookie、Secret 或私钥进入信封。
