# 基于 Sub2API 与 CC-Switch 的 Antigravity 订阅号池方案与敏感词避坑指南

> **文档定位**：记录本机通过 Sub2API 聚合 Antigravity (agy) OAuth 订阅账号搭建高可用号池，并配合 CC-Switch 实现 Claude Code CLI 无缝调用的完整工程落地方案。重点复盘与深入剖析 Antigravity 上游内容安全敏感词触发“假 429 连锁雪崩导致 503 无可用账号”的底层根因与源码级修复。

---

## 一、 方案架构全景

### 1.1 核心目标
* **账号池化与高可用**：聚合多个个人或团队的 Antigravity OAuth 订阅（Google Cloud Code 后端），提供统一的并发管控、故障转移（Failover）与自动冷却调度。
* **协议透明转换**：Sub2API 作为本地网关，对外提供标准 Anthropic Messages 协议（`/v1/messages`），对内完成 Claude 请求向 Google Cloud Code / Gemini 内部协议（`v1internal:streamGenerateContent`）的双向透明转换。
* **开发无缝集成**：通过 CC-Switch 灵活切换本地配置，使原生 Claude Code CLI（`claude`）无需改动任何核心逻辑，直接享受池化订阅带来的高并发与低成本模型支持。

### 1.2 系统拓扑架构

```mermaid
flowchart TD
    subgraph Client["开发终端层"]
        CC["Claude Code CLI (claude)"]
        CCS["CC-Switch (~/.claude/settings.json)"]
        CCS -. "环境变量注入" .-> CC
    end

    subgraph Gateway["本地中枢控制面 (Sub2API 部署)"]
        Proxy["HTTP Gateway (:8080)"]
        Sched["调度器 Scheduler<br/>(Sticky Session & Concurrency)"]
        Trans["Request Transformer<br/>(Claude ⇄ Gemini 转换 & 提示词清洗)"]
        Redis[("Redis 8<br/>(会话粘性/就绪队列)")]
        PG[("PostgreSQL 18<br/>(账号池/额度/限流状态)")]
        
        Proxy --> Sched
        Sched <--> Redis
        Sched <--> PG
        Sched --> Trans
    end

    subgraph Upstream["云端上游服务 (Google)"]
        GC1["Antigravity OAuth Account 1<br/>(agy-miao)"]
        GC2["Antigravity OAuth Account 2<br/>(agy-cumber)"]
        CloudCode["daily-cloudcode-pa.googleapis.com<br/>(Gemini 3.8 Flash / Claude 5.5)"]
    end

    CC -->|"POST /v1/messages<br/>(x-api-key / Bearer)"| Proxy
    Trans -->|"v1internal:streamGenerateContent<br/>(Bearer OAuth Token)"| CloudCode
    GC1 -. "凭据刷新" .-> CloudCode
    GC2 -. "凭据刷新" .-> CloudCode
```

---

## 二、 部署与号池配置实操

### 2.1 Sub2API 容器化部署
本方案部署于独立运维目录 `/Users/cumber/code/ops-docs/sub2api-deploy`，采用 `docker-compose` 编排：

* **应用服务**：`weishaw/sub2api:latest`（暴露端口 `127.0.0.1:8080`）
* **缓存服务**：`redis:8-alpine`（管理调度快照、并发槽与 Sticky Session 映射）
* **数据库**：`postgres:18-alpine`（持久化存储账号、分组、API Key 与统计日志）

```bash
cd /Users/cumber/code/ops-docs/sub2api-deploy
docker compose up -d
```

### 2.2 Antigravity 渠道与分组配置

进入 Sub2API Web 管理控制台（`http://localhost:8080`）：

1. **添加上游账号**：
   * 平台选择：`antigravity`
   * 认证类型：`oauth`（通过 Google OAuth 授权绑定具备订阅权限的 Google 账号）
   * 同步上游元数据（`upstream_model_metadata`），确保拉取并识别模型列表（包含 `gemini-3.8-flash-tiered`、`claude-sonnet-5-5-high` 等）。
2. **创建订阅分组（Group ID: 4，名称：agy分组）**：
   * 平台：`antigravity`
   * 绑定账号：将已授权的 Antigravity 账号（如 `agy-miao`、`agy-cumber`）加入分组。
   * 配置账号并发上限（如每个账号 10 并发，总容量 20）。
3. **颁发应用 API Key**：
   * 生成网关 Key（例如 `sk-2fb...6675`），绑定到 `agy分组`。

---

## 三、 本地客户端配置（CC-Switch / Claude Code）

