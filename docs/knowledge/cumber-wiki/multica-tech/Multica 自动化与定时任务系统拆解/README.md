# Multica 自动化与定时任务：系统总览

> 这是一套面向新接手同学的“总—分—总”文档。先建立系统心智模型，再进入各子系统，最后回到排障与改造方法。
>
> 源码基线：`multica main@51975f95f`（2026-11-18 核对）。文中源码路径均相对于 `~/code/multica/`，行号只用于快速定位，后续应以符号名为准。

## 1. 先记住一句话

**Multica 把“何时触发”与“如何执行 Agent”拆成两个世界。**

- 调度世界负责计算时间、竞争租约、持久化输入、记录重试与审计。
- 执行世界复用普通 Issue、Agent Task、Daemon、Runtime 和 Agent CLI。
- 中间还要有业务自动化层，把一次计划或事件转成可恢复、可观测的 Run。

因此：

> Scheduler 不直接运行 Agent；Autopilot Run 不等于 Agent Task；Wakeup 也不是一个睡眠中的进程。

## 2. 从问题出发选择阅读路径

| 你想解决的问题 | 建议阅读 |
|---|---|
| 只有 15 分钟，先知道系统怎么工作 | 本页 → [排障与剩余风险](06-排障与剩余风险.md) 的故障定位图 |
| 要改 Cron、补跑、重试或多实例调度 | [调度内核](01-调度内核.md) |
| 要改 Autopilot 触发、执行模式或 Run 状态 | [Autopilot](02-Autopilot.md) |
| 要改外部事件接入、配额或失败保护 | [Webhook、配额与自动暂停](03-Webhook-配额与自动暂停.md) |
| 要改 Issue 等待、条件唤醒或 Task 交接 | [Issue Wakeup](04-Issue-Wakeup.md) |
| 要改页面、CLI、权限或数据脱敏 | [产品接入与权限](05-产品接入与权限.md) |
| 线上“没触发、重复、执行了却没闭环” | [排障与剩余风险](06-排障与剩余风险.md) |
| 准备提交代码，需要找源码和回归测试 | [源码地图与改造总结](07-源码地图与改造总结.md) |

## 3. 两套业务自动化，不要混淆

| 维度 | Autopilot | Issue Wakeup |
|---|---|---|
| 主要目的 | 周期性或事件式地交付一份独立工作 | 让某个 Issue 的 Agent 在未来继续工作 |
| 归属 | Workspace | Issue |
| 触发源 | Cron、Webhook、手动、API | at、every、cron、平台事件、结构化条件、手动 |
| 主要产物 | `autopilot_run`，再创建 Issue 或直接 Task | 普通 Agent Task，携带唤醒上下文 |
| 是否创建新 Issue | `create_issue` 创建；`run_only` 不创建 | 不创建，继续原 Issue |
| Runtime 离线 | create_issue 可持久等待；run_only 跳过 | 可以排队等待，离线不丢一次唤醒 |
| 多次输入语义 | 每个计划/投递产生一次业务运行，受幂等与配额约束 | 输入可合并，不承诺每个事件执行一次 |
| 典型场景 | 每日汇总、定时审计、GitHub Webhook | 等 CI、等回复、30 分钟后复查、子任务完成后继续 |

产品入口见 `apps/docs/content/docs/autopilots.zh.mdx:8`；Wakeup 核心契约见 `docs/engineering/issue-wakeups.md:1`。

## 4. 系统全景

```mermaid
flowchart TB
    Entry["入口<br/>UI / CLI / Webhook / 平台事件"]
    Config["配置与事实<br/>Autopilot / Trigger / Wakeup / Receipt"]
    Scheduler["DB Scheduler<br/>计划 / lease / retry / audit"]
    Business["业务自动化<br/>Autopilot Run / Wakeup dispatch"]
    Issue["Issue"]
    Queue["Agent Task Queue"]
    Runtime["Daemon / Runtime"]
    Agent["Agent CLI"]
    Observe["状态闭环<br/>Listener / 对账 / 指标"]

    Entry --> Config --> Scheduler --> Business
    Business --> Issue --> Queue
    Business --> Queue
    Queue --> Runtime --> Agent
    Issue --> Observe
    Queue --> Observe
    Observe --> Business
```

读图时抓住三条边界：

