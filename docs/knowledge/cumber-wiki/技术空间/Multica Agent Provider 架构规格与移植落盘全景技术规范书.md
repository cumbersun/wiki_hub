# Multica Agent Provider 架构规格与移植落盘全景技术规范书
**（基于 WBS 工作分解结构的工业级逆向工程与 Clean Room 移植指南）**

---

## Executive Summary & 架构全景

Multica 的 Agent Provider 对话引擎是典型的**分布式边端协同架构（Distributed Edge-Daemon Architecture）**：
- **云端/Web 端**：负责高频的用户交互状态机、富文本与流式时间线渲染（Markdown、Mermaid、Thinking 块、Tool Call 折叠）、输入法安全拦截，以及基于 TanStack Query + WebSocket 的实时消息合并与断点增量回放。
- **本地守护进程（Daemon & Agent Subsystem）**：负责底层的跨平台 CLI 探测（PATH/Shell 扫描、桌面 App Bundle 嗅探）、多进程安全沙箱（Process Group / Windows Job Object）、双看门狗（Watchdogs）、标准化协议转换（JSON-RPC 2.0、STDIO 流式 NDJSON、One-shot 命令行），以及多租户工作区文件锁（Workdir Lease & Git Root Lock）。

```mermaid
flowchart TD
    subgraph ClientLayer["客户端渲染与交互层 (Web / Desktop / Mobile)"]
        UI_Input["ChatInput (IME 229 守卫 / 动态 Placeholder / 禁用态)"]
        UI_Banner["RuntimeRequiredBanner / 状态优先级决议"]
        UI_Timeline["TimelineView (splitTimeline: Preface / MiddleFold / Final)"]
        UI_Store["TanStack Query (unionTaskMessagesBySeq 幂等重水化)"]
    end

    subgraph TransportLayer["通信与会话租约控制层 (WebSocket / REST API)"]
        WS_Hub["DaemonWS Hub (ClientIdentity / RuntimeLease 心跳)"]
        Lease_Mgr["PrepareLease 心跳续约 (15s 周期 / 10s 超时)"]
        Draft_Restore["useChatDraftRestore (两阶段提交: 本地 Ledger -> Server Consume)"]
    end

    subgraph DaemonLayer["本地宿主执行中枢 (Daemon / ExecEnv)"]
        Env_Probe["AgentProbe (LookPath -> LoginShell $SHELL -ilc -> AppBundle)"]
        File_Locks["跨进程互斥锁 (CodexSessionWriterLock / GitRootLock)"]
        Context_Inject["上下文注入器 (CLAUDE.md / AGENTS.md / QWEN.md 模板渲染)"]
        Process_Supervisor["Process Supervisor (双看门狗 / 级联信号熔断 / 32MB Scanner)"]
    end

    subgraph ProviderAdapters["三大执行范式适配器 (Agent Providers)"]
        P_Codex["Codex Adapter (JSON-RPC 2.0 长连接 / app-server / Gate 历史过滤)"]
        P_Claude["Claude Adapter (CLI stream-json / 双向无死锁管道 / 上下文超限判定)"]
        P_AGY["Antigravity Adapter (One-shot CLI / Transcript.jsonl 崩溃回填)"]
    end

    UI_Input --> WS_Hub
    UI_Timeline --> UI_Store
    WS_Hub --> Lease_Mgr
    WS_Hub --> Draft_Restore
    Lease_Mgr --> DaemonLayer
    DaemonLayer --> Process_Supervisor
    DaemonLayer --> File_Locks
    DaemonLayer --> Context_Inject
    DaemonLayer --> Env_Probe
    Process_Supervisor --> P_Codex
    Process_Supervisor --> P_Claude
    Process_Supervisor --> P_AGY
```

---

## WBS 1.0 架构契约与抽象模型（Abstraction Contract）

### 1.1 `AgentBackend` 核心接口抽象
#### 物理源码文件映射
- `server/pkg/agent/agent.go`: `Backend`, `ExecOptions`, `Session`, `Result`, `TokenUsage`

#### 数据结构与契约定义

```go
// Go 契约 (server/pkg/agent/agent.go)
type Backend interface {
    // Execute 启动 Agent 子进程并返回流式 Session。调用方必须消费 Messages 并最终等待 Result。
    Execute(ctx context.Context, prompt string, opts ExecOptions) (*Session, error)
}

type ExecOptions struct {
    Cwd                        string
    Model                      string
    SystemPrompt               string        // 仅供无法从磁盘读取配置的 Agent 内联注入
    ThreadName                 string
    MaxTurns                   int
    Timeout                    time.Duration // 0 表示无硬性超时，完全交由语义看门狗托管
    SemanticInactivityTimeout  time.Duration // 语义停顿超时（默认 10m）
    FirstTurnNoProgressTimeout time.Duration // 首字推进超时（默认 60s）
    HandshakeTimeout           time.Duration // RPC 握手超时（默认 30s）
    TurnInterruptTimeout       time.Duration // 打断 RPC 确认窗口（默认 2s）
    ResumeSessionID            string        // 恢复历史会话 ID
    ResumeExpected             bool          // 预期恢复但底层若被拒需生成连续性提示
    ResumeContinuityNotice     string        // 降级回退到新线程时的补偿通知语
    McpConfig                  json.RawMessage
    ThinkingLevel              string        // 原生推理强度 (low|medium|high|max 等)
    ServiceTier                string        // Codex 服务梯队 ("priority" | "default")
    CustomArgs                 []string      // 透传 CLI 参数
}

type Session struct {
    Supplement               func(context.Context, string) error // 运行中追加用户指令
    SupplementReady          func() bool                         // 追加通道是否就绪
    ToolActivity             func() (int32, time.Duration)       // 活跃工具计数与最后转移时间
    InterruptBackgroundTools func() bool                         // 看门狗打断后台卡死工具
    TerminalObserved         func() bool                         // 是否已观察到底层终态
    Messages                 <-chan Message                      // 结构化增量流式通道
    Result                   <-chan Result                       // 唯一终态单发通道
}
```

