
## 1. 方案背景与设计目标

### 1.1 业务背景
在现代 AI 辅助研发场景中，许多优秀的 Coding Agent 工具（如 Anthropic 的 Claude Code、OpenAI 的 Codex CLI、Google 的 Antigravity agy 等）均以**本地命令行工具（CLI）**的形式运行在开发者的个人工作机上。开发者在本地已登录账号、配置了各类认证凭据、本地开发环境及依赖。

若希望打造一个云端协同平台（类似 Multica），实现：
1. **云端/网页端统一下发任务**：在 Web 界面发起代码生成、Bug 修复或需求对话；
2. **调度用户本地 Agent**：无需用户配置公网 IP 或打通复杂的内网穿透（NAT 穿透），直接调起用户本机的 CLI 执行编码任务；
3. **网页端实时流式同步对话**：实时感知本地 Agent 的思考过程、工具调用（读写文件、执行终端命令）与输出结果，并在网页上实现流畅的对话体验；
4. **完整的会话持久化与上下文延续**：即使断网或重启，多轮对话历史也能完好归档与恢复。

### 1.2 核心挑战
* **网络拓扑限制**：用户本机通常处于 NAT、内网防火墙之后，无公网 IP，服务端无法直接向客户端发起入站 HTTP/RPC 请求。
* **异构 Agent 交互协议不统一**：各类本地 CLI 交互模型大相径庭（Claude 为 Stdio Stream-JSON、Codex 为 JSON-RPC 2.0 常驻服务、Antigravity 为单次执行加日志持久化）。
* **流式消息高频冲击**：Agent 思考与工具输出会产生每秒数十甚至上百条微小事件，直连数据库高频单条写入会瞬间耗尽 DB 连接池与事务日志。
* **本地环境安全与进程管控**：防止 Agent 执行破坏性命令、防止失控产生僵尸孤儿进程、超时或用户点击中断时必须优雅打断。

---

## 2. 系统总体架构与通信拓扑

### 2.1 整体架构拓扑图

系统划分为三层结构：**Web/移动端前端**、**云端调度服务（Server & Event Bus）**、**本地守护进程（Agent Daemon & Adapters）**。

![系统总体架构拓扑|660](./assets/system-architecture.svg)

> **架构文本备用图 (Mermaid)**：
```mermaid
flowchart TD
    subgraph WebBrowser["前端工作台 (Web / Desktop App)"]
        UI["Chat / Issue 界面"]
        WebWSClient["Web WebSocket 客户端"]
    end

    subgraph CloudServer["云端调度服务端 (Cloud Server)"]
        API["HTTP API Gateway"]
        TaskQueue["任务队列 (Task Queue)"]
        EventBus["实时事件总线 (Event Bus / Redis PubSub)"]
        DaemonHub["Daemon 连接中心 (WebSocket Hub)"]
        PostgresDB[("PostgreSQL 数据库")]
    end

    subgraph LocalMachine["用户本地工作机 (User Local Machine)"]
        Daemon["本地守护进程 (Agent Daemon)"]
        DaemonWSClient["反向长连接客户端 (Daemon WS Client)"]
        LocalPoller["HTTP 兜底轮询器 (Fallback Poller)"]
        
        subgraph ProcessAdapters["Agent 进程抽象与适配层"]
            ClaudeAdapter["Claude Code 适配器 (Stdio Stream-JSON)"]
            CodexAdapter["Codex 适配器 (JSON-RPC 2.0)"]
            AgyAdapter["Antigravity 适配器 (One-Shot & Log Parser)"]
        end
        
        subgraph LocalWorktree["本地工作区隔离 (Worktree & Sandbox)"]
            RepoCache["Git 本地缓存池"]
            TaskWorkdir["独立任务工作区 (Worktree)"]
            CtxFiles["上下文文件 (CLAUDE.md / AGENTS.md)"]
        end
    end

    UI -->|"1. 发起对话与创建任务"| API
    API -->|"写入会话与任务"| PostgresDB
    API -->|"入队并触发广播"| TaskQueue
    TaskQueue -->|"通知唤醒"| DaemonHub
    
    DaemonWSClient -->|"2. 反向建立出站长连"| DaemonHub
    DaemonHub -.->|"3. 下发任务唤醒事件"| DaemonWSClient
    DaemonWSClient -->|"4. 原子认领任务 Claim"| API
    
    Daemon --> LocalWorktree
    Daemon --> ProcessAdapters
    ProcessAdapters -->|"子进程拉起与 IPC 交互"| TaskWorkdir
    
    ProcessAdapters -->|"5. 聚合流式事件"| Daemon
    Daemon -->|"6. 批量上报事件: messages"| API
    API -->|"批量落库"| PostgresDB
    API -->|"推送事件"| EventBus
    EventBus -->|"广播实时消息"| WebWSClient
    WebWSClient -->|"7. 增量渲染消息与工具调用"| UI
```

### 2.2 核心通信模式：反向控制通道（Reverse Control Channel）

1. **出站长连接（Outbound-Only Connection）**：
   * 本地 Daemon 启动后，主动通过 WSS（`wss://api.yourdomain.com/daemon/ws`）连接云端服务端。
   * 该请求属于标准 HTTP 握手升级，轻松跨越各类家庭路由器 NAT、公司内网正向代理（支持 `HTTPS_PROXY`）。
2. **连接保活与在线状态**：
   * 本地 Daemon 每隔 15 秒发送 `daemon:heartbeat`，带上本机的 `daemon_id` 与所有已注册的 `runtime_id` 集合。
   * 服务端内存维护 Heartbeat Lease，若 150 秒未收心跳则置为离线（Offline）。
3. **事件驱动的原子任务认领（Event-Driven Claim Pattern）**：
   * **事件下发**：服务端通过长连接下发轻量通知 `daemon:task_available`（只携带 `runtime_id` 和 `task_id`，不直接强推大 Payload）。
   * **本地流控与插槽获取**：Daemon 本地维护并发插槽信号量（`MaxConcurrentTasks`，如最大 3 个并行任务）。只有当本地存在空闲槽位时，才发起 `tasks.claim`。
   * **原子认领**：通过 WebSocket RPC 或 HTTP POST 批量认领任务。数据库通过 `SELECT ... FOR UPDATE SKIP LOCKED` 保证单任务只会被一台 Daemon 成功认领并转为 `dispatched` 状态。
   * **断网容灾**：若 WebSocket 连接偶发中断，Daemon 内置 Coarse-grained HTTP 轮询定时器（如每 5 秒），定期主动询问是否有漏掉的待执行任务。

