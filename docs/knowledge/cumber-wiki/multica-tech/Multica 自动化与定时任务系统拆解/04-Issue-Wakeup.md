# 04 · Issue Wakeup：持久等待、事实输入与 Task 交接

> 本篇回答：Agent 退出后如何在未来继续工作？为什么丢一个 Scheduler bucket 不会丢唤醒？事件合并、Task Join 和权限复查如何避免重复或丢失？

[返回总览](README.md) · 上一篇：[Webhook、配额与自动暂停](03-Webhook-配额与自动暂停.md)

## 1. 核心心智模型

Wakeup 的正确性不依赖某个进程一直睡眠，也不依赖 WebSocket 一定送达，而依赖两类持久状态：

| 表 | 保存什么 | 关键字段 |
|---|---|---|
| `issue_wakeup` | 等待规则与调度状态 | kind、mode、revision、next_fire_at、condition_state、expiry、fire_count |
| `issue_wakeup_receipt` | 已捕获、尚未转化为运行输入的事实 | revision、event_key、event_type、coalesce_key、payload、task_id、processed_at |

主链路：

```text
源业务事务
  → DB trigger 写 Receipt
  → 30 秒全局 Tick
  → input / due 双通道
  → 锁规则并检查 revision / 权限
  → 合并或创建普通 Agent Task
  → 消费或保留 Receipt
  → 提交后通知 Daemon
  → 普通 claim / poll 恢复执行
```

> Scheduler 漏跑、重复跑或 Daemon 离线，不会直接丢失已经持久化的输入。

## 2. 平台比较事实，不理解任意业务完成定义

条件可以比较平台自己存储的事实：

- Issue 字段；
- 子 Issue 是否完成；
- 关联 PR 的已存快照；
- 另一个 Issue 的状态。

条件满足只意味着“值得让 Agent 再看一次”，Agent 仍需读取当前状态并决定下一步。见 `docs/engineering/issue-wakeups.md:1`。

## 3. 为什么事件捕获放在源事务中

```mermaid
flowchart TB
    Write["Issue / Comment / Task 等业务写入"]
    Tx{"同一数据库事务"}
    Capture["匹配启用规则并写 Receipt"]
    Commit["业务事实与 Receipt 同时可见"]
    Rollback["业务与 Receipt 同时回滚"]

    Write --> Tx
    Tx --> Capture --> Commit
    Tx -->|"任一失败"| Rollback
```

见 `docs/engineering/issue-wakeups.md:173` 和最新 capture function `server/migrations/579_wakeup_skip_handed_to_agent.up.sql:9`。

相比“先提交业务，再发内存事件”，它避免：

- 提交后、发事件前崩溃导致丢输入；
- 某些 Service/Scheduler 写路径绕过内存 Bus；
- 业务回滚后留下幽灵事件。

### 捕获函数的细节

- 只匹配 enabled、kind=event 且订阅相应 event type 的规则；
- Issue 已关闭时直接返回；
- 支持 actor type/id、source agent/task 过滤；
- 注册规则自己的 source task 不反向唤醒自己；
- Wakeup Run 自己产生的事件不再次触发同一规则；
- 一次 `issue.*` 写入若已把 Issue 交给目标 Agent，会跳过该 Agent 的同类 Wakeup，避免同一事实再启动第二个 Run；这不泛化到 comment/task/reaction 等事件。

### 代价与背压

源写事务会增加同步 fan-out，所以必须有：

- 每 Issue 32、每 Workspace 1000 条启用规则上限；
- 索引和每 event type 一个 pending Receipt 的合并；
- Payload 只保存引用和 changed fields，不保存评论正文、附件 URL 或任意 metadata 值。

## 4. Revision 是配置代际隔离

完整 update 会：

1. 替换配置；
2. revision + 1；
3. 撤回旧的未认领输入；
4. 取消未开始旧 Task；
5. 重置 fire count、condition state 和 paused reason；
6. 显式启用规则。

Receipt 同时保存 wakeup_id 与 revision，旧代际输入不会交给新 Prompt。旧 queued/dispatched Task 即使未被立即取消，`CheckClaim` 仍会用 revision fence 阻止它启动。