1. **Scheduler SUCCESS** 只表示分发 Handler 成功，不表示 Agent 完成。
2. **业务 Run 成功** 与 **Task 成功** 是不同状态机，靠 listener 或后续扫描衔接。
3. **WebSocket 通知** 多数只是低延迟提示，数据库状态和重新 claim 才承担恢复。

启动组装位于 `server/cmd/server/main.go:718`。这里复用 Router 已构建的 `TaskService` 很重要：后台若另建实例，新任务不会 bump 原实例的 `EmptyClaim` 缓存版本，空闲 Runtime 可能持续拿到空认领直到 TTL 到期，见 `server/cmd/server/main.go:722`。

## 5. 三种“运行”必须分开

| 概念 | 表/对象 | 回答的问题 |
|---|---|---|
| Scheduler execution | `sys_cron_executions` | 某个内部 Job 的某个计划是否被认领、重试和完成分发？ |
| Autopilot run | `autopilot_run` | 这次自动化业务触发是否准入，关联了什么，最终业务状态是什么？ |
| Agent task/run | `agent_task_queue` 等 | Runtime 真正认领并执行了哪次 Agent 工作？ |

一次定时 Autopilot 可能同时产生三类记录；Wakeup 通常只有 Wakeup 持久状态和 Agent Task，不产生 Autopilot Run。

## 6. 三种时间与两层幂等

| 字段 | 所在层 | 用途 | 是否调度事实源 |
|---|---|---|---|
| `plan_time` | `sys_cron_executions` | 某次计划发生的 canonical UTC 时间 | 是，调度层 |
| `planned_at` | `autopilot_run` | 将业务 Run 绑定到同一个计划发生时间 | 是，Autopilot 业务幂等层 |
| `next_run_at` | `autopilot_trigger` | UI 展示下一次运行时间 | 否，display-only |

定时 Autopilot 有两个唯一约束：

```text
调度层：(job_name, scope_kind, scope_id, plan_time)
业务层：(trigger_id, planned_at) WHERE planned_at IS NOT NULL
```

第二层解决的是：实例已经创建 Run/Issue/Task，却在写 Scheduler SUCCESS 前崩溃。另一个实例接管后会再次进入 Handler，仅靠调度唯一键无法阻止业务副作用重复。故障窗口直接记录在 `server/migrations/124_autopilot_run_planned_at.up.sql:6`。

> **可复用经验**：数据库租约防止并发认领，不等于业务副作用 exactly once。只要副作用与租约完成之间存在崩溃窗口，业务层就需要独立幂等键和恢复策略。

## 7. 全套系统反复使用的六个设计原则

| 原则 | 在系统中的体现 |
|---|---|
| 持久状态优先于内存提示 | DB Scheduler、Wakeup Receipt、Webhook Delivery、普通 Task Queue |
| 调度幂等与业务幂等分开 | plan_time 唯一键 + planned_at 唯一索引 |
| 等待与执行分离 | Agent 不必睡眠；规则等待，到点再启动普通 Task |
| 合并不是逐事件日志 | Wakeup 合并证据，让 Agent 重新读取当前世界 |
| 所有放大路径有界 | 时间窗、批量、锁、Prompt、配额、速率和失败断路器 |
| 恢复必须考虑部分副作用 | Run 完整性判断、Receipt reserve/start/consume、stale claim 恢复 |

## 8. 文档结构

1. **[调度内核](01-调度内核.md)**：数据库计划、Claim、lease、重试与补跑。
2. **[Autopilot](02-Autopilot.md)**：Cron 计划器、两种执行模式、Run 闭环与权限主体。
3. **[Webhook、配额与自动暂停](03-Webhook-配额与自动暂停.md)**：外部事件可靠接入和资源保护。
4. **[Issue Wakeup](04-Issue-Wakeup.md)**：事件捕获、双通道、Receipt、Join 与恢复。
5. **[产品接入与权限](05-产品接入与权限.md)**：Web/Desktop/CLI/Mobile、缓存、脱敏与交互契约。
6. **[排障与剩余风险](06-排障与剩余风险.md)**：故障定位、场景推演、静态审查风险。
7. **[源码地图与改造总结](07-源码地图与改造总结.md)**：源码/测试地图、修改检查单和最终心智模型。

---

下一篇：[01 · 调度内核](01-调度内核.md)
