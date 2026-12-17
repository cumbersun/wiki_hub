# 子计划 1.4：CLI 客户端与 `task login` 交互设计

## 1. 交付边界

`admin-workspace/./task` 是随 `admin-workspace` Git 更新的薄客户端，不通过 npm、私仓、独立安装器或在线自更新分发。CLI 只通过 Workbench API (`/api/v1`) 读写 MySQL 事实，不再读写任务 YAML。

```text
admin-workspace/./task
  ├─ 命令解析与确认
  ├─ API Client（Bearer Token）
  ├─ revision / 幂等键处理
  └─ 输出与错误提示
```

## 2. 登录

`task login` 仅使用用户名和密码向 `POST /api/v1/auth/login` 发起显式 `client=cli` 的 CLI 认证协商，获取单一服务端 Bearer Token，并保存到固定路径 `~/.workbench/config.json`，文件权限必须为 `0600`。CLI 不通过 User-Agent、Accept、来源 IP 或客户端自报字段猜测认证方式，也不把已有 Web Cookie 作为 CLI 登录凭据；请求体只承载用户名和密码，密码不得进入日志、错误或审计摘要。服务端成功响应只返回 CLI Bearer 结果（以及可选的非敏感 `token_reference`），不得创建或轮换 Web Session Cookie。

Web 注册和 Web 登录是独立边界：Web 仅使用 `client=web` 和服务端受保护 Cookie/Session；CLI 不调用 Web 注册路径，不读取、保存或转发 Web Cookie，也不接受仅有 `Set-Cookie` 而没有 CLI Token 的响应作为登录成功。同一受保护请求只能有一种认证上下文；Cookie 与 Bearer 同时出现、认证协商缺失/不支持或凭据与用户不匹配时，服务端拒绝请求，CLI 停止且不执行后续业务动作。

服务端仅保存 Token 哈希/引用；本轮不引入 Refresh Token。CLI Token 生命周期参数已于 2026-10-21 G1 评审裁决冻结：TTL=固定 30 天自签发（issued_at+30d），到期重新登录；不轮换；新 login 撤销该用户全部旧 CLI Token（全局同时仅 1 个有效）；无主动续期；泄露响应=无自动检测，重新 login 全撤销/Web 撤销入口/禁用全撤销，issue/revoke/logout 写审计。Token 不进入 URL、Task Context、日志或过程材料。凭据文件/API Base 必须受控，不允许通过参数覆盖到任意地址。

```bash
./task login
./task logout
./task list
```

CLI 通过 `Authorization: Bearer <token>` 调用 `/api/v1`。401 时提示重新登录；网络失败时明确提示，不回退到本地 YAML、旧缓存或本地猜测。错误码映射已于 2026-10-21 G1 评审裁决冻结：SESSION_MISSING/SESSION_EXPIRED/TOKEN_EXPIRED→401，TOKEN_REVOKED/USER_DISABLED→401+安全摘要（不泄露用户是否存在）。Token 哈希算法、登录路由字段细节和审计字段命名仍属 D1/D4/D8 设计范畴。

## 3. 命令与职责

| 命令 | 行为 |
|---|---|
| `./task logout` | 请求服务端撤销当前 Bearer Token，并删除本地 Token；撤销成功或已处于撤销终态后才允许报告完成；撤销失败不得伪造成功，保留本地凭据和失败事实供用户决定重试 |
| `./task list` | 查询活跃 Task；默认隐藏软删除项，可显式筛选已删除项并明确标记 |
| `./task show TASK-xxx` | 查询详情；已删除 Task 仅在显式查询/筛选时展示并明确标记 |
| `./task add -p admin_market ...` | 展示/确认后创建 `pending` Task |
| `./task update TASK-xxx --progress "..."` | 用户直接执行时按 API 删除边界拒绝已删除 Task 的 progress 更新；若为已存在 Agent/Provider Session 的受控回调路径，则可继续写入 progress、摘要或过程材料，并须通过关联 Session 身份与 `revision` 校验；仅 progress-only，不改变核心 Task 状态、删除事实或默认可见性 |
| `./task update TASK-xxx --status coding` | 用户确认后请求状态推进；仍由服务端校验当前用户、状态机、`revision` 和适用门禁 |
| `./task worktree create TASK-xxx` | 创建该 Task 唯一 Worktree；已删除 Task 不允许创建 |
| `./task worktree cleanup TASK-xxx` | 清理 Worktree；清理前 `git status --porcelain` 检查脏改动并默认拦截；`--force` 需用户显式确认并写审计（`action=worktree_force_clean`，含 Task ID/操作人/脏文件摘要，2026-10-21 G2 评审裁决冻结 PARAM-08）；清理后不可重建；已删除 Task 仍可按创建人权限清理既有 Worktree |
| `./task session create TASK-xxx` | 在已有 active Worktree 上创建 Session；使用幂等键和用户选择的 Provider；已删除 Task 不允许创建 |
| `./task session restore TASK-xxx SESSION-xxx` | 使用原 Provider 恢复既有 Session；Task 未软删除且 Worktree active；已删除 Task 不允许恢复 |
| `./task session cleanup TASK-xxx SESSION-xxx` | 由创建人清理既有 Session；记录清理事实，不改变 Task 状态；已删除 Task 仍可查询和清理既有 Session |