- enable 接受 observed revision，过期 revision 返回 409，避免并发开关互相覆盖。
- Prompt-only 编辑使用独立 PATCH，要求 `expected_instruction + revision`，不改变调度、订阅代际和现有 Receipt。

见 `docs/engineering/issue-wakeups.md:41`、`:385`。

## 5. enabled=false 不等于 disabled_at

| 状态 | 后续调度 | 未开始 Task 能否 claim |
|---|---|---|
| once 已完成、达到 max_fires、自然 timeout | 可以关闭 | 合法生成的最后 Task 仍可启动 |
| 人工 disable、loop、rate pause | 关闭 | `disabled_at` 阻断启动 |
| 自然 timeout | `timed_out_at` 记录 | timeout 前合法 Run 仍可启动 |

如果只用 enabled 表达全部语义，可能误杀合法最后运行；如果所有停用都不写 disabled_at，又可能让人工停用后的旧 Task 继续执行。SQL 见 `server/pkg/db/queries/wakeup.sql:229`。

## 6. 调度 Job：latest-only，但业务不丢

配置见 `server/internal/scheduler/jobs_issue_wakeup.go:12`：

| 参数 | 值 |
|---|---|
| Cadence | 30 秒 |
| Scope | global |
| CatchUp | latest only，窗口 1 小时 |
| RunTimeout | 45 秒 |
| StaleTimeout | 60 秒 |
| Heartbeat | 10 秒 |
| AllowStaleReentry | true |
| MaxAttempts | 1 |

MaxAttempts=1 只表示同一 Scheduler plan 不自动重试。恢复来自下一 plan、pending Receipt、next_fire_at、dispatch 幂等和 revision fence。

## 7. 双通道与公平性

```mermaid
flowchart LR
    Tick["30 秒 Tick"]
    Input["Input lane<br/>事件 / 条件 hint / 手动 wake"]
    Due["Due lane<br/>timer / deadline / condition check"]
    Dispatch["单规则 dispatch<br/>同事务 Task + Receipt"]
    Touch["fairness touch<br/>移到扫描队尾"]

    Tick --> Input --> Dispatch
    Tick --> Due --> Dispatch
    Dispatch --> Touch
    Touch -.下一轮按 updated_at,id 排序.-> Tick
```

主要限额见 `server/internal/service/issue_wakeup.go:663`：

| 限额 | 当前值 |
|---|---|
| 普通批次 | 100 |
| Input 每批 | 50 |
| 单 pass 总预算 | 15 秒 |
| Due 未排空时 Input | 最多一半预算 |
| 单 pass 访问规则 | 1500 |
| 单规则 dispatch | 2 秒 |

设计细节：

- Input 与 Due 交替，Input 优先；Due 有候选时限制 Input，防止事件积压饿死 timer/condition。
- 扫描按 `updated_at,id` 排序，访问后 Touch 把规则移到队尾。
- Input lane 故意不只查 enabled：once 停止前捕获的输入仍需交付。
- 单规则错误不回滚整个 pass。
- 15 秒是循环入口预算，不是硬实时 deadline；最后一次 dispatch 和统计可能越过预算。

回归测试见 `issue_wakeup_tick_test.go`，覆盖 230 个 idle due condition 前的 status hint、整批 input/due 同 pass drain，以及慢 Input 下的 Due 防饿死。

## 8. Timer、Deadline 与恢复语义

| 类型 | 停机/落后时 | 恢复与结束 |
|---|---|---|
| at | 到点生成一个 time.due | once 后关闭；不允许额外 deadline |
| every | 多个错过周期折叠成一次 time.due | 从最近计划点推进到下一未来时间 |
| cron | 不补放全部历史 occurrence | 每次计算下一未来发生点 |
| 连续事件 | 不做全局历史回放 | 继续监听未来事实 |
| condition | hint 可提前评估，否则常规 30 秒 poll | 新满足 fingerprint 才生成 condition.met |

Deadline：

- `expiry_seconds`：相对等待时长，重新 enable 时从现在重算；
- `expires_at`：绝对结束时间，必须仍有效；
- `on_timeout=end`：结束规则，不运行；
- `on_timeout=wake`：仅 event 规则，写一条 `wakeup.timeout` Receipt，让 Agent 最后处理一次；
- once 已消费后重新启用要求显式 rearm，前一 Run 活跃时不能 rearm。

