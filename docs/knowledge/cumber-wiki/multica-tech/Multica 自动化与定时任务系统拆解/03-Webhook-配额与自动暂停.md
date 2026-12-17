# 03 · Webhook、配额与自动暂停

> 本篇回答：外部事件为什么先持久化再执行？配额如何避免并发超扣？持续失败的自动化如何被保护性暂停？

[返回总览](README.md) · 上一篇：[Autopilot](02-Autopilot.md)

## 1. Webhook 是独立可靠性子系统

外部 Webhook 会遇到重复投递、无效签名、超大 Body、发送方超时和服务进程崩溃。收到 HTTP 请求后直接创建 Agent Task，会把这些问题全部带进执行面。

Multica 将“接收事实”和“业务执行”拆开：

```mermaid
sequenceDiagram
    participant P as 外部 Provider
    participant H as Webhook Handler
    participant DB as PostgreSQL
    participant W as Delivery Worker
    participant A as Autopilot Dispatch

    P->>H: POST payload + delivery ID + signature
    H->>H: body limit / JSON / provider / dedupe / HMAC
    H->>DB: 持久化 delivery
    H->>DB: 幂等 admit / 复用 autopilot_run
    H-->>P: accepted / skipped
    W->>DB: SKIP LOCKED 拉取 delivery + lease
    W->>A: 完成 Issue / Task 副作用
    A->>DB: 更新 run 与 delivery 状态
```

**accepted 只表示已持久化并准入**，不表示 Issue/Task 已创建，更不表示 Agent 已完成。

Handler 顺序见 `server/internal/handler/autopilot_webhook.go:322`。

## 2. 接收边界

| 边界 | 当前设计 | 源码 |
|---|---|---|
| Body | 最大 256 KiB | `autopilot_webhook.go:33` |
| 去重 | 通用 `Idempotency-Key`，GitHub 等 provider 有投递 ID | Webhook Handler |
| 签名 | GitHub 兼容 HMAC-SHA256，常量时间比较 | `autopilot_webhook.go:246` |
| URL token | 本身是凭证，支持 rotate，完整 URL 按管理权限脱敏 | Trigger/API |
| 业务 ignored | 通常返回 200，避免发送方无意义重试 | Webhook Handler |
| 协议/安全错误 | 签名错误、限流、超大 Body 返回相应 4xx | Webhook Handler |

## 3. Delivery 与 Run 为什么都要存在

- **Delivery** 回答：平台收到了什么、如何去重、签名和响应是什么？
- **Run** 回答：这次自动化是否准入、创建了什么、执行结果是什么？

`webhook_delivery_id` 在 Run 上唯一关联，使并发准入和崩溃恢复可以复用同一 Run，见 `server/internal/service/autopilot.go:182`、`:255`。

重放会创建**新的 Delivery 和 Run**，不改写历史，也不参与原投递去重；仍在排队或签名失败的投递不能重放。

## 4. Worker：DB 队列，不是内存队列

常量见 `server/internal/handler/webhook_delivery_worker.go:29`：

| 参数 | 当前值 |
|---|---|
| Poll interval | 1 秒 |
| Concurrency | 4 |
| Max attempts | 5 |
| Lease | 约 2 分钟 |

实现要点：

- `FOR UPDATE SKIP LOCKED` 让多个 Worker 拉取不同 Delivery；
- 失败指数退避；
- 终态写入受 lease 保护，旧 Worker 不能覆盖接管者；
- 内存通知只降低延迟，进程重启后从 PostgreSQL 恢复。

需要继续验证的边界：两个恢复 Worker 同时观察到 run_only 的 `task_id=NULL` 时，唯一 Run 是否一定能推出唯一 root Task。不能把 Delivery/Run 唯一约束直接等同于所有下游副作用都唯一。

## 5. 配额：先预留，再按模式结算

配额不是简单计数器，它包含：

- Workspace period 的 used / reserved；
- 每次分发的 idempotency_key；
- reservation 状态；
- Run 与 reservation 的关联；
- 后台 reconciler 对过期或部分状态的结算。

Run 与 reservation 在锁定 Workspace/Period 行后原子创建，避免并发触发都看到“还有最后一个名额”，并防止调用重试重复扣额。

### 不同入口和模式的语义不同

| 场景 | 当前行为 |
|---|---|
| 定时触发配额耗尽 | Run 记 skipped，不让 Scheduler 因正常业务拒绝持续重试 |
| 手动 Run now 超额 | 返回 429 |
| Webhook 超额 | 业务 ignored，避免外部发送方无意义重试 |
| create_issue | 创建 Issue 时消费；后续 Agent 失败、取消或 Issue 删除不退款 |
| run_only | 成功启动才消费；失败或 skipped 释放预留 |

所以排障不能只问“为什么 used 没退回”，要先看执行模式和计量对象。create_issue 计量的是已交付的自动化工作，不只是成功完成的 Agent 运行。

## 6. 失败率自动暂停：高层断路器

Monitor 独立于 Scheduler，见 `server/cmd/server/autopilot_failure_monitor.go:64`。

| 条件/行为 | 当前设计 |
|---|---|
| 默认扫描间隔 | 24 小时 |
| 统计窗口 | 近 7 天 |
| 最小样本 | completed + failed ≥ 50 |
| 失败率阈值 | ≥ 90% |
| skipped / in-flight | 不进入分子或分母 |
| 暂停写入 | UPDATE 以 `status='active'` 为条件 |
| 通知与规则版本 | best effort |

它不是即时熔断，也不是单次 dispatch 的技术重试。它防止配置错误在每个周期持续消耗 Task、Token 和通知。

## 7. 与调度层的关系

```mermaid
flowchart LR
    Trigger["计划 / Webhook / 手动"]
    Admission{"业务准入"}
    Skipped["skipped / ignored / 429"]
    Reserve["Run + quota reservation"]
    Dispatch["Issue / Task 分发"]
    Monitor["失败率 Monitor"]
    Pause["Autopilot paused"]

    Trigger --> Admission
    Admission -->|"暂停 / 配额 / 离线等"| Skipped
    Admission -->|"允许"| Reserve --> Dispatch
    Dispatch --> Monitor --> Pause
    Pause -.阻断后续准入.-> Admission
```

观测时至少分开：

1. 请求是否收到；
2. Delivery 是否持久化；
3. Run 是否准入；
4. 配额是否预留/消费；
5. Issue/Task 是否创建；
6. Agent 是否完成；
7. 失败率是否触发暂停。

---

上一篇：[02 · Autopilot](02-Autopilot.md) · 下一篇：[04 · Issue Wakeup](04-Issue-Wakeup.md)
