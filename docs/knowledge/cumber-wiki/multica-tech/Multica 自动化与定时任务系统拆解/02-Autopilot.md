# 02 · Autopilot：从一次 Cron 到一次业务运行

> 本篇回答：Cron 如何变成计划？为什么需要 planned_at？create_issue 与 run_only 有什么本质差别？Run 最终由谁闭环？

[返回总览](README.md) · 上一篇：[调度内核](01-调度内核.md)

## 1. 配置面与运行面

### 配置面

| 表 | 关键内容 | 设计要点 |
|---|---|---|
| `autopilot` | 标题、Runbook、执行方、项目、状态、执行模式 | Agent/Squad 多态执行方；active/paused/archived |
| `autopilot_trigger` | kind、enabled、Cron、timezone、Webhook、过滤、责任主体 | 一个 Autopilot 可有多个触发器 |
| `autopilot_rule_version` | 配置摘要与发布者 | 配置审计，不等于运行授权 |
| `autopilot_collaborator` | 管理协作者 | 管理配置不等于有权调用目标 Agent |
| `autopilot_subscriber` | Issue 创建后的通知对象 | 通知模板，不是每次运行独立配置 |

生成模型见 `server/pkg/db/generated/models.go:208`。

### 运行面

`autopilot_run` 关键字段见 `models.go:272`：

- `source`：schedule / manual / webhook / api；
- `status`：issue_created / running / completed / failed / skipped；
- `issue_id`、`task_id`：连接执行面；
- `planned_at`：定时业务幂等锚点；
- `webhook_delivery_id`：连接持久化 Webhook；
- `quota_reservation_id`：连接配额预留；
- `reason_code`、`failure_reason`：机器原因与人类诊断。

## 2. 定时 Job 与 scope

```text
job_name   = autopilot_schedule_dispatch
scope_kind = autopilot_trigger
scope_id   = trigger UUID
```

见 `server/internal/scheduler/jobs_autopilot.go:19`。

当前配置：

| 参数 | 值 |
|---|---|
| RunTimeout | 2 分钟 |
| StaleTimeout | 5 分钟 |
| Heartbeat | 30 秒 |
| MaxAttempts | 3 |
| RetryBackoff | 1 / 5 / 15 分钟 |
| AllowStaleReentry | true |

每轮从数据库筛选 enabled schedule trigger，且所属 Autopilot 为 active。暂停、归档或禁用后不需要清理内存 Timer，下一轮自然从 scopes 消失，见 `jobs_autopilot.go:165`。

该 Job 由 `PlansForScope` 接管计划，因此 `CatchUpWindow=24h` 不决定实际补跑；当前 hook 每轮每 scope 最多返回一个 plan，`MaxPlansPerTick=5` 也不会形成五条实际补跑。

## 3. Cron 与时区

使用 `robfig/cron/v3` 标准五字段：

```text
分 时 日 月 星期
```

计算过程见 `server/internal/service/cron.go:61`：

1. 加载 IANA timezone；
2. 在本地时区解释 Cron；
3. 将发生点转成 UTC 作为 plan_time；
4. 用数据库 now 判断 `(after, dbNow]` 内哪些发生点到期。

边界细节：

- `TZ=` / `CRON_TZ=` 可覆盖单独传入的 timezone；
- 只有前缀、没有后续表达式会被显式拒绝，避免 robfig parser 异常；
- `NextOccurrencesUTC` 最多枚举 1024 个发生点；
- UI preview 也调用后端，避免 Go 与 JavaScript 对语法和 DST 解释不一致。

## 4. 计划锚点与长停机策略

计划器按优先级选择枚举起点：

1. 最近 Scheduler plan_time；
2. `trigger.last_fired_at`；
3. `trigger.created_at`。

见 `jobs_autopilot.go:260`。分别用于正常续接、旧调度器迁移和避免新 trigger 重放创建前历史。

正常 missed occurrence 的策略：

- 只枚举最近 5 分钟可接受窗口；
- 多个发生点折叠成最近一个；
- 最新发生点也超过 5 分钟则不触发。

这是有意的业务取舍：避免长停机后任务风暴，代价是更早周期被明确丢弃。

### 已修复：高密度 Cron 的自锁问题

旧实现从数天前锚点枚举“每分钟一次”时，1024 条额度可能在抵达当前时间前耗尽；结果全部超过 5 分钟而被丢弃。因为没有新 execution row，锚点不前进，下一轮重复同一过程，trigger 可能永久静默。

当前修复先把锚点推进到 5 分钟可分发窗口，再枚举近期发生点。回归测试覆盖密集 Cron、长暂停自愈、锚点不倒退和陈旧计划拒绝，见 `server/internal/scheduler/jobs_autopilot_long_pause_test.go`。

## 5. 失败重试必须返回旧 plan_time

```go
if latest.RetryEligible(now) {
    return []time.Time{latest.PlanTime}, nil
}
```

见 `jobs_autopilot.go:227`。

只有返回**同一个 plan_time**，Claim 的 FAILED-retry 分支才能命中。若计算下一个 Cron，旧计划在 attempts 未耗尽时也会被悄悄跳过。

这条早返回不再应用 5 分钟 lateness guard。因此“超过 5 分钟永不触发”只适用于正常 missed occurrence，不适用于合法失败重试。

## 6. Handler 执行前再次检查配置

从 scope 扫描到 Handler 运行之间，用户可能暂停或禁用规则。Handler 会重新读取：