```typescript
// 纯净 TypeScript 跨语言契约定义
export interface ExecOptions {
  cwd: string;
  model?: string;
  systemPrompt?: string;
  timeoutMs?: number;
  semanticInactivityTimeoutMs?: number;
  firstTurnNoProgressTimeoutMs?: number;
  handshakeTimeoutMs?: number;
  turnInterruptTimeoutMs?: number;
  resumeSessionId?: string;
  resumeExpected?: boolean;
  resumeContinuityNotice?: string;
  mcpConfig?: Record<string, unknown>;
  thinkingLevel?: string;
  serviceTier?: "priority" | "default";
  customArgs?: string[];
}

export interface AgentSession {
  supplement?: (text: string) => Promise<void>;
  isSupplementReady?: () => boolean;
  messages: AsyncIterable<AgentMessage>;
  result: Promise<AgentResult>;
  abort: () => Promise<void>;
}
```

### 1.2 `StreamEvent` 与消息语义规范
统一的事件体系屏蔽底层 CLI/RPC 的异构格式，归一化为 7 种核心消息类型：

| 消息类型 (`MessageType`) | 语义触发时机 | 关键载荷字段 | 典型下游行为 |
| :--- | :--- | :--- | :--- |
| `turn_started` (`status`) | Agent 进程就绪并正式进入该轮次思考 | `Status: "started"`, `SessionID` | 解锁前端发送防抖，绑定会话指针 |
| `delta` (`text`) | 模型生成的正文文本片段（流式增量） | `Content` | 驱动前端打字机缓冲区追加 |
| `thinking` (`thinking`) | 模型的内部链式思考过程（CoT 内容） | `Content` | 渲染进可折叠的 Thinking 块 |
| `tool_call` (`tool-use`) | Agent 决定调用工具 | `Tool`, `CallID`, `Input` | 刷新工具活跃计数器，渲染工具入参卡片 |
| `tool_result` (`tool-result`) | 工具执行结束返回 stdout/stderr | `Tool`, `CallID`, `Output` | 重置静默看门狗，折叠并截断输出 |
| `turn_failed` (`error`) | 进程崩溃、超时、上下文超限或返回错误 | `Content` (经过脱敏处理的 Tail) | 触发重试决策机或告警浮层 |
| `turn_completed` (Result) | 轮次正常收敛结束，输出最终结果 | `Result.Output`, `Result.Usage` | 持久化最终消息，折叠过程步骤 |

### 1.3 `TokenUsage` 与计费/用量归一化规范
#### 物理源码文件映射
- `server/pkg/agent/agent.go`: `TokenUsage`, `CostUSDTicksPerUSD = 10_000_000_000`

```go
type TokenUsage struct {
    InputTokens      int64 // 纯输入 Token（严格排除缓存命中部分）
    OutputTokens     int64 // 纯输出 Token（包含 Thinking/Reasoning 消耗）
    CacheReadTokens  int64 // 提示词缓存读取 Token
    CacheWriteTokens int64 // 提示词缓存写入 Token
    CostUSDTicks     int64 // 原厂直报成本，单位为 1e-10 USD (1 Tick = 0.0000000001 美元)
}
```
> [!IMPORTANT]
> **金额浮点精度规避**：严禁在后端计费链路中使用 `float64`。Multica 定义 `CostUSDTicksPerUSD = 10^10`，以整型 Tick 存储与结算（例如 xAI Grok 的 200k+ 请求分级计费由 Provider 直接结算后回传），彻底避免浮点数精度漂移。

### 1.4 环境探测器契约（Runtime Probe Specification）
```typescript
export type RuntimeState = "available" | "not_installed" | "auth_required";

export interface RuntimeProbeResult {
  id: string;               // e.g. "codex", "claude", "antigravity"
  name: string;             // 显示名 e.g. "Claude Code", "OpenAI Codex"
  cliPath?: string;         // 绝对路径，e.g. "/opt/homebrew/bin/claude"
  state: RuntimeState;
  reason?: string;          // 状态原因 (如版本过低、缺少 Token)
  version?: string;         // 探测到的 CLI 版本号
  supportedModels: string[];// 动态枚举的模型列表
  remediationCommand?: string; // 修复安装指引命令
}
```

---

## WBS 2.0 运行时探测与发现机制（Runtime Probe & Discovery）

### 2.1 本地 PATH 扫描与动态别名解析策略
#### 物理源码文件映射
- `server/internal/daemon/config.go`: `resolveAgentsViaLoginShell`, `supportedLoginShells`
- `server/internal/daemon/agents_probe.go`: `probeAgentCLIs`, `cachedShellResolvedAgents`

#### 核心问题分析
在 macOS/Linux 上，以 GUI 模式启动的守护进程（如 Electron、Launchpad、systemd/launchctl）**不继承用户的交互式 Shell PATH**。用户在终端能运行 `claude`，但守护进程 `exec.LookPath("claude")` 必定失败，因为 `fnm`/`nvm`/`volta` 以及 Anthropic 官方安装器（`~/.claude/local/bin`）的 PATH 变量仅注入在 `~/.zshrc` 或 `~/.bashrc` 中。

#### 探测算法流程图

```mermaid
sequenceDiagram
    participant D as Daemon 启动/定时巡检
    participant LP as exec.LookPath (常规 PATH)
    participant RC as Cache (TTL 30m / EnvFingerprint)
    participant SH as $SHELL -ilc (登录交互式 Shell)
    participant APP as macOS App Bundle 嗅探

    D->>LP: 1. 尝试直接查找 bare command
    alt 常规 PATH 命中
        LP-->>D: 返回绝对路径
    else 未命中 (LookPath Miss)
        D->>RC: 2. 检查 Shell 探测缓存
        alt 缓存命中且未过期
            RC-->>D: 返回已解析路径
        else 缓存未命中
            D->>SH: 3. 执行: $SHELL -ilc 'cd "$dirname" && pwd -P'
            Note over SH: 携带 -i 与 -l，加载 .zshrc 与 .zprofile
            SH-->>RC: 输出 tab 分隔的 "cmd\tcanonical_path"
            RC-->>D: 刷新并写入缓存 (TTL: 30m)
        end
        alt 仍然未命中 (如 Codex / DSH 桌面版)
            D->>APP: 4. 扫描已知 macOS Bundle 路径 (/Applications/*.app)
            APP-->>D: 确认内部内嵌 CLI 具有可执行权限
        end
    end
```