`./task add` 默认要求用户确认。Agent 只有在用户当前操作明确触发时，才能通过固定白名单的 `task` CLI 代为执行创建；Agent 不得绕过 CLI、直接调用内部状态接口、自行推断用户意图或自动创建。软删除和状态推进同样只能通过受控 CLI/API 规则执行，删除始终需要二次确认。CLI 不提供把 Agent 输出直接转换为状态变更的隐式路径。Task 软删除不因 active Worktree 或运行中 Session 被阻止；软删除不会自动停止或清理既有资源，既有资源必须通过对应查询/清理命令单独处理。

`worktree create`、`worktree cleanup` 和 `worktree show` 分别调用 API 的 `POST`、`DELETE`、`GET /api/v1/tasks/:id/worktree`；服务端以 `task_worktrees` 记录为唯一事实源，CLI 不直接写 MySQL 或仅凭本地路径判断资源状态。创建/清理均受 Task 创建人、软删除、脏改动、运行 Session 和 cleaned 终态门禁约束。Worktree 依赖变更检测已于 2026-10-21 G2 评审裁决冻结（PARAM-08）：`package.json`/lockfile 内容 hash 与软链接目标比对，不一致则移除软链接并重新 install。

## 4. 状态与 progress

- 状态只能向前推进或跳过中间阶段；`blocked` 恢复到进入阻塞前记录的状态；
- `pre → done` 由 API 验证生产 CI 成功，CLI 不能自行放行；
- Agent/Multica 禁止绕过固定白名单 CLI 直接调用内部状态变更接口或自行推进；在用户当前操作明确触发时，可以通过 `./task update <id> --status ...` 代为推进，但仍由服务端校验创建人、状态机、`revision` 和生产 CI 门禁；
- Agent/Multica 的进度通过 `./task update <id> --progress ...` 回写；progress 更新不等于状态推进。Task 软删除后，用户直接执行该命令必须被 API 拒绝；仅已存在 Agent/Provider Session 的受控回调可继续写入 progress、摘要或过程材料，且必须通过关联 Session 身份与 `revision` 校验，属于 progress-only，不改变核心 Task 状态、删除事实或默认可见性；
- progress 更新使用 Task 的单一 `revision`，冲突返回 409，CLI 应提示重新读取后由用户决定，不自动覆盖状态事实。

## 5. Session 幂等与 Worktree

创建 Session 前 CLI 必须确认当前用户是 Task 创建人、Task 未软删除且已有 `task_worktrees.status=active` 的唯一 Worktree。请求携带用户选择的 Provider 和 `idempotency_key`；服务端以 `(task_id, idempotency_key)` 和规范化请求指纹判定幂等：相同 key 且指纹相同返回已有 Session，相同 key 但指纹不同返回 `409 Idempotency Conflict`。恢复通过 `./task session restore TASK-xxx SESSION-xxx` 调用对应 restore API；仅允许 Task 创建人、Task 未软删除、Worktree active 且使用原 Provider。已删除 Task 不允许创建或恢复新的 Session，但已有 Session 可继续查询和清理。Worktree 创建、清理和清理终态只由服务端维护的 `task_worktrees` 事实记录决定，CLI 不得通过本地路径或请求字段绕过该记录。

Worktree 路径固定为：

```text
admin-workspace/.worktrees/<project>/<task-id>/
```

清理操作前检查未提交变更（`git status --porcelain`）和运行中的 Session；含脏改动默认拦截，`--force` 需用户显式确认并由服务端写审计（`action=worktree_force_clean`）；分支不存在不阻断清理，仅目录移除失败记 error；清理失败保留原 `worktree_state` 并返回 `cleanup_result=failed`/`error_code` 可重试，清理幂等（PARAM-08，2026-10-21 G2 评审裁决冻结）。清理成功后写入清理事实，CLI 不提供同 Task 重建/恢复 Worktree 的快捷路径；继续开发需新建 Task。

## 6. 失败提示