---

## 3. 云端与本地 Agent 的流式同步对话机制

用户在网页上看到 Agent “一个字一个字吐出回答”、“一步步展示执行了什么工具”，其背后是严密的数据同步与事件中继管线。

### 3.1 全链路端到端时序与中继管线

![云端与本地 Agent 流式对话全链路中继管线|611](./assets/streaming-pipeline.svg)

> **时序交互备用图 (Mermaid)**：
```mermaid
sequenceDiagram
    autonumber
    actor User as "用户 (Web 界面)"
    participant WebWS as "Web WebSocket"
    participant Server as "服务端 (API & DB)"
    participant Bus as "实时事件总线 (EventBus)"
    participant Daemon as "本地 Daemon"
    participant CLI as "本地 Agent CLI (如 Claude)"

    User->>Server: 1. POST /chat/sessions/{id}/messages (发送 Prompt)
    Server->>Server: 2. 写入 chat_message (role=user)<br/>创建待执行 task (status=queued)
    Server-->>User: 返回已创建的用户消息
    Server->>Daemon: 3. WebSocket 下发事件: daemon:task_available
    
    Daemon->>Server: 4. POST /daemon/tasks/claim (认领任务)
    Server-->>Daemon: 返回任务详情 (Prompt, WorkspaceID, Context)
    
    Daemon->>Daemon: 5. 准备工作区, 注入 AGENTS.md / Task-Token
    Daemon->>CLI: 6. Spawn CLI (通过 stdin 写入 prompt，启动 stream-json)
    
    loop 进程执行与流式事件循环
        CLI-->>Daemon: stdout 发送事件 (TextDelta / ToolUse / ToolResult)
        Daemon->>Daemon: 内存 Buffer 缓冲累加 (100ms 窗口 / 达到批次)
        Daemon->>Server: 7. POST /tasks/{id}/messages (批量上传 TaskMessageBatch)
        Server->>Server: 8. 文本脱敏 + 校验 NUL 字符 + 单 SQL 批量插入 DB (task_message)
        Server->>Bus: 9. 广播事件 task:message (按 seq 严格排序)
        Bus-->>WebWS: 实时转发 task:message
        WebWS-->>User: 10. 网页端根据 seq 增量追加字符或渲染工具卡片
    end

    CLI-->>Daemon: 11. 进程退出 (Exit Code 0)
    Daemon->>Server: 12. POST /tasks/{id}/complete (上报任务完成、最终文本、Token 消耗)
    Server->>Server: 13. 更新 task=completed, 写入 chat_message (role=assistant)
    Server->>Bus: 14. 广播 task:completed & chat:message
    Bus-->>WebWS: 转发完成事件
    WebWS-->>User: 对话轮次结束，输入框解锁可发起下一轮
```

### 3.2 高性能批量缓冲上报（Batch Flush Buffer）

为了避免 Agent 每生成几个 token 或工具片段就发起一次网络请求，本地 Daemon 必须设立**写入聚合缓冲区**：

1. **聚合策略**：
   * **时间阈值**：缓冲区满 100ms ~ 200ms 触发一次网络 Flush。
   * **数量阈值**：缓冲达到 32 条消息时立刻触发 Flush。
   * **重要事件即时触发**：如 `status: running`、`tool_use` 发起等核心控制事件不延迟，立即单发或连带缓冲一同上报。
2. **序列号保障（Strict Monotonic `seq`）**：
   * 每条由 Agent 产生的事件在 Daemon 内部被打上自增 `seq: 0, 1, 2, 3...`。
   * 前端收到事件时，若出现网络乱序，可依据 `seq` 进行局部重排，杜绝文本穿插错乱。
3. **敏感信息与特殊字符清洗（Data Sanitization）**：
   * **敏感信息脱敏**：上报前对 API Key、Token 格式的字符串（如 `mul_...`, `sk-...`）走正则掩码（`redact.Text`）。
   * **PostgreSQL NUL 截断保护**：Agent 在执行 `cat` 二进制文件或 Windows UTF-16 控制台命令时，输出常包含 `\u0000`（NUL 字节）。Postgres 的 `text` 类型遇到 NUL 会直接抛错拒绝事务。Daemon/Server 必须在落库前将 `\u0000` 统一过滤替换为空格。

---

## 4. 对话记录存储与数据模型设计

系统采取**双层解耦存储模型**：
* **业务会话层（Chat Layer）**：面向用户界面的多轮连续对话历史。
* **执行流水层（Execution / Task Layer）**：面向单次任务执行过程中的每一步工具调用与思考细节流水。

### 4.1 数据表关系图（ER 图）

```mermaid
erDiagram
    chat_session ||--o{ chat_message : "包含用户输入与最终回复"
    chat_session ||--o{ agent_task : "每一次交互触发一次 Task"
    agent_task ||--o{ task_message : "记录执行流水的每一个细粒度事件"
    agent_runtime ||--o{ agent_task : "由特定 Runtime 执行"

    chat_session {
        uuid id PK
        uuid workspace_id
        uuid user_id
        string title
        string prior_session_id "底层 Agent 会话指针"
        timestamp created_at
    }

    chat_message {
        uuid id PK
        uuid chat_session_id FK
        uuid task_id FK "关联的底层执行任务ID"
        string role "user, assistant, system"
        text content "完整消息正文"
        timestamp created_at
    }

    agent_task {
        uuid id PK
        uuid chat_session_id FK
        uuid runtime_id FK
        string status "queued, dispatched, running, completed, failed, cancelled"
        string provider "claude, codex, antigravity"
        text prompt "该轮输入的完整组合 Prompt"
        jsonb token_usage "Token 消耗"
        string branch_name "产出代码分支"
        timestamp created_at
        timestamp finished_at
    }

    task_message {
        uuid id PK
        uuid task_id FK
        int seq "同一 Task 内单调递增序列号"
        string type "text, tool_use, tool_result, status, error"
        string tool "工具名"
        string call_id "工具调用ID"
        text content "文本增量 delta 或完整文本"
        jsonb input "工具参数 JSON"
        text output "工具输出结果"
        boolean output_truncated "是否被截断"
        timestamp created_at
    }
```