Issue 关闭会禁用配置并取消未开始 Task，但不强杀 running；重新打开不会自动 rearm。

## 9. 单规则 dispatch：顺序就是正确性

```mermaid
sequenceDiagram
    participant S as Wakeup Scheduler
    participant DB as PostgreSQL
    participant Q as Agent Task Queue
    participant D as Daemon

    S->>S: 解析 connected-app credentials
    S->>DB: BEGIN + lock_timeout=50ms
    S->>DB: workspace fence → Issue lock → Rule lock
    S->>DB: 检查 revision / Issue / Agent / 权限
    S->>DB: 处理 timer / deadline / condition
    S->>DB: 先锁 pending Task，再锁 Receipts
    S->>DB: 创建或更新 Task + 消费/保留 Receipt
    S->>DB: COMMIT
    S->>D: task event / enqueue hint
```

核心实现从 `server/internal/service/issue_wakeup.go:960` 开始。

关键点：

- 慢 credentials 操作在持锁前完成；
- Task lock 先于 Receipt lock，避免等待 Task 时长期阻塞 comment capture 等源事务；
- 50ms lock timeout 让热门规则快速让出本轮预算；
- 通知严格在提交后，避免 Daemon claim 一个还不可见的 Task；
- 手动 Trigger 先提交 `wakeup.manual` Receipt，再 best-effort dispatch，直接失败由后续 Tick 恢复。

## 10. Receipt 合并不是事件溯源

同一 revision、同一 coalesce key 的 pending 输入会合并且：

- 保留首次发生时间；
- 增加 `coalesced_count`；
- 更新最新 source 引用；
- 保留原 event_key 用于重复事实抑制；
- **轮换 Receipt id**。

### 为什么合并要轮换 ID

旧 dispatcher 若已读取旧 ID，之后只能消费旧版本；合并产生的新 ID 仍是 pending，不会被旧 consumer 一并吞掉。这解决滚动发布或旧 consumer 与新 capture 并发时丢失未读证据的问题。

见 `server/migrations/579_wakeup_skip_handed_to_agent.up.sql:36` 和 `issue_wakeup_capacity_test.go`。

因此 Receipt：

- 不是永久事件日志；
- 不保证全局事件顺序；
- 不保证中间每个引用进入 Prompt；
- 不承诺每个事件恰好执行一次。

每次 dispatch 按 `created_at,id` 锁最多 100 条 pending；legacy Receipt 可跨 pass drain。清理只删除 7 天前的 processed，每批最多 1000，pending 永不因 retention 删除。

## 11. queued 与 dispatched：Prompt 能否修改的边界

| Task 状态 | 新输入处理 |
|---|---|
| queued | 可合并新 evidence，继续复用同一个 Task |
| dispatched / 已认领 | Prompt 不可变；当前 dispatch 等待普通 claim/prepare lease，新输入留到后续 |

见 `server/internal/service/issue_wakeup.go:1134`。

如果 Runtime 已读取 Prompt A，而数据库随后把同一 Task 改成 Prompt B，执行内容和审计会不一致。普通 retry 会复制父 Task context，保留 Wakeup handoff，不重新计一次独立 firing。

## 12. Handoff 内容必须有界

Wakeup Task 携带：

- wakeup_id、wakeup_revision；
- 结构化 wakeup_evidence；
- 当前 instruction；
- 触发事实与合并说明；
- 原始结果投递 thread 引用。

Daemon 渲染 `[WAKEUP]` 块。总 note 限制 40,000 字节，见 `server/internal/service/issue_wakeup_evidence.go:15`。

超限时先丢 legacy，再从最旧 fact 开始 trim；单条过大只保留引用和 Receipt ID。合并计数会显式提示 omitted，要求 Agent 读取当前状态。

## 13. Join：预留、启动、消费三阶段

如果目标 Agent 在同一 Issue 上已有尚未开始、且以同一人类主体运行的 Task，Wakeup 可以加入，而不是再创建一次运行。

```mermaid
sequenceDiagram
    participant R as Wakeup Rule
    participant H as 等待中的 Host Task
    participant D as Daemon
    participant S as 后续 Dispatch

    D->>H: claim，声明 joined-wakeups-v1
    H->>R: 校验权限并 reserve receipt.task_id
    H->>H: 将 wakeup note 加入 claimed context
    D->>H: Host Task 真正 started
    S->>R: 观察 started 后消费 Receipt、计 fire_count
    Note over R,H: Host 未开始便取消/失败：释放 reservation，输入退回规则
```

