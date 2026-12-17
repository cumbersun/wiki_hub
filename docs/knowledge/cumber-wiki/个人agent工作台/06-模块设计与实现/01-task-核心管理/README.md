# 模块 01：task 核心管理模块

> **模块定位**：Task 的唯一业务事实源、状态机和 API/CLI 边界。当前正式数据只在 OPS 提供的 MySQL 中保存，`tasks/<TASK-ID>/` 仅保存过程材料。

## 1. 当前原则

1. MySQL 是唯一 Task 数据源；不迁移、不双写 YAML。
2. `admin-workspace/./task` 是随工作台 Git 更新的薄 CLI，通过 Workbench API (`/api/v1`) 访问 MySQL；不使用 npm、私仓或独立安装器。
3. Task 创建、状态推进和删除都是用户确认后的业务动作。Agent/Multica/Companion 默认只能建议；只有在用户当前操作明确触发时，Agent 才可通过固定白名单 `task` CLI 代为创建、软删除或推进状态，且不得绕过 CLI 直调内部状态接口；服务端仍校验当前用户、创建人、状态机、`revision` 和生产 CI 门禁。
4. Task 无 `assignee`/负责人字段，只记录创建人和审计操作者。
5. 所有并发更新使用一个 `tasks.revision`；不另设 `progress_revision`。
6. 一个 Task 一个 Worktree；Session 必须绑定该 Task 和该 Worktree。

## 2. Task 数据与过程材料

结构化事实包括 Task ID、主项目、创建人、标题、状态、分支、Worktree 逻辑引用、外部关联、Spec 路径、progress、revision、阻塞原因和删除时间。Task ID 由 API 服务端统一生成，创建后不可修改且不复用。

```text
admin-workspace/
├── tasks/TASK-xxx/
│   ├── prd.md       # 可选外部 PRD 快照
│   ├── spec.md      # 必须保留的技术方案过程材料
│   └── release/     # 发布过程证据
└── .worktrees/<project>/<task-id>/
```

**REMOVED**：`tasks/data/*.yaml` 作为状态源、Git 提交驱动同步、MySQL/YAML 双写。YAML 只可在历史说明中出现，不得作为现行实现。

## 3. 当前 Task 生命周期

```text
pending → coding → test → pre → done
    │         │       │      │
    └─────────┴───────┴──────┴──→ blocked

blocked → 进入 blocked 前的原状态
```

- `pending`：已创建，尚未开始；
- `coding`：开发进行中；
- `test`：已进入测试阶段；
- `pre`：已进入预发阶段；
- `done`：生产 CI 已由服务端验证成功；
- `blocked`：因明确原因暂时阻塞，必须记录原因。

主链只允许向前推进或跳过中间阶段，普通状态不可回退。`blocked` 只能恢复到进入阻塞前记录的状态，恢复不视为普通回退；不能从 `blocked` 直接进入 `done`。

## 4. 用户确认与 Agent 边界

- Agent 发现新的外部需求时只能提出创建建议；用户确认后由 Web/CLI 创建 `pending` Task。
- Agent/Multica 不能调用 Task 状态变更接口，也不能伪造生产 CI 成功事实。
- Agent/Multica 只能通过受控 `./task` CLI 回写 `progress`；progress 更新不等于状态推进。
- 用户通过 Web/CLI 执行状态推进，API 负责状态规则、revision 和生产 CI 门禁。

## 5. Worktree 与 Session

Worktree 固定在：

```text
admin-workspace/.worktrees/<project>/<task-id>/
```

一个 Task 只能绑定一个 Worktree。清理后禁止为同一 Task 重建或隐式 checkout；需要继续开发时创建新 Task。Session 创建前必须已有 Worktree，创建使用 `session_id`/`idempotency_key` 幂等约束；重复请求返回已有 Session，不创建重复记录。一个 Task 可有多个 Session，但每个都使用该 Task 的唯一 Worktree。

## 6. 关联与删除

外部需求、Bug、PRD 和 Spec 可选；关联关系独立存储，Task 与外部对象为多对多。Spec 是 Task 必须保留的过程材料，外部 PRD/需求链接不是创建硬门槛。

删除采用软删除并需要用户确认。默认列表隐藏已删除 Task，筛选时可查看并明确标记；删除不停止 Session、不清理 Worktree，也不允许恢复可见性或创建新的 Session/Worktree。

## 7. 当前不做

- **REMOVED**：负责人/assignee 分派模型；
- **REMOVED**：YAML 迁移和双写；
- **REMOVED**：Agent 自动建 Task 或自动改状态；
- **REMOVED**：除生产 CI 成功以外的统一强门禁；
- **FUTURE**：在线 Agent 对话和 Web 内停止会话。

---

## 8. 详细设计子文档索引

- [01-1-MySQL物理表结构与ORM设计.md](./01-1-MySQL物理表结构与ORM设计.md)：底层物理表、字段类型、索引与 Drizzle ORM 模型定义；
- [01-2-状态机与规则防御引擎设计.md](./01-2-状态机与规则防御引擎设计.md)：任务标准业务状态机、流转校验与生产 CI 成功门禁规则；
- [01-3-API网关与接口契约设计.md](./01-3-API网关与接口契约设计.md)：/api/v1 REST 端点定义、契约包驱动、Zod 运行时双向校验及 revision 乐观锁；
- [01-4-CLI客户端与task-login设计.md](./01-4-CLI客户端与task-login设计.md)：薄客户端 ./task 运行机制、Bearer Token 登录态与受控 progress 回写。