### 4.2 TypeScript 类型定义（跨语言数据交换协议）

```typescript
// 1. 任务消息事件类型 (流式传输核心数据单元)
export type TaskMessageType = 'status' | 'text' | 'tool_use' | 'tool_result' | 'error';

export interface TaskMessage {
  id: string; // UUIDv7
  taskId: string;
  seq: number; // 严格自增序号
  type: TaskMessageType;
  tool?: string; // 调用的工具名，如 "execute_command", "edit_file"
  callId?: string; // 工具调用关联 ID
  content?: string; // 文本内容增量 (Delta)
  input?: Record<string, unknown>; // 工具入参
  output?: string; // 工具执行标准输出/报错
  outputTruncated?: boolean;
  createdAt: string; // ISO8601
}

// 2. 本地 Daemon 批量上报请求体
export interface TaskMessageBatchRequest {
  messages: Array<{
    seq: number;
    type: TaskMessageType;
    tool?: string;
    callId?: string;
    content?: string;
    input?: Record<string, unknown>;
    output?: string;
    outputTruncated?: boolean;
    idempotencyKey?: string; // 防重复哈希 Key
    createdAt?: string;
  }>;
}

// 3. 任务最终完成上报请求体
export interface CompleteTaskRequest {
  status: 'completed' | 'failed';
  output: string; // Assistant 的最终汇总答复
  errorMessage?: string;
  failureReason?: string;
  branchName?: string; // 本地 Git 产出的分支名
  sessionRecordId?: string; // Agent 底层会话标识 (用于后续多轮恢复)
  usage?: {
    inputTokens: number;
    outputTokens: number;
    cacheReadTokens?: number;
    cacheWriteTokens?: number;
    totalTokens: number;
  };
}
```

---

## 5. 本地 Agent 进程抽象与多协议适配层

为了抹平各类 CLI 工具在底层启动参数、通信管道、会话保持机制上的巨大差异，系统在 Daemon 内设计统一的接口抽象。

### 5.1 统一适配器接口设计（TypeScript 形式定义）

```typescript
export interface ExecOptions {
  cwd: string; // 隔离的任务执行工作目录
  model?: string; // 指定模型
  systemPrompt?: string; // 提示词注入
  resumeSessionId?: string; // 历史会话恢复指针
  timeout: number; // 执行硬超时限制
  idleTimeout: number; // 无响应看门狗超时
  customArgs?: string[]; // 用户自定义附加启动参数
  env?: Record<string, string>; // 环境变量注入
}

// 单次执行会话句柄
export interface AgentSession {
  // 流式事件输出流 (通过管道向外部抛出统一的规范化消息)
  messages: AsyncIterable<TaskMessage>;
  // 发送补充输入 (用于多轮或中途打断补充)
  supplement?: (instruction: string) => Promise<void>;
  // 优雅终止/打断当前执行
  interrupt: () => Promise<void>;
  // 最终执行结果 Promise
  result: Promise<CompleteTaskRequest>;
}

// 统一 Agent 后端接口
export interface AgentBackend {
  readonly provider: string; // "claude" | "codex" | "antigravity"
  execute(prompt: string, options: ExecOptions): Promise<AgentSession>;
}
```

---

### 5.2 三大典型 IPC 模式的深度实现剖析

#### 模式 A：管道流式模式（Stdio Stream-JSON）—— 以 Claude Code 为代表

Claude Code 拥有非常友好的非交互式管道能力，通过启动参数可以直接开启标准输入/标准输出的 JSON 流通信。

* **子进程启动配置**：
  ```bash
  claude -p \
    --output-format stream-json \
    --input-format stream-json \
    --verbose \
    --permission-mode bypassPermissions \
    --disallowedTools AskUserQuestion \
    --resume <session_id>
  ```
* **实现伪代码（TypeScript）**：
  ```typescript
  import { spawn } from 'node:child_process';
  import readline from 'node:readline';

  export class ClaudeBackend implements AgentBackend {
    readonly provider = 'claude';

    async execute(prompt: string, opts: ExecOptions): Promise<AgentSession> {
      const args = [
        '-p',
        '--output-format', 'stream-json',
        '--input-format', 'stream-json',
        '--verbose',
        '--permission-mode', 'bypassPermissions',
        '--disallowedTools', 'AskUserQuestion', // 禁用交互式提问，防止后台卡住
      ];

      if (opts.resumeSessionId) {
        args.push('--resume', opts.resumeSessionId);
      }

      const child = spawn('claude', args, {
        cwd: opts.cwd,
        env: { ...process.env, ...opts.env },
        stdio: ['pipe', 'pipe', 'pipe'],
      });

      // 1. 通过 stdin 向 Claude 写入 prompt 输入帧
      const inputPayload = JSON.stringify({
        type: 'user',
        message: { role: 'user', content: prompt }
      }) + '\n';
      child.stdin.write(inputPayload);
      child.stdin.end();

      // 2. 逐行读取 stdout 上的 JSON 数据流
      const rl = readline.createInterface({ input: child.stdout });
      let seq = 0;

      async function* generateMessages(): AsyncIterable<TaskMessage> {
        for await (const line of rl) {
          if (!line.trim()) continue;
          const event = JSON.parse(line);
          
          if (event.type === 'assistant' && event.message?.content) {
            for (const part of event.message.content) {
              if (part.type === 'text') {
                yield {
                  id: generateUUIDv7(),
                  taskId: '...',
                  seq: seq++,
                  type: 'text',
                  content: part.text,
                  createdAt: new Date().toISOString(),
                };
              } else if (part.type === 'tool_use') {
                yield {
                  id: generateUUIDv7(),
                  taskId: '...',
                  seq: seq++,
                  type: 'tool_use',
                  tool: part.name,
                  callId: part.id,
                  input: part.input,
                  createdAt: new Date().toISOString(),
                };
              }
            }
          }
        }
      }

      return {
        messages: generateMessages(),
        interrupt: async () => {
          child.kill('SIGTERM');
        },
        result: new Promise((resolve) => {
          child.on('close', (code) => {
            resolve({ status: code === 0 ? 'completed' : 'failed', output: '' });
          });
        })
      };
    }
  }
  ```

---