完整协议见 `docs/engineering/issue-wakeups.md:512` 和 `server/internal/service/issue_wakeup_join.go`。

重要边界：

- reserve 不等于 processed；
- fire_count 在后续 dispatch 结算，不在 start RPC 当场增加；
- 每次重复 claim 重新检查规则、Issue、创建者和调用权限；
- deleted、disabled 或无权时移除 reservation；
- joined prompt 单条上限 12,000 字节，Join 总预算 2 秒；
- 不同 person/originator 不 Join。

## 14. 自触发、循环与速率保护

| 保护 | 当前语义 |
|---|---|
| Self-ack | 全部输入都由目标 Agent 自己产生时可确认，不启动新 Run |
| Coalesced self-ack | 合并后只保留最新 actor，不能轻易认定“全部由自己产生” |
| Chain | 保存 wakeup_chain，同一规则无人工介入第三次经过时暂停 |
| Rate | 事件规则一小时内启动 12 次触发 rate pause |
| Max fires | event continuous 默认 20，可配置 1–1000 |
| Manual | 只有全部输入都是 manual 才豁免部分 runaway；混合输入不能绕过 |

达到 max_fires 与自然 timeout 不设置 disabled_at，合法最后 Run 仍可 claim；loop/rate 会阻断未开始 Run。

## 15. 条件唤醒与系统规则

结构化条件包括：

- issue_field：status、assignee、label、property；
- children_done；
- pull_request：checks_finished、merged、conflicts；
- other_issue：done、ended、in_review。

事件是“尽快重新评估”的 hint，30 秒 poll 负责修复遗漏。`condition_state` 保存事实 fingerprint，避免条件一直为 true 时连续触发。

PR 条件读取平台存储的 snapshot，不是完整 CI 事件系统；conflicts 等状态要求快照属于当前 head，避免旧 commit 结论唤醒新工作。

`child_done` 系统规则也复用普通 Wakeup、Receipt、Task 和保护模型，但目标是父 Issue 当前 assignee；子 Issue 写入产生 `issue_child_event`，独立 sweep 恢复未处理事件。见 `docs/engineering/issue-wakeups.md:434`。

## 16. Daemon：通知是提示，不是交付保证

- WebSocket `task_available` 只做非阻塞 nudge；HTTP/WS claim、poll、重连 catch-up、stale-dispatch reclaim 才保证恢复。
- Daemon 先获取本地执行 slot，再向 server claim，避免 DB 已 dispatched、本地却无执行容量。
- 默认普通 poll 30 秒；健康 WS 下还有最长约 3 分钟的漏事件安全轮询。它们与服务端 30 秒 Wakeup Tick 是不同时间源。
- WS RPC 已发送但断连/超时属于结果不确定，不能立即 HTTP reclaim，否则 server 可能已提交 claim；应等待恢复窗口。
- 离线等待后重新 claim 仍检查 revision、Issue、Runtime、创建者和调用权限。

见 `server/internal/daemon/wakeup.go:22`、`server/internal/daemon/wsrpc.go:307`、`server/internal/service/issue_wakeup.go:1452`。

## 17. 最值得保留的优化决策

| 决策 | 解决的问题 |
|---|---|
| 源事务捕获 | 崩溃、旁路写入和业务回滚的一致性 |
| 双 lane + fairness touch | noisy input 与 idle due check 互相饿死 |
| task-before-receipt 锁顺序 | 源事件写事务被 dispatch 反向阻塞 |
| Receipt ID rotation | 旧 consumer 吞掉合并后的新证据 |
| revision fence | 旧配置 Receipt、Task 和 Claim 越代执行 |
| claimed prompt immutable | Runtime 执行内容与数据库不一致 |
| Join reserve/start/consume | 提前合并造成输入丢失，或不合并造成重复 Run |
| WS hint + 普通队列恢复 | 消息可丢但业务可恢复 |

---

上一篇：[03 · Webhook、配额与自动暂停](03-Webhook-配额与自动暂停.md) · 下一篇：[05 · 产品接入与权限](05-产品接入与权限.md)