#### 边缘陷阱：fnm/nvm 短暂子 Shell 销毁
- **陷阱**：Node 版本管理工具（如 `fnm`）生成的 `multishell` 路径是临时目录，子 Shell 退出时即刻被回收。
- **对策**：在 Shell 探测脚本内部执行 `cd "$dirname" && pwd -P`，必须在子进程存活期间解析出物理真实路径后，再输出到 stdout。

### 2.2 CLI 版本号探测与正则提取
#### 物理源码文件映射
- `server/pkg/agent/version.go`: `detectCLIVersion`
- `server/pkg/agent/openclaw.go`: `minOpenclawVersion = "2026.5.5"`
- `server/pkg/agent/dim.go`: 检查 `dim >= 0.3.10`（支持退出即刻释放 Session Lock）

#### 探测与提取规格表
| Provider | 探测命令 | 提取正则表达式 | 最小兼容版本与失效行为 |
| :--- | :--- | :--- | :--- |
| **Claude** | `claude --version` | `(?:claude-code|claude)\s+v?(\d+\.\d+\.\d+)` | `>= 2.1.220`；低版本缺少 `stream-json` 报文支持 |
| **Codex** | `codex --version` | `(?:codex-cli|codex)\s+v?(\d+\.\d+\.\d+)` | `>= 0.144.0`；低版本不支持 `app-server` stdio 传输 |
| **OpenClaw** | `openclaw --version` | `(\d+)\.(\d+)\.(\d+)` | `>= 2026.5.5`；早期版本输出在 stderr，新版改至 stdout |
| **Antigravity** | `agy --version` | `(?:antigravity|agy)\s+v?(\d+\.\d+\.\d+)` | `>= 1.1.8`；低于 1.0.14 会触发著名的 stdout 0 字节空白缺陷 |

### 2.3 鉴权与登录状态探针（Auth Check & Token Validation）
- **Codex 探针**：向 `app-server` 发送 `initialize` RPC。若返回 `401` 或错误提示包含 `auth_required` / `unauthorized`，状态机迁移至 `auth_required`。
- **Claude 探针**：执行预检命令探测配置目录 `~/.claude.json` 或读取环境变量 `ANTHROPIC_API_KEY`。
- **Antigravity 探针**：扫描 `--log-file` 中的 Glog 诊断日志，若出现 `Token invalid` 或 `Auth credential expired`，判定为需重新登录。

### 2.4 缺失运行时的安装指引生成策略
当状态为 `not_installed` 时，后端返回机器可执行的自愈指令（Actionable Remediation）：
```go
func GenerateRemediation(provider string, osType string) string {
    switch provider {
    case "claude":
        return "npm install -g @anthropic-ai/claude-code"
    case "codex":
        if osType == "darwin" {
            return "brew install --cask codex || npm install -g @openai/codex"
        }
        return "npm install -g @openai/codex"
    case "antigravity":
        return "curl -fsSL https://antigravity.google/install.sh | bash"
    default:
        return ""
    }
}
```

---

## WBS 3.0 三大 Provider 适配器实现剖析（Provider Adapters Deep Dive）

### 3.1 OpenAI Codex Adapter (`codex.go`)
Codex 采用长寿命 JSON-RPC 2.0 服务协议，通过 Stdio 双向管道建立连接。

#### 1. 进程初始化与握手时序
- **启动命令**：`codex app-server --listen stdio://`
- **生命周期时序图**：

```mermaid
sequenceDiagram
    participant M as Multica Backend
    participant C as Codex app-server (Stdio)

    M->>C: {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"clientInfo":{"name":"multica"}}}
    Note over C: 本地加载插件、模型目录 (Timeout 30s)
    C-->>M: {"jsonrpc":"2.0","id":1,"result":{"capabilities":{...}}}
    M->>C: {"jsonrpc":"2.0","method":"initialized"}
    
    alt 存在历史 SessionID
        M->>C: {"jsonrpc":"2.0","id":2,"method":"thread/resume","params":{"threadId":"th_123"}}
        alt 恢复成功
            C-->>M: {"jsonrpc":"2.0","id":2,"result":{"threadId":"th_123"}}
            Note over M: 重放历史报文被 Gate 拦截过滤
        else 恢复被拒 (Thread Stale / 404)
            C-->>M: {"jsonrpc":"2.0","id":2,"error":{"code":-32001,"message":"Thread not found"}}
            Note over M: 降级回退触发 thread/start，注入 ContinuityNotice
            M->>C: {"jsonrpc":"2.0","id":3,"method":"thread/start","params":{...}}
            C-->>M: {"jsonrpc":"2.0","id":3,"result":{"threadId":"th_456"}}
        end
    else 新会话
        M->>C: {"jsonrpc":"2.0","id":2,"method":"thread/start","params":{...}}
        C-->>M: {"jsonrpc":"2.0","id":2,"result":{"threadId":"th_789"}}
    end

    M->>C: {"jsonrpc":"2.0","id":4,"method":"turn/start","params":{"input":...,"effort":"high"}}
    Note over M: Gate 在收到 turn/started 时正式开启放行
    C-->>M: 通知: turn/started
    C-->>M: 通知: item/agent_message/delta
    C-->>M: 通知: turn/completed
```

#### 2. 会话重连与历史回放门禁（Gate Filtering）
- **核心痛点**：调用 `thread/resume` 时，Codex 会将该 Thread 历史上所有的消息全量回放（Replay）。如果不做拦截，前端会将已完成的历史消息再次作为新消息渲染，引发严重的页面震荡和重复。
- **架构方案**：设置 `atomic.Bool` 状态门禁（Gate）。只有在收到当前轮次的 `turn/started`（或显式关联当前 Request ID 的事件）后，门禁才解除封闭，允许事件流入 `Session.Messages`。

#### 3. 抢占与打断协议（Interrupt & Compaction）
- **打断逻辑**：当用户点击 Stop 时，发送 `turn/interrupt` RPC：
  ```json
  {"jsonrpc":"2.0","id":99,"method":"turn/interrupt","params":{"threadId":"th_123"}}
  ```