- trigger 是否仍存在、启用且为 schedule；
- Autopilot 是否仍存在且 active。

见 `jobs_autopilot.go:319`。这是 **check-at-scan + check-at-use** 双检查。

`next_run_at` 只用于展示。其更新失败不会把已完成分发改判失败；下一次展示时间使用 `max(appNow, planTime)`，避免应用时钟略落后时再次算出刚触发的槽位，见 `jobs_autopilot.go:376`、`:410`。

## 7. 两层幂等与部分运行恢复

调度层唯一键之外，业务层还有：

```sql
CREATE UNIQUE INDEX uq_autopilot_run_trigger_planned
ON autopilot_run (trigger_id, planned_at)
WHERE trigger_id IS NOT NULL AND planned_at IS NOT NULL;
```

见 `server/migrations/124_autopilot_run_planned_at.up.sql:34`。

`DispatchAutopilotForPlan` 找到同 planned_at 的旧 Run 后，还要判断完整性：

| 旧 Run 状态 | 恢复判断 |
|---|---|
| completed / failed / skipped | 终态，可复用 |
| issue_created 且有 issue_id | 认为下游副作用可观察，可复用 |
| running 且有 task_id | 认为下游副作用可观察，可复用 |
| pending，或缺少 Issue/Task 链接 | 崩溃留下的部分状态，需要修复或重建 |

见 `server/internal/service/autopilot.go:515`。

run_only 会先尝试修复 Task 链接；无法修复则把部分 Run 标 failed、释放 planned_at 唯一槽位，再创建新 Run，见 `autopilot.go:473`。

> 恢复的关键不是“查到 Run 就返回成功”，而是判断上次究竟只写了审计行，还是已经完成下游副作用。

## 8. create_issue：Issue 与 Task 不是原子创建

```mermaid
sequenceDiagram
    participant D as DispatchAutopilot
    participant DB as PostgreSQL
    participant Bus as 进程内事件与通知
    participant Q as Agent Task Queue
    participant R as Runtime

    D->>DB: 事务：创建 Issue、订阅者、run.issue_id、消费配额
    D->>DB: COMMIT
    D->>Bus: 发布 issue:created / 通知订阅者
    D->>Q: EnqueueTaskForIssue / SquadLeader
    Q-->>R: 等待或唤醒 Runtime 认领
```

见 `server/internal/service/autopilot.go:682`。

需要准确理解：

- Issue、Run 链接和配额在事务内；事件、通知和 Task enqueue 在提交后。
- create_issue 的 Task 主要通过 `issue_id` 关联，不应假定一定设置 `run.task_id` 或 `task.autopilot_run_id`。
- `issue_created` 是正常中间状态，不是 Agent 已完成。
- Runtime 离线时 Issue 与待执行工作仍可保留。
- 提交后崩溃可能留下“有 Issue、没 Task”的恢复窗口，见[排障与剩余风险](06-排障与剩余风险.md)。

## 9. run_only：直接 Task，但离线跳过

1. 触发时检查目标 Runtime 是否可用；
2. 不可用则 Run 记 skipped，不创建无限堆积的 Task；
3. 可用则创建带 `autopilot_run_id` 的 Task，回填 `run.task_id`，状态 running；
4. 提交后唤醒 Daemon，Task 终态由 listener 回写 Run。

> “离线跳过”是有意产品语义，不是可靠队列缺陷。需要离线等待时使用 create_issue。run_only 的业务失败也不会由 Cron 自动补跑同一次运行。

## 10. Squad 与运行授权

Autopilot 指向 Squad 时，准入和分发解析到 Squad leader，同时保留 squad attribution。不能把 Squad ID 当 Agent ID 查 Runtime，见 `autopilot.go:117`。

Trigger 同时保存：

- `published_by_*`：谁最后发布配置，用于审计；
- `created_by_*`：自动触发时以谁的身份运行。

普通编辑不会把 `created_by` 转给编辑者，防止把编辑者权限注入既有自动化。手动 Run now 使用实际操作者。每次分发仍重新检查 Workspace 成员关系与 Agent 调用权限；旧数据无法解析人类主体时 fail closed。

## 11. Run 状态闭环

监听器位于 `server/cmd/server/autopilot_listeners.go`，使用进程内同步事件 Bus：

```mermaid
flowchart LR
    Issue["Issue 终态"]
    Linked["Issue 关联 Task"]
    Direct["带 autopilot_run_id 的 Task"]
    Listener["Autopilot Listener"]
    Run["Autopilot Run"]

    Issue -->|"done / in_review → completed<br/>blocked / cancelled → failed"| Listener
    Linked -->|"最终失败且无活动重试"| Listener
    Direct -->|"completed / failed / cancelled"| Listener
    Listener --> Run
```

当前仅通过 Issue 关联的 Task，补偿路径只处理 `EventTaskFailed`。Bus 不是 durable outbox；进程崩溃后的 Run 终态 reconciliation 与 Task cancelled 边界需要单独验证。

## 12. 暂停、归档与删除

- 暂停：schedule、Webhook、Run now 都停止准入；
- 归档：停止未来触发，保留历史；
- 删除在产品语义上是归档，不物理抹除审计；
- 禁用未来触发不等于强杀已运行 Task。

---

上一篇：[01 · 调度内核](01-调度内核.md) · 下一篇：[03 · Webhook、配额与自动暂停](03-Webhook-配额与自动暂停.md)