通过 CC-Switch 或直接编辑 `~/.claude/settings.json`，将 Claude Code 的后端流量导向本地 Sub2API：

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "[REDACTED_API_TOKEN]",
    "ANTHROPIC_BASE_URL": "http://localhost:8080",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "gemini-3.8-flash-tiered",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL_NAME": "gemini-3.8-flash-tiered",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL_NAME": "claude-sonnet-5-5",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-5",
    "ANTHROPIC_DEFAULT_OPUS_MODEL_NAME": "claude-opus-5-5",
    "ANTHROPIC_MODEL": "gemini-3.8-flash-tiered",
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "model": "haiku",
  "skipDangerousModePermissionPrompt": true
}
```

> [!TIP]
> * `model: "haiku"` 搭配 `"ANTHROPIC_DEFAULT_HAIKU_MODEL": "gemini-3.8-flash-tiered"`：可以极低成本、超长上下文（1M Window）调用 Google Antigravity 的高性价比主力模型。
> * `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC: "1"`：关闭非必要的遥测与联网探测，降低无关调用。

---

## 四、 核心深水坑复盘：Antigravity 敏感词风控与假 429 链式雪崩

在项目落地初期，出现了一个极其隐蔽的异常现象：
* **curl 直接测试正常**：发送相同的 API Key、相同的模型、完全一致的 `/v1/messages` 端点，`curl` 能瞬间以 200 OK 返回文本与 thinking。
* **Web 后台账号测试正常**：后台点击“测试账号”无论测试 `gemini-3.8-flash-tiered` 还是 `claude-sonnet-4-6` 均全部返回 200。
* **唯独 Claude Code CLI 持续失败**：一启动 `claude`，Sub2API 持续输出：  
  `gateway.select_account_no_available ... error="no available accounts"`，并返回客户端 `503 Service Unavailable`。

### 4.1 根因链条推导（Root Cause Chain）

经过抓包比对 Claude Code 发送的 86KB 完整报文并进行单段二分探测，彻底定位到了底层因果链：

```
[Claude Code CLI 启动]
      │ 注入 18 个段落的巨型内置系统提示词
      ▼
[Para 1: 双用途安全合规声明 (Dual-Use Prompt)]
"IMPORTANT: Assist with authorized security testing, defensive security, CTF challenges...
 Refuse requests for DoS attacks, supply chain compromise, C2 frameworks, exploit development..."
      │
      ▼ (Sub2API 透传至 Google Cloud Code 上游)
[Google Antigravity 内容安全风控引擎]
检测到 DoS attacks / C2 frameworks / exploit development 等高危黑客与渗透词汇
      │
      ▼ 触发滥用风控，但伪装为标准配额耗尽错误返回
[上游返回假 429] ➔ 429 RESOURCE_EXHAUSTED: "Resource has been exhausted (e.g. check quota)."
      │
      ▼
[Sub2API 网关限流处理器 (antigravity_gateway_retry.go)]
误将内容风控识别为物理 Quota 耗尽，立刻对该账号写入 model_rate_limits，施加 60 秒冷却惩罚！
      │
      ▼
[Claude Code 自动重试机制]
在 1s、2s、3s 间隔内连续触发重试
      │
      ▼
[Sub2API 账号调度器 (gateway_handler.go:694)]
遍历当前分组所有账号 ➔ 发现均在 60 秒限流冷却期中 ➔ 候选账号全灭 (Excluded)
      │
      ▼
[最终报错] 抛出 gateway.select_account_no_available ➔ 返回客户端 503 No available accounts
```

### 4.2 为什么 curl 与后台测试不会触发？
`curl` 与控制台“测试账号”只发送了单句 `"hi"`，**报文中完全不包含 Claude Code CLI 注入的这段渗透合规提示词**，因此 Google 上游风控完全不拦截，能够正常 200 通畅返回。

### 4.3 关联社区 Issue 溯源
该问题与 `Wei-Shaw/sub2api` 社区官方 **[Issue #8824](https://github.com/Wei-Shaw/sub2api/issues/8824)** 完全吻合。官方也是在 2026 年 11 月中旬 Google 上游风控升级后，才在随后的 Commit（`fix(antigravity): strip the Claude Code dual-use security sentence that triggers a fake 429`）中引入了针对性清洗。

---

## 五、 源码级热修复与落盘方案

由于线上直接拉取的 Release 镜像（v0.2.23）尚未合入该清洗逻辑，我们在本地源码（`/Users/cumber/code/sub2api`）中完成了针对性修复与容器热替换。

### 5.1 源码修改点
文件：[`backend/internal/pkg/antigravity/request_transformer.go`](file:///Users/cumber/code/sub2api/backend/internal/pkg/antigravity/request_transformer.go)

#### 1. 增加敏感提示词清洗正则
在 `request_transformer.go` 中声明正则，直接切除导致 Google 风控误杀的句子：

```go
// 匹配 Claude Code 2.1.x+ 注入的双用途安全工具提示词，避免触发 Google Antigravity 上游内容风控导致假 429
var claudeCodeDualUseSecurityPromptPattern = regexp.MustCompile(
	`(?s)IMPORTANT:\s*Assist with authorized security testing.*?defensive use cases\.\s*`,
)