- **超时约束**：设置 `defaultCodexTurnInterruptTimeout = 2s`。Codex 实测在 15ms 内返回 `turn/completed` 并回填已消耗的 Token。若 2s 内未响应，升级至进程树 SIGKILL 强制回收。
- **上下文压缩（Compaction）兼容**：Codex 演进中存在 `remote_compaction_v2` 与旧版 `/responses/compact` 接口更替，适配器通过正则匹配 `codexRetiredCompactPath`，如果捕获旧路由 404，自愈降级处理并向终端建议纠正配置。

---

### 3.2 Claude Code Adapter (`claude.go`)
Claude Code 是基于 Node.js 封装的高级交互式 CLI，Multica 通过非交互流式管道驱动。

#### 1. 参数组装与运行环境
- **启动指令构造**：
  ```bash
  claude --output-format stream-json \
         --permission-mode bypassPermissions \
         --no-auto-updater \
         --settings /path/to/daemon-controlled-settings.json \
         --mcp-config /path/to/temp-mcp-config.json
  ```
- **参数封锁机制**：严禁用户通过 `custom_args` 覆盖 `--output-format`（必须保持 `stream-json`）或 `--permission-mode`（必须保持 `bypassPermissions` 实现全自动执行）。

#### 2. 防死锁双向管道架构（Deadlock-Free I/O Architecture）
- **死锁场景复现**：Claude Code 在 `--verbose --output-format stream-json` 模式下，在读取 stdin 之前会向 stdout 刷入大段初始化 Banner。如果主进程在向 `stdin` 写入 Prompt 的同时，没有并发协程排空 `stdout`，操作系统的系统管道缓冲区（典型值 64KB）瞬间写满，双方陷入永久互锁，最终超时引发 `The pipe has been ended` 崩溃。
- **并发解决架构**：
  1. `writeClaudeInput` 严格置于独立 Goroutine 执行，并通过容量为 1 的 `writeDone` Channel 通知结果。
  2. 主线程立即启动 `agentStreamScanner` 消费 `stdout`。
  3. 保留 `stdin` 开放状态以处理运行中下发的 `control_request` / `control_response` 双向协议。

```mermaid
flowchart LR
    subgraph Parent["Multica Daemon 进程"]
        G_Write["Goroutine: writeClaudeInput<br/>(非阻塞流式写入 Prompt)"]
        G_Read["Goroutine: agentStreamScanner<br/>(32MB 扩容缓冲区读取 stdout)"]
        G_Cancel["Goroutine: Cancel Handler<br/>(SIGTERM -> 5s -> SIGKILL)"]
    end

    subgraph Child["Claude Code 子进程 (Node.js)"]
        P_Stdin["STDIN Buffer"]
        P_Stdout["STDOUT Buffer"]
    end

    G_Write -->|1. 异步写入初始输入| P_Stdin
    P_Stdout -->|2. 实时排空 Banner 与流式事件| G_Read
    G_Cancel -.->|超时熔断| Child
```

#### 3. 上下文超限（Context Exhaustion）隐蔽陷阱判定
- **缺陷表现（GH #6402）**：当 Claude Code 的上下文窗口耗尽且内建 Compaction 失败时，CLI 输出的最终消息对象中 `is_error` 字段居然为 `false`（因为最后一条渲染的消息并非 API 异常，而是总结性提示），但外层的 `terminal_reason` 标记为 `prompt_too_long`。若仅按 `is_error` 判断，系统会误判为执行成功！
- **适配器判定准则**：
  ```go
  func claudeTerminalReasonFailure(terminalReason, resultText string) string {
      if strings.TrimSpace(terminalReason) == "prompt_too_long" {
          return "claude ended the turn with terminal_reason=prompt_too_long: " +
                 "the session's context window is exhausted and compaction could not recover it"
      }
      return ""
  }
  ```
  该错误会被 `taskfailure.Classify` 归类为 `agent_error.context_overflow`，**自动加入 Session Resume 黑名单**，强制后续轮次开启新 Session，防止死锁循环。

---

### 3.3 Google Antigravity (AGY) Adapter (`antigravity.go`)
Google Antigravity CLI 采用单次快照触发与日志恢复范式。

#### 1. CLI 参数配置与执行模型
- **启动指令**：`agy -p "<prompt>" --conversation <uuid> --log-file <temp_log_path>`
- **状态流式投射**：读取 stdout 输出的 NDJSON 事件（包含 `init`, `step_update`, `result`），将 `step_update.step_type == "tool"` 实时映射为 `MessageToolUse` 与 `MessageToolResult`。

#### 2. 空输出缺陷与 Transcript 灾难恢复机制（Transcript Backfill）
- **工业级故障分析（MUL-3726 / GH #4595）**：`agy 1.0.14` 版本的 Print Mode 存在已知回归缺陷：当轮次完成工具执行并生成最终答复时，stdout 可能返回 **0 字节**（日志记录为 `PlannerResponse without ModifiedResponse encountered`），进程退出码为 `0`。如果无防御，用户将看到任务完成但内容彻底为空！
- **反查修补算法（Transcript Backfill）**：
  1. 从 `--log-file` 中正则提取 CLI 实际的数据目录：`CLI app data directory:\s*(.+)`。
  2. 定位磁盘持久化文件：
     `{appDataDir}/brain/{conversationID}/.system_generated/logs/transcript.jsonl`
  3. **轮次隔离扫描**：因该文件跨轮次累积，解析器从头读取，每当遇到 `USER_INPUT` 记录时重置当前累加器；遇到随后的 `PLANNER_RESPONSE` 且 `status == "DONE"` 时收集文本，最终拼接出该轮次的真实输出并注入 `Result.Output`，同时补发 `MessageText` 事件。

---

### 3.4 三大 Provider 适配器特性横向对比矩阵