CLI 必须将 API 的拒绝作为失败处理：缺少、过期、撤销或禁用的 Bearer Token，凭据/用户/资源不匹配，CSRF、Origin、协议版本、挑战过期或重放失败，以及创建人/资源所有权、Task 状态、`revision` 或生产 CI 门禁失败，均停止当前命令并保持远端事实不变。CLI 不得回退到 YAML、旧缓存或本地猜测，不得伪造成功、自动重试覆盖新状态或继续执行被拒绝的操作；Companion 代调仍只能通过用户明确触发的固定 `task` CLI，不能形成独立授权入口。身份错误码映射已于 2026-10-21 G1 评审裁决冻结：SESSION_MISSING/SESSION_EXPIRED/TOKEN_EXPIRED→401；TOKEN_REVOKED/USER_DISABLED→401；CSRF_FAILED/ORIGIN_REJECTED→403；CHALLENGE_EXPIRED/CHALLENGE_REPLAY/BINDING_MISMATCH/PROTOCOL_VERSION_MISMATCH→403。注册/登录限流与锁定已于 2026-10-21 D1.10 冻结：`RATE_LIMITED`→429；CLI 收到 429 时提示稍后重试、停止当前命令，不泄露用户是否存在，不伪造成功、不自动重试覆盖或回退本地缓存。

认证动作遵循 API §2/§6.1 的候选顺序和边界：

- `task login` 仅以显式 `client=cli` 发送用户名/密码；凭据错误、用户禁用、认证协商缺失/不支持或 Token 签发/保存失败时，不创建 Web Session、不返回可用 Token、不执行后续业务动作；不得泄露用户是否存在。
- `task logout` 仅撤销当前 CLI Bearer Token；同一目标已撤销时可按 API 候选 `already_revoked` 终态处理，只有服务端撤销成功或确认该终态后才删除本地 Token 并报告完成。服务端撤销失败时保留本地凭据和失败事实，不伪造成功。
- Token revoke 仅使用当前 Bearer 认证上下文；如 API 返回非敏感 `token_reference`，CLI 只能把它作为服务端引用校验，不提交或回显原始 Token，不接受用 Web Cookie 作为 CLI 撤销凭据，也不得跨用户撤销。
- Web Cookie/Session 与 CLI Bearer 不互换。CLI 不读取 Web Cookie，Web 不读取 CLI Token；同一请求同时出现 Cookie 与 Bearer、reference 与当前用户不匹配，或 Companion 携带 CLI Token 试图取得独立授权时，均按歧义/不匹配失败处理。

已软删除 Task 的资源边界必须保持可区分：

- `list` 默认隐藏；用户显式筛选或 `show` 时可以查询并明确标记已删除 Task。已有 Session/Worktree 仍是远端事实，CLI 可按创建人权限查询并执行对应的 cleanup；cleanup 的幂等终态和失败事实必须由服务端返回，CLI 不自行推断。
- 已删除 Task 不允许 `session create`、`session restore` 或 `worktree create`；不得通过本地路径、请求字段、缓存或重试绕过软删除门禁。
- 已删除 Task 不接受用户直接执行的 `update --progress`；该命令被 API 拒绝时，CLI 必须保持远端 progress、状态和 `revision` 不变。仅已存在 Agent/Provider Session 的受控回调路径可继续写入 progress、摘要或过程材料，并须通过关联 Session 身份与 `revision` 校验，且仅为 progress-only，不改变核心 Task 状态、删除事实或默认可见性；

CLI 必须将认证/资源拒绝映射为非成功退出结果，并保留必要的脱敏信息；不得把失败写入本地为成功状态。CLI 对注册、登录、Session/Token 登出与撤销、禁用、Companion 代调、认证/来源/协议/重放拒绝和 Task/Worktree/Session 资源动作，遵循 API 统一的脱敏 append-only 审计事件方向；至少保持 actor、auth method、action、resource、result、error class、request/trace/correlation、source、origin、schema 及脱敏 before/after 摘要语义一致。审计字段命名已于 2026-10-21 G1 评审裁决冻结（18 字段）；留存=在线 90 天到期删除；访问=API 用户仅查自己事件；写入失败=安全关键事件 fail-closed、非关键 fail-open。

```text
认证或业务拒绝：命令未执行，远端事实未改变。
请按错误提示重新登录、确认资源归属或重新读取最新 revision 后，由用户决定是否重试。
```

```text
状态推进失败：生产 CI 尚未验证成功。
请先确认生产构建状态，再重新执行 ./task update TASK-xxx --status done。
```

```text
创建 Session 失败：该 Task 没有 Worktree。
请先执行 ./task worktree create TASK-xxx。
```

```text
提交冲突：Task 已被更新。
请先执行 ./task show TASK-xxx，确认最新 revision 后重试。
```

## 7. 明确移除的旧行为

- **REMOVED**：直接读写 `tasks/data/*.yaml`；
- **REMOVED**：npm/私仓发布、CLI 独立安装和自更新；
- **REMOVED**：自动重试并覆盖新的核心状态；
- **REMOVED**：无用户确认自动创建 Task；
- **REMOVED**：Agent 直接调用状态变更接口或把 Session 成功当作 Task done。