#### 模式 B：常驻服务协议模式（JSON-RPC App-Server）—— 以 OpenAI Codex 为代表

Codex 提供了专为平台集成设计的长寿命常驻架构 `codex app-server`，Daemon 与其通过双向标准 I/O 走严格的 JSON-RPC 2.0 协议交互。

* **子进程启动命令**：
  ```bash
  codex app-server --listen stdio://
  ```
* **生命周期握手与交互时序**：
  1. `--> {"jsonrpc":"2.0","id":1,"method":"initialize","params":{...}}`
  2. `<-- {"jsonrpc":"2.0","id":1,"result":{"capabilities":{...}}}`
  3. `--> {"jsonrpc":"2.0","id":2,"method":"thread/start"}` (若是续接，则为 `thread/resume`，带上之前的 `thread_id`)
  4. `<-- {"jsonrpc":"2.0","id":2,"result":{"thread_id":"th_abc123"}}`
  5. `--> {"jsonrpc":"2.0","id":3,"method":"turn/start","params":{"thread_id":"th_abc123","input":[{"type":"text","text":prompt}]}}`
  6. `<-- 收到服务端主动推送事件 (Notification)：`
     - `item/started`: 开启文本生成或工具执行；
     - `item/completed`: 工具调用执行完毕，回填返回值；
     - `turn/completed`: 本轮生成完成，返回 Usage。
* **优雅取消与中断优势**：
  当用户在云端点击“停止生成”时，无需暴力 `SIGKILL` 杀死进程，只需发送打断指令：
  ```json
  {"jsonrpc":"2.0","id":99,"method":"turn/interrupt","params":{"thread_id":"th_abc123"}}
  ```
  Codex 将平稳收尾当前正在执行的步骤，并在 `turn/completed` 中完整结算并返回已消耗的 Token 数。

---

#### 模式 C：单次执行 + 日志转储恢复模式（One-shot Exec & Log Harvesting）—— 以 Antigravity (agy) 为代表

Google Antigravity CLI 的常规运行模式依赖 TTY 终端，在自动化服务环境中需以打印模式（`-p`）配合 `--output-format stream-json` 执行。

* **子进程启动配置**：
  ```bash
  agy -p "<prompt>" \
    --dangerously-skip-permissions \
    --output-format stream-json \
    --print-timeout 10m \
    --log-file /tmp/agy-exec.log \
    --conversation <session_id> \
    --add-dir <task_cwd>
  ```
* **核心解析与兜底机制**：
  1. **标准输出解析**：读取 stdout 输出的 JSON 事件行，捕获 `step_update` 中的状态变更（`state: "active" | "done"`），提取工具调用（如 `CommandLine` 对应 Shell 命令、`TargetFile` 对应编辑文件）。
  2. **会话恢复机制**：
     * `agy` 不会在 stdout 显式打印下一次恢复所需的会话 ID，但会在传入的 `--log-file` 中打出 glog 日志 `conversation=<uuid>`。
     * Daemon 运行时后台监控该临时 log 文件，通过正则检索提取出 UUID，作为 `sessionRecordId` 回传服务端保存。
  3. **空输出容错兜底（Empty-stdout Recovery）**：
     * 在某些边界情况下，Tool 已经执行完成且代码已修改，但 stdout 最终没有返回文字内容。
     * 适配器在进程退出后，主动检测 stdout 长度；若为空，则读取 `~/.gemini/antigravity-cli/brain/<conversation-id>/` 下持久化的 `transcript.jsonl`，提取最后的 `PlannerResponse` 作为助理答复，避免用户看到空白结果。

---

## 6. 本地工作区与上下文准备机制

为了保证代码执行安全、多任务不冲突，本地 Daemon 执行前必须做好**上下文隔离（Execution Environment Isolation）**：

### 6.1 Git Worktree 隔离与缓存池
* **问题**：如果直接在用户日常开发的本地主分支目录中执行 Agent，Agent 的 `git checkout`、`git stash` 或直接修改会瞬间破坏用户正在编辑的代码。
* **解法：基于 Bare Clone 的 Worktree 模式**：
  1. Daemon 维护本地 Git 缓存池（`~/.multica/repocache/`），按仓库 URL 进行增量 Fetch；
  2. 针对每一个 Task，从缓存池以 `git worktree add` 创建一个**完全独立的临时目录**（如 `/tmp/multica-tasks/task-abc123/`）；
  3. Agent 在该临时目录下自由读写、运行构建测试；
  4. 任务结束时自动提交并 Push 为专属分支（如 `multica/issue-123-fix`），随后 `git worktree remove` 销毁临时目录，对用户当前打开的本地工程毫无干扰。

### 6.2 动态上下文文件注入
在启动子进程前，Daemon 会根据 Provider 的特性，在临时工作目录下动态生成上下文指引文件：
* 对 Claude Code：生成工作区根目录的 `CLAUDE.md`；
* 对 Codex / 通用 Agent：生成根目录 `AGENTS.md`；
* **注入内容规范**：
  - 任务目标描述（来自 Issue 内容或 Chat Prompt）；
  - 本地可用专属 CLI 工具说明（如可通过 `multica issue comment add` 发送结构化通知）；
  - 本地环境代码规范（Lint / Test 规则）。

### 6.3 临时鉴权控制（Task-Scoped Token）
* Daemon 进程持有用户的主 Token（长期有效）。
* 但 Daemon 在为 Agent 子进程注入环境变量时，**绝不直接传递主 Token**。
* 云端在派发 Task 时，会签发一个有效期仅为任务执行窗口（如 1 小时）的 **Task-Scoped Token**，限定其仅能操作当前任务所属的单个 Issue/分支资源，大幅降低代码执行漏洞导致的越权风险。

---

## 7. 进程生命周期与稳定性保障

### 7.1 进程组树杀灭（Process Group Killing）
在 Linux/macOS 环境下，Agent CLI 常常会通过子进程调起编译工具链（如 `npm run dev`、`cargo build`、`python server.py`）。
* 若仅对顶层 CLI 进程发送 `kill(pid)`，该进程退出后，其派生的子命令将成为**孤儿进程**滞留在后台，霸占端口和内存。
* **防御设计**：
  - 启动子进程时开启 `setsid`（或 Node.js 的 `detached: true`），创建独立的 **Process Group**；
  - 终止时通过对进程组负 PID 发送信号（`process.kill(-pgid, 'SIGTERM')`），级联终止所有后代孙进程。