| 特性维度 | OpenAI Codex | Anthropic Claude Code | Google Antigravity (AGY) |
| :--- | :--- | :--- | :--- |
| **底层通信范式** | 长连接 JSON-RPC 2.0 over Stdio | 进程标准流 NDJSON (`stream-json`) | 单次命令行快照 (`-p`) + 结构化日志 |
| **启动命令示例** | `codex app-server --listen stdio://` | `claude --output-format stream-json` | `agy -p "..." --log-file tmp.log` |
| **会话恢复机制** | `thread/resume` RPC 握手 | 命令行传递 `--resume <uuid>` | 命令行传递 `--conversation <uuid>` |
| **打断实现方案** | `turn/interrupt` RPC (2s 超时) | 管道发送 EOF + 外部 SIGTERM | 外部进程树信号级联 SIGTERM/SIGKILL |
| **推理/思考呈现** | `turn/start.effort` 参数 | `thinking` 字段事件透传 | `thinking_tokens` 统计及步骤映射 |
| **致命边缘陷阱** | Resume 历史消息全量回放造成重影 | Stdio 缓冲区死锁；`prompt_too_long` 假成功 | stdout 0 字节丢失最终文本答复 |
| **治愈防御机制** | `turn/started` 状态机门禁过滤 | 独立写入 Goroutine；终态原因强制分类 | 读取 `transcript.jsonl` 幂等回填 |

---

## WBS 4.0 进程生命周期管理与监视器（Process Supervision & Watchdogs）

### 4.1 进程创建与跨平台安全隔离
守护进程必须杜绝僵尸进程与孤儿进程，确保任何异常退出均能完整销毁整棵子进程树。

- **Unix (macOS / Linux)**：
  配置 `cmd.SysProcAttr = &syscall.SysProcAttr{Setpgid: true}`，将子进程设置为独立的进程组 Leader（PGID 等于子进程 PID）。杀死进程时向 `-pid` 发送信号，确保派生的所有编译器、Git、MCP Server 均被销毁。
- **Windows**：
  必须创建 Windows **Job Object**，配置 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 标志位，并将子进程句柄关联到该 Job Object。主进程或守护进程句柄关闭时，操作系统内核自动抹杀该作业内的一切后代进程。

### 4.2 子进程 `error` / `exit` 优雅捕获与防崩溃
- **ENOENT 崩溃防范**：在调用 `cmd.Start()` 之前，严格前置执行 `exec.LookPath(execPath)`。若找不到二进制文件，立即返回错误对象，严禁让 `exec.Cmd` 触发不可控 panic。
- **WaitDelay 延迟防卡死**：
  ```go
  cmd.WaitDelay = 10 * time.Second
  ```
  在子进程退出但有孤儿孙进程霸占 stdout/stderr 管道写端未释放时，`os/exec` 的 `Wait()` 会发生死锁。`WaitDelay` 确保超时后强制关闭管道并抛出 `exec.ErrWaitDelay`，保障主服务绝不死锁。

### 4.3 双看门狗机制（Watchdogs）

```mermaid
stateDiagram-v2
    [*] --> Idle: 任务启动
    Idle --> HandshakeWatchdog: 发送初始化/握手
    HandshakeWatchdog --> FirstTurnWatchdog: 收到 turn/started (门禁开启)
    HandshakeWatchdog --> Failed: 30s 握手超时 (SIGKILL)
    
    FirstTurnWatchdog --> SemanticWatchdog: 产生首次 Delta / ToolUse
    FirstTurnWatchdog --> Failed: 60s 首字未推进超时 (MUL-5542)
    
    SemanticWatchdog --> SemanticWatchdog: 收到任意业务事件 (重置 10m 定时器)
    SemanticWatchdog --> SettleGrace: 观察到 Terminal 标记
    SemanticWatchdog --> Failed: 10m 语义静默超时
    
    SettleGrace --> [*]: 进程平稳清理退出
    Failed --> CleanReap: SIGTERM -> 5s -> SIGKILL 熔断
    CleanReap --> [*]
```

1. **首字进度看门狗（First Turn Progress Watchdog）**：
   - 规则：从收到 `turn/started` 到产生第一个业务事件（`delta` / `thinking` / `tool-use`），设定硬性上限 `FirstTurnNoProgressTimeout = 60s`。
   - 价值：防止大模型在初始化后由于后端调度拥塞或排队死锁导致无限等待，快速失败释放资源。
2. **语义静默看门狗（Semantic Inactivity Timeout）**：
   - 规则：默认 `10 * time.Minute`。只要 Agent 产生任意合法业务事件（包括长时间运行的编译、跑测试产生的进度心跳），立即重置定时器。
   - 宿主休眠修正（Awake Clock）：使用单调流逝时间而非系统绝对时间，避免笔记本电脑合盖休眠唤醒后由于时间跳变而误杀活跃任务。

### 4.4 取消与打断级联清理（SIGTERM -> SIGKILL 阶梯式熔断）
#### 物理源码文件映射
- `server/pkg/agent/run_collect.go`: `collectReapWindow`, `collectReapStep`, `collectDrainGrace`

#### 阶梯熔断算法实现规范
1. **第一阶段（EOF 软打断）**：立即调用 `stdin.Close()`，通知子进程主动结束并输出结算信息。
2. **第二阶段（组信号 SIGTERM）**：向进程组发送 `SIGTERM`，启动优雅退出窗口（默认 `5s`，Codex 对应 `codexGracefulShutdownTimeout = 10s`），等待子进程刷新 OTEL 监控指标与持久化。
3. **第三阶段（强杀 SIGKILL 与多轮收割）**：
   若超时未退出，发送 `SIGKILL`。
   **规避 Fork Race 漏洞**：单纯一次 `SIGKILL` 存在盲区（如果某个深层子进程在枚举与发信号的间隙正好完成 fork，它将逃避信号并被 init 接管）。Multica 在 `run_collect.go` 中定义 `collectReapWindow = 100ms`，以 `collectReapStep = 10ms` 的步长进行**多轮连续探测与补刀收割**，彻底绝杀游离孤儿。

---

## WBS 5.0 前端交互、打字机渲染与防御规范（Frontend & Typing UX）

### 5.1 工业级 IME 中文输入法防御全案
#### 物理源码文件映射
- `packages/core/utils.ts`: `isImeComposing`

