# 运行时验证与 deferred 登记

> 本登记只保存当前执行状态和待验证条件。`DOC` 或 `SANDBOX` 通过不能替代 `RUNTIME` 物证；未执行的真实外部验证保持 `deferred`。

## 1. 统一状态

| 层级 | 可以证明 | 不能证明 |
|---|---|---|
| `DOC` | 设计、契约、WBS、测试和追溯链完整 | 代码、服务、数据库或外部系统已运行 |
| `SANDBOX` | Docker、Mock、测试数据库和受控组合行为可重复 | 真实用户名/密码认证、飞书（FUTURE）、Nimbus、云主机、OPS MySQL、Git 已成功 |
| `RUNTIME` | 指定真实环境和输入下产生了可核验物证 | 未执行项目的成功 |
| `deferred` | 已定义待验证项、责任人与缺少的证据 | 通过、上线或生产可用 |

## 2. S1-S12 登记

| 场景 | 主题 | DOC | SANDBOX | RUNTIME | 当前缺少的真实条件 | 责任角色 |
|---|---|---|---|---|---|---|
| S1 | Web 用户名/密码注册登录、Cookie/SSE、Companion 探测与降级 | 已设计 | 待执行 | `deferred` | 真实用户名/密码账号、本机 Companion、用户绑定物证 | 身份/Web |
| S2 | 用户确认创建 Task、MySQL 和 SSE | 已设计 | 待执行 | `deferred` | Workbench API、OPS MySQL、真实 Web SSE | Task/API |
| S3 | 候选需求查询、确认导入和外部关联 | 已设计 | 待执行 | `deferred` | Meegle/Codrive 权限、真实候选和外部引用 | 外部适配 |
| S4 | Worktree、分支、依赖和 Husky | 已设计 | 待执行 | `deferred` | Registry、目标仓库、真实 Git 和本机资源 | Worktree |
| S5 | Agent Session 创建/恢复与 Provider 约束 | 已设计 | 待执行 | `deferred` | Provider CLI/Companion、真实 Worktree | Agent/Companion |
| S6 | CLI progress、revision 和 SSE 更新 | 已设计 | 待执行 | `deferred` | 真实 CLI Token、API、DB 和 Web 事件 | Task/API |
| S7 | 状态推进、跳步、blocked 恢复 | 已设计 | 待执行 | `deferred` | 真实认证用户、状态历史和审计物证 | 状态机 |
| S8 | 生产 CI 核验与 `done` 门禁 | 已设计 | 待执行 | `deferred` | Nimbus/CI 生产查询、build ID 和真实 SUCCESS | 发布 |
| S9 | Task 软删除与资源边界 | 已设计 | 待执行 | `deferred` | 创建人权限、活动资源和审计记录 | Task/API |
| S10 | Worktree 安全清理与不可重建 | 已设计 | 待执行 | `deferred` | 真实 Git、脏变更/活动 Session 边界 | Worktree |
| S11 | 定时同步、只读代码查询、备份和监控 | 已设计 | 待执行 | `deferred` | 云主机、systemd、代码池、备份监控；机器人查询属于 FUTURE | 运维 |
| S12 | 外部失败、恢复、重试、回滚和不伪造成功 | 已设计 | 待执行 | `deferred` | 真实 API、DB、用户名/密码认证、外部系统和恢复窗口；飞书属于 FUTURE | 集成 |

## 3. A1-A12 异常登记

| 异常 | 覆盖主题 | DOC | SANDBOX | RUNTIME | 备注 |
|---|---|---|---|---|---|
| A1 | 契约漂移 | 已设计 | 待执行 | `deferred` | 需验证服务端/客户端拒绝和重取 |
| A2 | 权限与软删除 | 已设计 | 待执行 | `deferred` | 需真实用户和审计物证 |
| A3 | Token、Shell、路径和 repo/ref 注入 | 已设计 | 待执行 | `deferred` | 不得把静态阅读当作安全运行测试 |
| A4 | CSRF/CORS/Origin | 已设计 | 待执行 | `deferred` | 需浏览器、Cookie 和 Companion 组合 |
| A5 | 并发 Session/revision | 已设计 | 待执行 | `deferred` | 需并发请求和 409 证据 |
| A6 | 迁移失败 | 已设计 | 待执行 | `deferred` | 依赖迁移兼容/回滚策略冻结 |
| A7 | CI/同步失败 | 已设计 | 待执行 | `deferred` | 需外部失败、旧事实和阻断证据 |
| A8 | SSE 断连和补偿 | 已设计 | 待执行 | `deferred` | 需重连、revision/全量补偿证据 |
| A9 | 多 Provider 并发 | 已设计 | 待执行 | `deferred` | 需 Provider 限额和清理策略 |
| A10 | Worktree 清理失败 | 已设计 | 待执行 | `deferred` | 需真实脏改动、活动 Session 和 Git 失败 |
| A11 | 备份恢复 | 已设计 | 待执行 | `deferred` | 依赖备份介质、RPO/RTO 和恢复演练 |
| A12 | 回滚 | 已设计 | 待执行 | `deferred` | 需部署/迁移异常和最后可验证版本物证 |

## 4. 真实验证登记模板

执行前必须补齐：

```text
场景：Sx / Ax
环境与版本：
责任人和复核人：
执行窗口：
脱敏输入与测试数据：
成功标准：
失败/边界标准：
降级、恢复或回滚动作：
证据位置：
状态：passed | failed | blocked | deferred
```

当前没有任何条目可据此提前写成 `RUNTIME passed`。真实验证还必须满足 G5 设计准入、环境授权和凭据边界要求。