### 7.2 双看门狗机制（Dual Watchdog）
为防止 Agent 在本地陷入死循环或无响应挂起，设置两组互斥的时钟维度：
1. **空闲看门狗（Idle Watchdog）**：
   * 监控 Agent 是否长时间静默。若连续 10 分钟既无 stdout 事件产生、也无 CPU/磁盘活动，视为 Agent 挂起，主动触发任务取消并告警。
2. **工具运行豁免看门狗（Tool Watchdog）**：
   * Agent 处于 `tool_use: active` 状态（例如执行耗时极长的单元测试套件或 Docker 镜像拉取）时，自动休眠 Idle Watchdog，给予更宽松的耗时上限（如 30 分钟），避免将正在努力工作的子任务误杀。

---

## 8. 生产级深度实战：十大核心坑点与避坑指南 (Critical Pitfalls & Hard-learned Lessons)

在实际工程落地过程中，以下 10 个陷阱具有极高的隐蔽性和破坏力，若未提前防范，会导致系统在上线后遭遇神秘崩溃、卡死或数据损毁。

### 坑点 1：PostgreSQL NUL 字节截断导致整批上报事务回滚
* **现场现象**：Agent 偶尔执行了一条 `cat binary_file` 或在 Windows 环境下跑了输出 UTF-16 控制台信息的命令，随后该任务在前端卡死，状态无法推进，服务端报错 `unsupported Unicode escape sequence \u0000`。
* **底层根因**：PostgreSQL 的 `text` 和 `varchar` 字段类型在底层由 C 语言以空字符（`\0`）结尾的字符串实现，因此**严禁写入任何包含 NUL（`\u0000`）的字符**。如果 Daemon 聚合了 32 条消息在一个 Batch 中批量插入，只要其中一条工具输出带有一个 NUL 字节，整条 SQL 事务会立即报错回滚，整批流式事件全部丢失。
* **避坑解法**：在数据入库前必须设立深度递归清洗过滤器：
  ```typescript
  export function sanitizeForPostgres(str: string): string {
    if (!str) return str;
    return str.replace(/\0/g, ' '); // 将 NUL 字符替换为普通空格
  }
  ```

### 坑点 2：普通 `kill(pid)` 造成的孤儿僵尸进程泄露
* **现场现象**：任务被用户取消或者超时被终止后，开发者的笔记本风扇狂转、本地开发端口（如 3000/8080）被长期占用，`ps aux` 发现大量脱离父进程的 `node`、`python` 或 `gcc` 僵尸进程。
* **底层根因**：Node.js/Go 的默认 `process.kill()` 或 `cmd.Process.Kill()` 只向目标主进程发送信号。现代 Agent CLI 都会派生深层子进程（如 `claude -> bash -> npm test -> jest`）。杀掉父进程后，子孙进程被操作系统的 `init` (PID 1) 接管收养，继续留在后台狂吃 CPU 和内存。
* **避坑解法**：
  1. 启动子进程时创建独立进程组（POSIX `setsid`，Node.js 设置 `detached: true`）；
  2. 终止时**必须向负 PID 发送信号**（例如 `process.kill(-pgid, 'SIGTERM')`），迫使操作系统信号向整个进程树广播；
  3. Windows 系统下则需通过 `taskkill /F /T /PID <pid>`（`/T` 表示终止子进程树）。

### 坑点 3：非交互环境下的交互式提问（AskUserQuestion）静默死锁
* **现场现象**：Claude Code 运行到一半突然卡住，没有报错，也不继续输出任何文本，直到 10 分钟后触发超时失败。
* **底层根因**：Claude Code 内置了名为 `AskUserQuestion` 的交互式工具（当模型对需求不确定时，会主动在终端抛出选项让用户敲键盘确认）。在 Daemon 的后台管道运行环境下（非交互式 TTY），标准输入不会响应键盘输入，CLI 会永远卡在等待用户答复的死循环中。
* **避坑解法**：在启动 Claude Code 时，**必须显式增加参数屏蔽交互式工具**：
  ```bash
  --disallowedTools AskUserQuestion
  ```
  引导 Agent 在遇到不确定时通过生成回复文本或提交 issue 评论来询问，而非卡死终端。

### 坑点 4：Antigravity (agy) 1.0.14+ 空 stdout 幽灵现象与逆向回溯恢复
* **现场现象**：Agent 成功修改了本地文件、跑通了测试，控制台日志也显示 Exit Code 为 0，但网页端最终答复显示为“空白”，用户以为任务失败。
* **底层根因**：Antigravity 打印模式在某些特定版本中存在已知缺陷：当它完成了工具调用并得出结论时，偶尔会出现 `PlannerResponse without ModifiedResponse`，导致 stdout 未输出任何最终字符直接退出。
* **避坑解法**：建立**逆向落盘日志捕获机制（Log Harvesting）**：
  - 启动时传入 `--log-file /tmp/multica-agy.log`；
  - 进程退出时，若发现 stdout 收集到的文本长度为 0，适配器自动去读 `~/.gemini/antigravity-cli/brain/<conversation-id>/transcript.jsonl`，逆向扫描最后一条包含有效内容的回复并回填，化解空白答复。

### 坑点 5：单字单发上报造成的 DB 连接池耗尽与死锁
* **现场现象**：单人测试系统非常顺畅，一旦 3~5 个人同时在网页上和本地 Agent 聊天，云端 API 出现大量 500/504，PostgreSQL 数据库 CPU 冲到 100%，连接池全部被占满。
* **底层根因**：LLM 吐字速度在 30~80 tokens/秒，单轮回答产生数百次细碎更新。如果 Daemon 每次接收到 token 就发一个 HTTP 请求入库，会导致巨量的微小数据库事务。在 PostgreSQL 中，每个事务提交（`IO:XactSync`）都要强刷磁盘日志，极易引发写入排队和连接饥饿。
* **避坑解法**：
  - **Daemon 本地微批缓冲**：设置 100ms ~ 200ms 或 32 条消息的时间/数量混合触发器（Batch Buffer）；
  - **服务端单 SQL 批量落库**：使用 PostgreSQL 的原生数组语法，通过单条 SQL 批量插入整批消息（避免在循环中执行多次 INSERT）。