#### 核心问题解析
在 Web 和桌面应用（Electron/Chromium）中，中文、日文等 IME 输入法合成汉字时，敲击回车会将拼音上屏。
- **Safari 严重缺陷**：Safari 浏览器在触发确认汉字上屏的 `keydown` 事件瞬间，会提前将 `event.isComposing` 清除为 `false`！此时若单纯依赖 `if (event.isComposing) return;`，该 `Enter` 按键会瞬间穿透并触发聊天提交，造成用户输入半截拼音被直接发送。
- **解决方案**：双重校验法则。输入法合成阶段，浏览器在所有平台上均会恒定上报 `keyCode === 229`。

#### 移植代码：无依赖纯净版 IME 拦截器
```typescript
/**
 * 工业级 IME 输入法合成态判断函数
 * 兼容 React SyntheticEvent 与原生 DOM KeyboardEvent
 */
export function isImeComposing(event: {
  isComposing?: boolean;
  keyCode?: number;
  nativeEvent?: { isComposing?: boolean; keyCode?: number };
}): boolean {
  // 务必优先读取 nativeEvent，React 的合成事件可能存在状态归一化滞后
  const e = event.nativeEvent ?? event;
  return Boolean(e.isComposing) || e.keyCode === 229;
}
```

```typescript
// 在编辑器快捷键中的防御集成示例
function handleKeyDown(event: KeyboardEvent) {
  if (isImeComposing(event)) {
    return; // 严格放行拼音合成，绝不触发提交、提及 (@) 或快捷指令 (/)
  }
  
  if (event.key === "Enter" && !event.shiftKey) {
    event.preventDefault();
    submitMessage();
  }
}
```

---

### 5.2 状态感知型输入组件与横幅联动
#### 物理源码文件映射
- `packages/views/chat/components/chat-window.tsx`
- `packages/views/chat/components/chat-input.tsx`
- `packages/views/chat/components/runtime-required-banner.tsx`

#### 状态优先级互斥决议链（Precedence Hierarchy）
聊天窗口底部的状态横幅（Banner）与输入框置灰/占位符（Placeholder）必须严格遵循单一互斥决议链，禁止状态重叠：

```mermaid
flowchart TD
    Start["评估当前 Agent 状态"] --> C1{"1. 是否无任何可用 Agent?<br/>(noAgent)"}
    C1 -- Yes --> B1["NoAgentBanner<br/>Placeholder: '选择或创建 Agent'"]
    C1 -- No --> C2{"2. 访问权限是否被撤销?<br/>(isAgentAccessRevoked)"}
    C2 -- Yes --> B2["AgentAccessRevokedBanner<br/>Placeholder: '权限已收回'"]
    C2 -- No --> C3{"3. Agent 是否已被归档?<br/>(isAgentArchived)"}
    C3 -- Yes --> B3["ArchivedAgentBanner<br/>Placeholder: 'Agent 已归档'"]
    C3 -- No --> C4{"4. 本地运行时是否未绑定?<br/>(!isAgentRuntimeBound)"}
    C4 -- Yes --> B4["RuntimeRequiredBanner<br/>Placeholder: '需要配置本地运行时'"]
    C4 -- No --> B5["OfflineBanner / 正常输入态<br/>Placeholder: '向 Agent 发送指令...'"]
```

#### 关键约束实现
```typescript
// packages/core/agents/runtime-binding.ts
export function isAgentRuntimeBound(agent: {
  runtime_id?: string | null;
  runtime_bound?: boolean;
}): boolean {
  // 必须同时通过服务端权威绑标校验与非空运行时 ID
  return agent.runtime_bound !== false && (agent.runtime_id ?? "").trim().length > 0;
}
```

---

### 5.3 打字机流式缓冲、Thinking 折叠块与 Tool Call 卡片渲染架构
#### 物理源码文件映射
- `packages/views/chat/components/chat-message-list.tsx`: `TimelineView`, `OuterProcessFold`, `ToolCallRow`, `ThinkingRow`
- `packages/views/chat/lib/copy-text.ts`: `splitTimeline`

#### Conductor 三段式时间线切割算法（`splitTimeline`）
为了在流式生成过程中给用户最佳的“思考-行动-输出”感知，Multica 将流式序列切分为三段：
1. **Preface（序言）**：在出现第一个 Thinking 块或 Tool Call 之前的开场文本。
2. **Middle（过程折叠区）**：包含所有 CoT Thinking 思考块、工具调用入参、工具返回结果，以及工具调用之间穿插的中间过渡文本。
3. **Final（终态输出）**：在最后一个工具/思考节点之后的正文结论。

```typescript
// packages/views/chat/lib/copy-text.ts
export function splitTimeline(items: ChatTimelineItem[]): {
  preface: ChatTimelineItem[];
  middle: ChatTimelineItem[];
  final: ChatTimelineItem[];
} {
  const firstNonTextIdx = items.findIndex((i) => i.type !== "text");
  if (firstNonTextIdx === -1) {
    return { preface: [], middle: [], final: items };
  }
  let lastNonTextIdx = items.length - 1;
  while (lastNonTextIdx >= 0 && items[lastNonTextIdx]!.type === "text") {
    lastNonTextIdx--;
  }
  return {
    preface: items.slice(0, firstNonTextIdx),
    middle: items.slice(firstNonTextIdx, lastNonTextIdx + 1),
    final: items.slice(lastNonTextIdx + 1),
  };
}
```

#### 渲染表现规则
- **运行期（Streaming）**：`OuterProcessFold` 保持展开状态，用户可实时观看思考过程与工具调用过程，末尾附带打字机光标。
- **终态收敛（Settled）**：一旦收到终态结算，`OuterProcessFold` **自动平滑折叠**，界面仅显示高密度的最终正文答案，并附带可随时点开查看详情的步骤条目计数徽标（如 `Process steps (4)`）。

---

### 5.4 双向控制权交接协议（Lease Handover & 增量回放 Rehydrate）
#### 物理源码文件映射
- `server/internal/daemon/execenv/codex_session_writer_lock.go`: `AcquireCodexSessionWriterLock`
- `server/internal/daemon/execenv/gitroot_lock.go`: `gitRootLock`
- `packages/core/chat/queries.ts`: `taskMessagesOptions`, `unionTaskMessagesBySeq`
- `packages/views/chat/components/use-chat-draft-restore.ts`: `useChatDraftRestore`