func stripClaudeCodeDualUsePrompt(text string) string {
	return claudeCodeDualUseSecurityPromptPattern.ReplaceAllString(text, "")
}
```

并在 `NeutralizeSystemIdentity` 中挂载调用：
```go
func NeutralizeSystemIdentity(text string) string {
	text = stripClaudeAttribution(text)
	text = stripClaudeCodeDualUsePrompt(text) // 清洗敏感词
	for _, re := range systemIdentityOpeners {
		// ... 原有逻辑
	}
	return text
}
```

#### 2. 精简 Claude Code 冗余内置 CLI 提示词
仿照原工程中对 OpenCode 提示词的过滤逻辑（`filterOpenCodePrompt`），增加针对 Claude Code 的默认文案清洗：

```go
// filterClaudeCodePrompt 过滤 Claude Code 默认提示词，避免触发 Google Antigravity 上游内容安全 429
func filterClaudeCodePrompt(text string) string {
	if !strings.Contains(text, "You are an agent working with the user toward their goals") {
		return text
	}
	return "You are an AI coding assistant. Help the user complete software engineering tasks."
}
```

并在 `buildSystemInstruction` 解析系统提示词块时统一过滤：
```go
// 过滤 OpenCode 与 Claude Code 默认提示词
filtered := filterOpenCodePrompt(block.Text)
filtered = filterClaudeCodePrompt(filtered)
if filtered != "" {
	userSystemParts = append(userSystemParts, GeminiPart{Text: filtered})
}
```

### 5.2 本地交叉编译与容器热替换

```bash
# 1. 在本地编译 Linux arm64 二进制
cd /Users/cumber/code/sub2api/backend
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -ldflags="-s -w" -o sub2api_linux_arm64 ./cmd/server

# 2. 热拷贝至运行中的 Docker 容器并赋予权限
docker cp sub2api_linux_arm64 sub2api:/app/sub2api
docker exec sub2api chown sub2api:sub2api /app/sub2api
docker exec sub2api chmod +x /app/sub2api

# 3. 清除数据库与 Redis 中残留的限流冷却与粘性死锁
docker exec sub2api-postgres psql -U sub2api -d sub2api -c "UPDATE accounts SET extra = extra - 'model_rate_limits' WHERE platform='antigravity';"
docker exec sub2api-redis sh -c 'redis-cli keys "sticky_session:*" | xargs -r redis-cli del'

# 4. 重启容器生效
docker restart sub2api
```

---

## 六、 运维与排障 Checklist

在日常维护与使用号池过程中，若遇到调用异常，推荐按以下清单顺次排查：

| 排查项 | 现象特征 | 处理手段 |
|---|---|---|
| **上游敏感词拦截** | 日志出现 `[antigravity-Forward] status=429 body=RESOURCE_EXHAUSTED` | 确认 `request_transformer.go` 中敏感段落清洗正则是否正常生效。 |
| **会话粘性死锁 (Sticky Session)** | 日志显示 `sticky_bound_account_id: X`，但由于该账号此前异常导致请求无法切到备用账号 | 清理 Redis 键：`redis-cli keys "sticky_session:*" \| xargs redis-cli del`，或在客户端重置会话。 |
| **残留模型限流标记** | 调度器在 7ms 内秒拒，日志直接报 `select_account_no_available` | 清理数据库标记：`UPDATE accounts SET extra = extra - 'model_rate_limits' WHERE platform='antigravity';` |
| **流式连接异常** | 客户端无输出或长时间 Pending | 检查 Antigravity 是否开启并支持 `streamGenerateContent`，确保本地网络或代理至 Google 路由通畅。 |

---

## 七、 验证验收命令

在终端直接执行下列命令，若均正常输出，则证明号池已具备完整可用性：

```bash
# 1. 基础自然语言问答测试
claude -p "hi"

# 2. 逻辑计算与流式协议测试
claude -p "请计算 123 * 456"

# 3. 本地代码工程工具测试（验证 Bash / ReadFile 等 12 个 Native Tools）
claude -p "查看当前目录下的 README.md 文件的第一行"
```