### 坑点 6：网络瞬间抖动导致的“双重认领”（Double Claim）与并发冲突
* **现场现象**：一个任务偶发被拉起了两遍，或者在多设备绑定同一工作区时，两个本地机器同时修改同一个分支造成代码冲突。
* **底层根因**：WebSocket 偶发瞬断时，Daemon 的重连逻辑可能会重新发起 HTTP 兜底轮询认领；如果前一次认领请求已被服务端处理但响应在网络中丢失，重试的认领请求会造成“双跑”。
* **避坑解法**：
  - 数据库状态机采用行级悲观锁与状态前置断言：
    ```sql
    UPDATE agent_task 
    SET status = 'dispatched', runtime_id = $1, dispatched_at = NOW()
    WHERE id = $2 AND status = 'queued';
    ```
  - 只有受影响行数 `RowsAffected == 1` 时才算认领成功，若已被领走则立即返回失败，杜绝并发竞争。

### 坑点 7：看门狗误杀长时间运行的工具任务（Idle vs Tool Watchdog）
* **现场现象**：Agent 本地执行 `docker build` 或安装依赖（`mvn clean install`）需要 5 分钟，期间没有频繁产生终端日志输出，结果被守护进程当作“无响应卡死”强行杀掉。
* **底层根因**：单一时钟维度的超时机制无法区分“Agent 真的死锁”与“Agent 正在等待耗时工具执行”。
* **避坑解法**：设计**双重自适应看门狗**：
  - **常规 Idle Watchdog**：仅在 Agent 自主推理或思考阶段生效（如 10 分钟静默判定超时）；
  - **Tool Watchdog 状态豁免**：一旦收到 `tool_use: active` 事件，系统将挂起 Idle Watchdog，切换到针对工具运行的超长预算时钟（如 30~60 分钟），直到捕获到对应的 `tool_result` 再恢复正常监控。

### 坑点 8：跨平台 Windows 路径与沙箱陷阱
* **现场现象**：系统在 macOS/Linux 上一切正常，部署到 Windows 用户机器上后，找不到命令、Git 缓存锁死报错。
* **底层根因**：
  1. Windows 路径包含反斜杠（`\`），在 JSON 序列化与 Shell 字符串拼接中极易发生双重转义导致路径丢失；
  2. Windows 下如果多个由 Git Bash 启动的进程共享默认的 `/tmp` 目录，会导致跨进程文件锁冲突无法清除。
* **避坑解法**：
  - 内部传输中一律规范化为 POSIX 风格的 `/` 路径；
  - Windows 环境下为每个独立任务分配专用的临时目录，并在任务结束后显式执行句柄解锁和 GC 回收。

### 坑点 9：多轮对话上下文迷失与 Token 膨胀
* **现场现象**：在网页端聊到第三轮时，本地 Agent 好像把前面的内容全忘了，或者每次提问都越来越慢，Token 消耗呈指数级上升。
* **底层根因**：如果每一轮都把之前的所有聊天记录拼在 Prompt 里重新喂给 CLI，不仅极快冲破上下文窗口限制，还会丧失本地 CLI 原生的会话持久化能力。
* **避坑解法**：必须充分利用 Agent 底层的 Native Session Pointer：
  - Claude Code 传入 `--resume <session_id>`；
  - Codex 传入 `thread/resume` 并带上 `thread_id`；
  - 只有在会话被主动重置（Reset）或找不到旧指针时，才走冷启动重装上下文路径。

### 坑点 10：Worktree 共享 Git 目录并发写冲突与危险权限逃逸
* **现场现象**：用户在本地终端自己执行 `git commit` 时突然报错 `fatal: Unable to create '.git/index.lock': File exists`。
* **底层根因**：如果 Agent 直接在用户当前打开的项目根目录下做修改，会与用户的日常本地操作发生严重的索引冲突。如果赋予了过宽的环境变量（如直接注入用户的生产云平台 AccessKey），一旦 Agent 执行了有缺陷的第三方脚本，极易导致敏感信息泄漏。
* **避坑解法**：
  - **Git 存储分离**：使用基于独立 Bare 仓库的 `git worktree add` 机制，其所有的临时提交和分支修改都在完全隔离的独立文件夹中发生；
  - **最小特权原则**：环境变量中坚决不出现用户的长效 Token，统一由云端动态发放针对当前任务的只读/单资源写权限 Token（Task-Scoped Token）。

---

## 9. 总结与自研落地路线图

实现一套生产级“云端调度 + 本机 Agent 执行”协同系统，核心在于**厘清控制平面（Control Plane）与数据平面（Data Plane）的边界**：

```
[云端控制面]                               [本地数据与执行面]
WebSocket Hub / 任务队列        ──(唤醒)──>  Daemon 信号量流控
原子状态机 (CAS / Skip Locked)  <──(认领)──  本地任务认领器
                                           │
                                           ├──> Git Worktree 隔离目录准备
                                           ├──> 动态生成 CLAUDE.md / AGENTS.md
                                           └──> 多协议适配器拉起 CLI (PGID 隔离)
                                                    │
                                                    ▼
批量落库 (单SQL) & EventBus 广播 <──(微批上报)── 100ms 聚合缓冲 + 单调 seq
         │
         ▼
Web 前端按 seq 增量重组渲染
```

遵循以上设计方案与避坑规范，可彻底解决内网穿透难题、多平台异构 Agent 适配难题与高并发流式写入压力，打造出稳定可靠的本地 AI Agent 调度中枢。

---

## 10. 业务场景驱动的技术选型方案对比与落地决策 (Architecture Trade-offs & Scenario Decision Matrix)

### 10.1 选型背景：是否必须持久化对话记录？

在系统落地初期，许多架构师常有此疑问：**“既然调用的是用户本地的 Agent，用户最关心的终归是产出的代码分支或任务结论，中间对话记录到底有没有必要保存？”**

**技术本质上，对话记录是否入库并非硬性技术约束，而是“用户体验/排障可解释性”与“存储负载/实现复杂度”之间的业务权衡**：
* **如果只看结果**：用户面临的是长达数分钟的“黑盒”等待，一旦失败缺乏排错线索，刷新页面也会导致状态丢失；
* **如果全量记录**：系统需要承担高频微批写入的架构复杂度和持续增长的存储开销。

针对不同团队规模、资源预算与业务场景，我们梳理出 **四大典型演进技术方案**：

---

### 10.2 四大方案深度拆解

```
                                  【对话流式数据处理决策树】
                                               │
                                  是否需要用户实时看到流式打字与步骤？
                                  ├── 否 ──────► 【方案三：粗粒度进度心跳模式】(黑盒极简)
                                  │
                                  └── 是
                                       │
                                  中间对话记录与过程是否需要持久化入库？
                                  ├── 否 ──────► 【方案二：纯内存中继模式】(轻量优选, DB零负担)
                                  │
                                  └── 是
                                       │
                                  数据是否允许留在云端集中式存储？
                                  ├── 否 (强隐私合规) ──► 【方案四：本地优先 + 云端按需拉取】
                                  └── 是 (企业级协同) ──► 【方案一：全量事件持久化方案】