#### 1. 本地工作区跨进程排他互斥（File Leases）
当用户在本地终端打开会话（如直接运行 `codex` 或 `claude`）或多个 Daemon 任务并发时：
- **Session Writer Lock**：通过文件描述符 `flock` 锁定 `multica-session-writer-locks/{sha256(store)}.lock`。该锁与操作系统内核绑定，进程异常崩溃时内核自动释放，绝不产生死锁标记。
- **Git Root Lock**：在公共 Git 目录（`.git/multica-worktree.lock`）施加咨询锁，排他保护 `git stash`、`git worktree add/remove`，避免并发创建 worktree 导致 Git 内部索引损坏。

#### 2. 前端增量回水化去重算法（`unionTaskMessagesBySeq`）
当 WebSocket 临时断线重连，或从本地终端交接回 Web 端时，REST 接口拉取的历史全量数据与实时推送的 WS 消息会发生时序交叉：

```typescript
// packages/core/chat/queries.ts 移植范例
export function unionTaskMessagesBySeq(
  prev: TaskMessagePayload[] | undefined,
  next: TaskMessagePayload[],
): TaskMessagePayload[] {
  if (!prev || prev.length === 0) return next;
  if (!next || next.length === 0) return prev;

  const map = new Map<number, TaskMessagePayload>();
  // 现有流式内存数据优先
  for (const item of prev) {
    map.set(item.seq, item);
  }
  let hasNew = false;
  for (const item of next) {
    if (!map.has(item.seq)) {
      map.set(item.seq, item);
      hasNew = true;
    }
  }
  // 若无新增项，保留旧数组引用以防触发 React 无谓重渲染
  if (!hasNew && prev.length === map.size) {
    return prev;
  }
  return Array.from(map.values()).sort((a, b) => a.seq - b.seq);
}
```

#### 3. 失败恢复的两阶段提交（Two-Phase Apply-then-Consume）
在 `useChatDraftRestore` 中，对于因打断或网络故障需要回填到输入框的草稿：
1. **Phase 1 (Apply)**：将草稿成功灌入编辑器实例，并在本地持久化账本（Ledger）记录 `markDraftRestoreApplied(id)`。
2. **Phase 2 (Consume)**：调用服务端接口删除服务端的待恢复行。若网络失败，下次挂载基于本地账本继续对账消费，确保草稿绝不因网络丢包而重复弹窗或彻底丢失。

---

## WBS 6.0 移植实施路径与脚手架验证（Transplantation & Verification Runbook）

### 6.1 目标系统架构映射规划

新系统落地推荐按照以下清晰的单向依赖结构布局：

```
target-workspace/
├── apps/
│   ├── web/                     # 前端应用 (Vue 3 / React Next.js)
│   └── daemon/                  # 本地客户端服务 (Node.js 或 Go)
└── packages/
    ├── agent-core/              # 跨语言/跨端通用契约与状态机
    │   ├── src/contracts/       # AgentBackend, ExecOptions, StreamEvent 定义
    │   ├── src/ime/             # isImeComposing 守卫
    │   └── src/timeline/        # splitTimeline 算法与三段式折叠状态机
    ├── agent-runner/            # 进程管控与执行层 (Node.js Fastify 或 Go)
    │   ├── src/supervisor/      # 跨平台进程组、看门狗、级联信号清理
    │   ├── src/scanner/         # 32MB StreamScanner 与粘包分流器
    │   ├── src/locks/           # 基于 flock 的跨进程会话锁与 Git 锁
    │   └── src/providers/       # Codex, Claude, Antigravity 适配器
    └── agent-ui/                # UI 组件库 (适配 Tailwind CSS / Headless UI)
        ├── src/ChatInput.vue (或 .tsx)
        ├── src/ProcessFold.vue (或 .tsx)
        └── src/RuntimeBanner.vue (或 .tsx)
```

---

### 6.2 零依赖核心移植代码包（Clean Room Reference）

#### 移植组件 1：Node.js / TypeScript 工业级进程监视器（`ProcessSupervisor.ts`）
```typescript
import { spawn, ChildProcess } from "node:child_process";
import { EventEmitter } from "node:events";

export interface SupervisorOptions {
  cwd: string;
  env?: NodeJS.ProcessEnv;
  timeoutMs?: number;
  inactivityTimeoutMs?: number;
}

export class ProcessSupervisor extends EventEmitter {
  private child: ChildProcess | null = null;
  private inactivityTimer: NodeJS.Timeout | null = null;
  private hardTimer: NodeJS.Timeout | null = null;
  private isTerminating = false;

  constructor(
    private command: string,
    private args: string[],
    private opts: SupervisorOptions,
  ) {
    super();
  }

  public start(): void {
    // detached: true 开启独立进程组 (POSIX 下创建新 PGID)
    this.child = spawn(this.command, this.args, {
      cwd: this.opts.cwd,
      env: this.opts.env ?? process.env,
      detached: process.platform !== "win32",
      stdio: ["pipe", "pipe", "pipe"],
    });

    this.resetInactivityTimer();

    if (this.opts.timeoutMs && this.opts.timeoutMs > 0) {
      this.hardTimer = setTimeout(() => {
        this.emit("error", new Error(`Process exceeded hard timeout of ${this.opts.timeoutMs}ms`));
        this.terminate("SIGTERM");
      }, this.opts.timeoutMs);
    }

    this.child.on("error", (err) => {
      this.clearTimers();
      this.emit("error", err);
    });

    this.child.on("close", (code, signal) => {
      this.clearTimers();
      this.emit("exit", { code, signal });
    });
  }

  public recordActivity(): void {
    this.resetInactivityTimer();
  }

  private resetInactivityTimer(): void {
    if (this.inactivityTimer) clearTimeout(this.inactivityTimer);
    const timeout = this.opts.inactivityTimeoutMs ?? 10 * 60 * 1000; // 默认 10m
    this.inactivityTimer = setTimeout(() => {
      this.emit("error", new Error(`Semantic inactivity timeout after ${timeout}ms`));
      this.terminate("SIGTERM");
    }, timeout);
  }

  public async terminate(signal: NodeJS.Signals = "SIGTERM"): Promise<void> {
    if (!this.child || this.isTerminating) return;
    this.isTerminating = true;
    this.clearTimers();

    const pid = this.child.pid;
    if (!pid) return;

    try {
      if (process.platform === "win32") {
        // Windows 平台使用 taskkill 递归切除进程树
        spawn("taskkill", ["/pid", pid.toString(), "/T", "/F"]);
      } else {
        // POSIX: 向负 PID 进程组广播信号
        process.kill(-pid, signal);

        // 阶梯式熔断：5s 后强制 SIGKILL
        setTimeout(() => {
          try {
            process.kill(-pid, "SIGKILL");
          } catch {
            // 忽略已退出的进程错误
          }
        }, 5000).unref();
      }
    } catch {
      // 捕获无权限或 PID 不存在的边缘情况
    }
  }

  private clearTimers(): void {
    if (this.inactivityTimer) clearTimeout(this.inactivityTimer);
    if (this.hardTimer) clearTimeout(this.hardTimer);
  }

  public get stdin() {
    return this.child?.stdin ?? null;
  }
  public get stdout() {
    return this.child?.stdout ?? null;
  }
  public get stderr() {
    return this.child?.stderr ?? null;
  }
}
```