```

#### 方案一：全量事件持久化方案（Full Stream Persistence）—— 标准企业级协同方案
* **实现机制**：
  * Daemon 将捕获的 Agent 思考过程、文本增量及工具执行全量微批聚合（100ms 窗口）；
  * 云端完整写入 `chat_session`、`chat_message`、`agent_task`、`task_message` 四张表；
  * 前端通过 EventBus 监听广播实时更新，刷新页面后从数据库按 `seq` 重新拉取完整重播。
* **优势**：
  * **极致可观察性**：Agent 的每一步推理、每条 Shell 指令及执行输出一目了然；
  * **容灾韧性强**：用户任意刷新浏览器、断网重连、或在不同设备（手机/电脑）切换，都能无缝恢复全量交互现场；
  * **审计合规**：满足企业对 AI 自动提交代码的全生命周期审查与回溯要求。
* **劣势**：
  * 对数据库吞吐要求较高（必须实现 Micro-Batching 与单 SQL 数组插入优化）；
  * 数据库存储空间随任务量持续线性上涨（需定期配合冷热数据归档 TTL 策略）。
* **适用场景**：企业级团队研发协同平台、复杂 Bug 自动修复系统、需要人机紧密协同（Human-in-the-Loop）的工程平台。

---

#### 方案二：纯内存流式中继方案（Ephemeral Streaming + Result-Only DB）—— 推荐轻量级/中小型方案
* **实现机制**：
  * Daemon 依然实时抓取 Agent 的 stdout 文本流和 Tool 事件并上报给服务端；
  * **核心改造点**：服务端接收到后**完全不写入 PostgreSQL（废弃 `task_message` 表，只写内存）**；
  * 服务端仅通过 Redis PubSub 或内存通道将事件中继推给当前在线的 Web 前端，实时渲染打字机动画；
  * 任务结束时，Daemon 向服务端发起单次结算请求，写入最终产出：`{ status: "completed", branchName: "fix-login-bug", summary: "修复了登录超时Bug", usage: {...} }`；
  * 数据库仅保留 `chat_message`（用户 Prompt 和 Assistant 最终汇总回答）以及 `agent_task`（状态与分支产出）。
* **优势**：
  * **数据库负载直降 95% 以上**：彻底消除高频微小事务对数据库 CPU、连接池和 WAL 磁盘 IO 的冲击；
  * **保留极佳的用户视觉体验**：用户在网页交互时依然能实时看着 Agent 一个字一个字吐出回复、步骤卡片实时跳动；
  * **研发与运维成本极低**：无需处理 PostgreSQL 字符串清洗（NUL 截断）、复杂的数据库批量落库重试机制。
* **劣势**：
  * **中途刷新不可回放**：如果用户在 Agent 生成过程中刷新了网页，中间步骤动画会消失，只能等待最终结果返回；
  * **排错线索弱化**：如果任务执行失败，Web 端只能看到最终报错信息，详细命令步骤需用户自行到本地查看。
* **适用场景**：独立开发者工具、中小型团队内部开发提效平台、初期自研 MVP 验证阶段。

---

#### 方案三：粗粒度进度心跳方案（Progress Ping Only）—— 极简黑盒自动化方案
* **实现机制**：
  * Daemon 完全不解析、不上报 Agent 的大段文本细节和工具输出；
  * 仅在 Agent 经历关键生命周期阶段时，上报粗粒度的枚举进度：
    ```typescript
    type TaskProgress = 
      | { stage: 'PREPARING_WORKSPACE'; percent: 10; message: '正在检出工作区分支...' }
      | { stage: 'AGENT_CODING';        percent: 50; message: 'Agent 正在编写修改代码...' }
      | { stage: 'RUNNING_TESTS';       percent: 80; message: '正在执行本地单元测试...' }
      | { stage: 'COMPLETED';           percent: 100; message: '修改已提交，生成分支成功' };
    ```
  * 前端界面仅渲染一个步骤进度条（Stepper）与当前状态指示器，完成后展示 Git 分支与 PR 链接。
* **优势**：
  * 网络流量与服务器带宽消耗极小；
  * 服务端架构极度扁平，几乎无需维护流式中继总线。
* **劣势**：
  * 过程完全黑盒化，用户在等待的几分钟内缺乏细粒度掌控感；
  * 体验更接近传统异步 CI/CD 任务，而非交互式“对话协作”。
* **适用场景**：非对话式的纯自动化运维脚本触发、耗时明确的自动化测试修复流水线、批量后台任务。

---

#### 方案四：本地优先存储 + 云端按需拉取（Local-First & On-Demand Retrieval）—— 强隐私合规方案
* **实现机制**：
  * **全量数据本地化**：Agent 产生的全部流水、思考过程及详细日志完整保存在用户本地磁盘（例如 `~/.myagent/transcripts/{task_id}.jsonl`）；
  * 云端数据库仅保存任务元数据和最终结论（无任何代码或过程文本）；
  * **按需反向拉取**：网页默认只展示任务状态和最终结果。若任务失败或用户需要排查问题，点击页面上的 **“查看运行调试日志”** 按钮；
  * 云端收到请求后，通过长连接通道向本地 Daemon 发起 `daemon:fetch_log` RPC，Daemon 按需将本地日志文件流式传输到云端并展示给用户。
* **工程复杂度大幅降低的核心优势（深度剖析 5 大减负项）**：
  1. **彻底消除数据库吞吐与存储生命周期复杂度（最大减负项）**：
     * **免去微批缓冲（Micro-batching）与单 SQL 数组批量拼装**：无需在 Daemon 写复杂的 100ms 计时器、32 条消息阈值聚合；无需在后端写复杂的 PostgreSQL 原生数组单语句拼装；
     * **彻底避开 PostgreSQL `\u0000`（NUL 字节）截断崩溃**：Agent 打印二进制或 Windows 控制台命令常包含 NUL 字符，既然不写入 Postgres `text/jsonb` 列，就**完全无需维护复杂的递归正则过滤器**，原始日志直接以文件流形式写在本地磁盘即可；
     * **免去海量分表归档与清理任务（TTL）**：一个月几万次任务不产生任何流水表垃圾，彻底省去了 PostgreSQL 分区表（`pg_partman`）、定时数据归档及 `VACUUM` 防表膨胀的繁重运维工作，云端数据库轻如鸿毛。
  2. **极大降低网络带宽与公网中继总线的吞吐复杂度**：
     * **避免公网带宽翻倍放大（Zero-Network Bandwidth Amplification）**：Agent 在本地跑单元测试或编译（`mvn test`、`npm run build`）常常产生 **数 MB 至数十 MB** 的庞大日志。全量上报方案下，这些日志必须全部走公网上传云端再广播给网页；而在方案四中，这些庞大日志**纯粹在本地 SSD 瞬间落盘（零公网流量消耗）**，只有用户显式点击排查时才产生局部的按需流量；
     * **免疫公网弱网丢包阻塞**：实时网络链路只传输几十字节的轻量状态跃迁，即使在高铁、咖啡厅等恶劣弱网环境下也不会因高频大流量上报引发 Socket 拥塞或重传死锁。
  3. **彻底免去前端“事件乱序重排与单调递增 seq”的状态机复杂度**：
     * 无需在 Daemon 和前端之间维护脆弱的单调递增 `seq` 排序状态机和前端重排 Buffer；
     * 按需拉取拿到的是任务结束后**已静态完结、天然有序的本地文件流**，前端直接开箱做静态高亮展示，不存在多包并发穿插的乱序边界问题。
  4. **极大降低数据合规、隐私泄露与法律审计复杂度（数据主权）**：
     * **云端完全免除“泄密责任”**：代码和命令执行流水全生命周期留在用户本地机器，云端“身无分文”，彻底满足金融、军工及大企业“代码与执行过程严禁上云”的硬性合规要求（如 GDPR、SOC2、本地数据主权）；
     * **免去云端高频敏感信息脱敏流水线（Redaction Pipeline）**：不需要在服务端每一帧数据经过时都跑几十个沉重的正则表达式来掩码 API Key 和私钥，节省大量云端 CPU 算力。
  5. **极大降低云端基础设施规模与运维成本（轻量化部署）**：
     * 支撑上百个并发 Agent，云端无需高配 Redis 集群与高 IOPS 数据库，一台最便宜的 **1核 1G 轻量服务器** 即可轻松胜任纯指令转发与状态记录；
     * 整体架构仅需增加一个极其简单的反向 RPC 指令（`daemon:fetch_log`）按需读取本地文件，投入产出比（ROI）极高。
* **劣势**：
  * **依赖机器在线**：如果用户本地电脑关机或 Daemon 离线，云端无法调取历史调试日志；
  * 需要设计反向大文件/日志分片拉取协议，实现链路稍长。
* **适用场景**：金融/医疗/军工等强隐私安全合规场景、开源自托管社区版、跨国跨地域弱网环境、对云端服务器成本极其敏感的轻量化项目。

---

### 10.3 四大方案综合对比决策矩阵

| 评估维度 | 方案一：全量事件持久化 | 方案二：纯内存流式中继 (推荐) | 方案三：粗粒度进度心跳 | 方案四：本地优先按需拉取 |
| :--- | :---: | :---: | :---: | :---: |
| **实时流式打字体验** | ⭐⭐⭐⭐⭐ (极致) | ⭐⭐⭐⭐⭐ (极致) | ⭐⭐ (仅进度条) | ⭐⭐⭐ (按需展示) |
| **页面刷新重放能力** | ⭐⭐⭐⭐⭐ (随时完整重构) | ⭐⭐ (刷新后仅保留最终结果) | ⭐⭐⭐ (恢复当前进度百分比) | ⭐⭐⭐⭐ (机器在线即可随时调取) |
| **故障分析与排错能力** | ⭐⭐⭐⭐⭐ (单步细粒度可查) | ⭐⭐ (依赖本地日志排错) | ⭐ (完全黑盒) | ⭐⭐⭐⭐⭐ (本地全量日志在线调取) |
| **数据库 IO 与存储开销** | 较重 (需微批与单SQL优化) | **极轻 (开销降低 95%+)** | **几乎为零** | **极轻 (仅存元数据)** |
| **数据隐私与合规安全** | 一般 (数据集中在云端) | 良好 (过程数据不落盘) | 良好 (不携带代码细节) | **最高 (核心数据绝不出本地)** |
| **系统实现复杂度** | 较高 | **中等 (ROI 极高)** | 极低 | 较高 (需实现反向文件拉取) |
| **代表落地产品形态** | Multica 企业版、Devin | **轻量级协同、个人自研平台** | 后台自动化构建机器人 | 军工/金融私有化、开源轻量客户端 |

---

### 10.4 落地选型决策建议

1. **如果你处于个人项目 / 团队自研 MVP 阶段（强烈推荐：方案二 纯内存中继）**：
   * **为什么选它**：开发量小，无需搭建复杂的批量落库与表维护机制；用户在前端发问时，完全能享受到打字机流式输出和 Tool 卡片翻转的高级质感；数据库没有任何性能压力。
2. **如果你在打造商业化 / 企业级研发协同平台（演进至：方案一 全量事件持久化）**：
   * **为什么选它**：企业客户对“可审计性”、“追溯代码变动由来”有硬性诉求；需在方案一的基础上配置 **TTL 淘汰策略**（如自动归档或删除 14 天前的 `task_message` 细粒度流水，但永久保留 `chat_message` 最终结论）。
3. **如果客户对代码安全性要求极高（演进至：方案四 本地优先）**：
   * **为什么选它**：用“过程不出本地”作为核心安全卖点，打破企业对代码上云的顾虑，同时在需要支持时通过按需反向通道解决排错问题。