---

#### 移植组件 2：Go 高性能 32MB 流式分包器（`stream_scanner.go`）
```go
package agentrunner

import (
	"bufio"
	"io"
)

// 必须显式提升缓冲区规格，彻底杜绝 bufio.ErrTooLong 引起的崩溃
const (
	AgentStreamMaxLineBytes       = 32 * 1024 * 1024 // 32 MiB 单行上限
	AgentStreamInitialBufferBytes = 1024 * 1024      // 1 MiB 初始分配
)

func NewAgentStreamScanner(r io.Reader) *bufio.Scanner {
	scanner := bufio.NewScanner(r)
	scanner.Buffer(make([]byte, 0, AgentStreamInitialBufferBytes), AgentStreamMaxLineBytes)
	return scanner
}
```

---

#### 移植组件 3：前端 Vue 3 / React 统一 IME 守卫组合式函数
```typescript
// Vue 3 Composition API 示例
import { ref } from "vue";
import { isImeComposing } from "@multica/agent-core";

export function useImeSubmit(onSubmit: () => void) {
  const isComposing = ref(false);

  function onKeydown(e: KeyboardEvent) {
    if (isImeComposing(e)) {
      isComposing.value = true;
      return; // 拦截上屏回车
    }
    isComposing.value = false;

    if (e.key === "Enter" && !e.shiftKey) {
      e.preventDefault();
      onSubmit();
    }
  }

  return { onKeydown, isComposing };
}
```

---

### 6.3 端到端验收用例矩阵（Verification Matrix）

| 用例编号 | 验证场景 | 模拟操作与输入 | 预期工程表现（通过准则） |
| :--- | :--- | :--- | :--- |
| **TC-001** | **未安装 CLI 优雅捕获** | 删除 PATH 中的 `claude` 并触发运行 | 捕获 `LookPath` 错误，耗时 `< 10ms` 立即失败，返回带有修复引导的结构化错误，守护进程严禁崩溃 |
| **TC-002** | **Safari IME 输入法防御** | 在 macOS Safari 中使用自带拼音输入“ceshi”并按下回车上屏 | 汉字正常上屏，输入框保持聚焦，**严禁触发消息提交通道** |
| **TC-003** | **超长行 JSON 报文** | 构造包含 12MB base64 图片/上下文的单一 `delta` 事件流 | `StreamScanner` 自动无感扩容，正常反序列化并渲染，绝不抛出 `bufio.ErrTooLong` |
| **TC-004** | **Stdio 双向死锁防范** | 模拟 Claude 启动输出 200KB Banner，随后等待 stdin 输入 | 读写 Goroutine 完全解耦，父进程持续排空 stdout，子进程顺利读取 stdin，无任何阻塞挂起 |
| **TC-005** | **中途强制打断与清理** | 执行耗时长循环工具（如 `sleep 300`），第 2s 点击 UI 停止按钮 | 触发阶梯熔断，向进程组发送 SIGTERM，超时后发送 SIGKILL，**进程树内 `sleep` 彻底销毁，无孤儿进程** |
| **TC-006** | **上下文耗尽伪成功防范** | 回放 Claude 报文：`is_error=false`, `terminal_reason=prompt_too_long` | 识别为 `agent_error.context_overflow`，将任务置为 Failed，并自动隔离当前 SessionID，后续自动启动新线程 |
| **TC-007** | **Antigravity 空输出修复** | 模拟 AGY 1.0.14：stdout 返回 0 字节并以 code 0 退出 | 适配器无缝反查 `transcript.jsonl`，提取最后一条 `PLANNER_RESPONSE` 文本，回填至 Result 输出 |
| **TC-008** | **高频断网重连与重水化** | 任务流式输出中随机断开 WebSocket 3 秒后重连 | 触发 `useTaskMessages` 增量回水化，通过 `unionTaskMessagesBySeq` 合并，时间线无缝衔接无重复项 |

---

## 结论与移植落地指引

本技术规范书全面揭示了 Multica 在面对复杂的异构 CLI 与大模型交互时所建立的**高可靠、高防御性工程体系**：
1. **协议层**：统一了 Codex（JSON-RPC）、Claude（流式 STDIO）、Antigravity（快照及文件反查）三大主流范式；
2. **生命周期层**：构建了以进程组隔离、双看门狗（60s 首字 + 10m 语义静默）、多轮死锁清理为核心的坚固护城河；
3. **前端呈现层**：凭借 `isImeComposing` 双重判据消除了浏览器差异，并通过 Conductor `splitTimeline` 范式提供了清晰的思考与工具折叠交互。

开发团队依据本文档的 WBS 结构与 Clean Room 代码蓝本，即可在全新的技术栈（如 Vue 3 + Fastify）中实现 100% 工业级复刻与平滑落盘。
