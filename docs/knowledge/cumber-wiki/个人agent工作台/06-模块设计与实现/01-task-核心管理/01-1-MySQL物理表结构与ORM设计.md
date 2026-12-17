# 子计划 1.1：MySQL 物理表结构与 Drizzle ORM 数据层详细设计

> MySQL 是 Task、Session、状态历史和外部关联的唯一正式数据源。OPS 提供并运维 MySQL，Workbench 只消费连接配置。

## 1. 核心表

### 1.1 `tasks`

```sql
CREATE TABLE tasks (
  id VARCHAR(64) NOT NULL COMMENT '服务端生成且不可复用的 Task ID',
  project VARCHAR(64) NOT NULL COMMENT '只能引用 Project Registry 中已登记的项目标识',
  creator_id VARCHAR(64) NOT NULL COMMENT '创建人；不代表 assignee',
  title VARCHAR(255) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'pending',
  blocked_from ENUM('pending', 'coding', 'test', 'pre') NULL COMMENT '仅 status=blocked 时非空；记录进入阻塞前的主状态',
  type VARCHAR(32) NOT NULL DEFAULT 'feature',
  description TEXT NULL,
  api_links JSON NULL,
  spec VARCHAR(255) NOT NULL COMMENT 'Task 必须保留的 Spec 过程材料路径',
  progress TEXT NULL COMMENT 'CLI 回写的覆盖式摘要',
  revision INT NOT NULL DEFAULT 1,
  blocked_reason VARCHAR(255) NULL COMMENT 'status=blocked 时必填；恢复后保留在状态历史，不以空值掩盖阻塞',
  extra_metadata JSON NULL COMMENT '可核验外部事实，如生产 CI 引用',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deleted_at DATETIME NULL,
  PRIMARY KEY (id),
  INDEX idx_project_status (project, status),
  INDEX idx_creator_status (creator_id, status),
  INDEX idx_updated_at (updated_at),
  INDEX idx_deleted_at (deleted_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`project` 不允许自由文本作为正式来源，服务端必须在创建和更新时校验其属于 Project Registry；Registry 是项目标识、仓库映射和可用状态的唯一来源。

`blocked_from` 是 blocked 恢复的 canonical 持久化字段（DEC-021），与 D3 逻辑规则一一对应：允许值为 `pending|coding|test|pre`，可空且仅当 `status=blocked` 时非空；非 `blocked` 行必须为 `NULL`。进入 blocked 时，服务端在同一事务中校验非空 `blocked_reason`，写入当前主状态到 `blocked_from`、递增 `revision` 并追加状态历史；恢复时只允许目标等于 `blocked_from`，写入恢复后的 `status`、清空当前 `blocked_from`、递增 `revision` 并追加 `blocked → blocked_from` 历史，原始阻塞原因和字段快照不得删除。读取接口将该列映射为 nullable `blockedFrom` DTO/domain 字段；状态历史必须保留进入/恢复前后的 `blocked_from` 与原因。此处仅定义 SQL/ORM/DTO/历史/事务契约，不执行 DDL 或迁移。

`api_links` 仅保存 Task 相关 API 文档引用，不表示外部需求/Bug/PRD/Spec 关联；外部需求、PRD、Bug 和其他外部对象只能写入 `task_external_links`，不得通过 Task 级 `prd_link` 或其他字段建立第二个事实源。`api_links` 不得作为外部关联去重、授权或状态判断依据。

不设置 `assignee_id`。若现有实现仍有 `owner_id`，应迁移为创建人语义并标记旧字段 **REMOVED**，不能把它当负责人分派字段。

`tasks` 只保存 Task 自身事实；Worktree 和外部关联不在 `tasks` 中维护第二份可写状态。

### 1.2 `task_worktrees`（Worktree 唯一事实源）

```sql
CREATE TABLE task_worktrees (
  task_id VARCHAR(64) NOT NULL,
  worktree_ref VARCHAR(128) NOT NULL COMMENT '逻辑引用，不保存绝对路径',
  branch_ref VARCHAR(128) NOT NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'active' COMMENT 'active/cleaned',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  cleaned_at DATETIME NULL,
  cleanup_reason VARCHAR(255) NULL,
  cleanup_commit VARCHAR(128) NULL,
  PRIMARY KEY (task_id),
  UNIQUE KEY uk_worktree_ref (worktree_ref)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`task_worktrees` 是一个 Task 一个 Worktree、清理后不可重建和已删除 Task 门禁的唯一持久化事实源。`status=cleaned` 是终态；清理事实必须保留，不能通过删除记录、覆盖为 `active` 或重新插入同一 `task_id` 绕过门禁。`tasks` 不再保存可写 `worktree_ref`；API/CLI 展示的 Worktree 引用来自该记录。精确字段长度、清理原因枚举、索引和迁移顺序仍属 D2/实施评审的 `candidate`/`design_blocked`，本节不构成迁移执行授权。

### 1.3 `task_external_links`（外部关联唯一事实源）

```sql
CREATE TABLE task_external_links (
  id VARCHAR(64) NOT NULL,
  task_id VARCHAR(64) NOT NULL,
  relation_type VARCHAR(32) NOT NULL,
  external_id VARCHAR(128) NOT NULL,
  metadata JSON NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_task_relation_external (task_id, relation_type, external_id),
  INDEX idx_external_relation (relation_type, external_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`task_external_links` 是外部需求、Bug、PRD、Spec 等关联的唯一可写事实源；唯一性由 `uk_task_relation_external` 强制。任何接口聚合字段或缓存都只能是由该表派生的只读投影，不得与该表双写或作为授权/去重依据。精确字段、索引和迁移顺序仍属 D2/实施评审的 `candidate`/`design_blocked`。

### 1.4 `users`

```sql
CREATE TABLE users (
  id VARCHAR(64) NOT NULL COMMENT '稳定内部用户 ID，不因用户名展示变化而变更',
  username VARCHAR(64) NOT NULL COMMENT '公开注册和登录用户名',
  gitlab_username VARCHAR(64) NULL,
  status VARCHAR(32) NOT NULL DEFAULT 'active' COMMENT 'active/disabled',
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_username (username)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

用户档案不保存明文 Token、Secret、Cookie 或可逆凭据。CLI Token 哈希/引用、Web Session、Companion binding 和安全审计事件使用独立记录（表名与索引待 D2/实施评审冻结），至少满足：

- credential record：`user_id`、不可逆 token hash/reference、状态、签发/过期/撤销时间和撤销原因；CLI Token 固定 30 天自签发（issued_at+30 天）到期重新登录，不轮换、无续期，新 login 撤销全部旧 Token（全局仅 1 有效），泄露响应采用最小方案（2026-10-21 G1 评审冻结）；
- password credential record：`user_id`、不可逆 password hash、算法/参数引用、状态、创建/更新时间；不得保存明文密码或可逆密码材料；密码哈希=Argon2id（RFC 9106 第一档 m=19MiB/t=2/p=1）、每密码随机盐（库自动生成）、不加 pepper（2026-10-21 D1.10 冻结）；字段长度和失败控制等剩余实施细节仍为 `candidate`/`design_blocked`；
- web session record：服务端 Session 标识哈希、`user_id`、创建/最后访问/过期/撤销时间和来源；Session idle TTL 7 天、absolute TTL 30 天，登录时轮换，并发上限 5（LRU 淘汰），Cookie `Path=/` 不设 Domain、HttpOnly+Secure+`SameSite=Lax`，CSRF 双重提交随 Session 轮换，logout 撤销 Session+binding（2026-10-21 G1 评审冻结）；
- companion binding record：`user_id`、binding reference、协议版本、来源、状态、创建/撤销时间；不得保存 CLI Token 或本地凭据；
- security audit event：append-only，与 Task 状态历史分离；冻结 18 字段：`id`、`occurred_at`（UTC timestamp）、`actor_user_id`（引用 `users.id`）、`auth_method`、`action`、`resource_type`、`resource_id_or_reference`、`result`、`error_class`、`request_id`、`trace_id`、`correlation_id`、`source`、`origin`、`schema_version`、`redacted_before_summary`、`redacted_after_summary`、`external_event_reference`；凭据永不保存仅存引用、IP 完整保存、UA 仅摘要；API 用户仅可查自己的事件；在线留存 90 天到期删除不归档（归档策略登记为 D8 输入）；不记录 `audit_read`；安全关键事件 fail-closed、非关键 fail-open 并记录错误（2026-10-21 G1 评审冻结）。精确 DDL 已于 2026-10-21 D1.10 冻结：表名 `security_audit_events`；`id` BIGINT UNSIGNED AUTO_INCREMENT PK、`occurred_at` DATETIME(3)（UTC）、`actor_user_id` VARCHAR(64) 可 NULL（引用 `users.id`，与 `users.id` 类型一致）、`auth_method`/`action`/`result`/`error_class`/`request_id`/`trace_id`/`correlation_id` VARCHAR(32-64)、`resource_type` VARCHAR(64)、`resource_id_or_reference`/`origin`/`external_event_reference` VARCHAR(255)、`source` VARCHAR(128)、`schema_version` INT、`redacted_before_summary`/`redacted_after_summary` TEXT；索引 `(actor_user_id, occurred_at)`、`(action, occurred_at)`、`(occurred_at)`；append-only 无 UPDATE/DELETE，到期删除走定期任务。

以上记录的迁移顺序等实施细节仍为 D1/D2 `candidate` 或 `design_blocked`，本文件不构成迁移执行授权；Session/Token/Audit 的 TTL、留存与协议值已于 2026-10-21 G1 评审冻结（见上）；密码哈希方案与 `security_audit_events` 精确 DDL 已于 2026-10-21 D1.10 冻结。不设置 `role`，不建设 RBAC。**REMOVED**：developer/leader/admin 角色权限模型。

### 1.5 `task_sessions`

```sql
CREATE TABLE task_sessions (
  id VARCHAR(64) NOT NULL,
  task_id VARCHAR(64) NOT NULL,
  provider VARCHAR(32) NOT NULL,
  external_session_id VARCHAR(128) NULL,
  idempotency_key VARCHAR(128) NOT NULL,
  request_fingerprint VARCHAR(128) NOT NULL COMMENT '规范化请求的不可逆摘要；算法和编码仍待冻结',
  status VARCHAR(32) NOT NULL DEFAULT 'queued' COMMENT 'queued/running/completed/failed/cleaned',
  summary TEXT NULL,
  error_message TEXT NULL,
  started_at DATETIME NULL,
  ended_at DATETIME NULL,
  cleanup_at DATETIME NULL,
  cleanup_reason VARCHAR(255) NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  UNIQUE KEY uk_task_idempotency (task_id, idempotency_key),
  INDEX idx_task_id (task_id),
  INDEX idx_provider_status (provider, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

同一 `(task_id, idempotency_key)` 的重复请求必须先比较规范化后的有效请求指纹（至少包括 Provider 和其他影响 Session 归属/创建结果的字段）：指纹相同则幂等成功并返回已有 Session；指纹不同则返回 `409 Idempotency Conflict`，不得复用原 Session。为支持该判定，Session 记录必须持久化请求指纹或等价的不可逆摘要；具体字段名、摘要算法、长度和迁移顺序仍属 D2/实施评审的 `candidate`/`design_blocked`。

### 1.6 状态历史

状态历史记录任务、操作者、旧状态、新状态、原因和时间。外部关联由 `task_external_links` 单独建表并作为唯一事实源，约束 `(task_id, relation_type, external_id)` 唯一；接口如需返回聚合字段，必须由该表实时派生或使用可失效只读投影。

## 2. Drizzle 映射要点

```ts
export const tasks = mysqlTable('tasks', {
  id: varchar('id', { length: 64 }).primaryKey(),
  project: varchar('project', { length: 64 }).notNull(),
  creatorId: varchar('creator_id', { length: 64 }).notNull(),
  title: varchar('title', { length: 255 }).notNull(),
  status: varchar('status', { length: 32 }).notNull().default('pending'),
  blockedFrom: mysqlEnum('blocked_from', ['pending', 'coding', 'test', 'pre']),
  type: varchar('type', { length: 32 }).notNull().default('feature'),
  description: text('description'),
  apiLinks: json('api_links'),
  spec: varchar('spec', { length: 255 }).notNull(),
  progress: text('progress'),
  revision: int('revision').notNull().default(1),
  blockedReason: varchar('blocked_reason', { length: 255 }),
  extraMetadata: json('extra_metadata'),
  createdAt: datetime('created_at').notNull(),
  updatedAt: datetime('updated_at').notNull(),
  deletedAt: datetime('deleted_at'),
});

export const taskSessions = mysqlTable('task_sessions', {
  id: varchar('id', { length: 64 }).primaryKey(),
  taskId: varchar('task_id', { length: 64 }).notNull(),
  provider: varchar('provider', { length: 32 }).notNull(),
  externalSessionId: varchar('external_session_id', { length: 128 }),
  idempotencyKey: varchar('idempotency_key', { length: 128 }).notNull(),
  requestFingerprint: varchar('request_fingerprint', { length: 128 }).notNull(),
  status: varchar('status', { length: 32 }).notNull().default('queued'),
  summary: text('summary'),
  errorMessage: text('error_message'),
  startedAt: datetime('started_at'),
  endedAt: datetime('ended_at'),
  cleanupAt: datetime('cleanup_at'),
  cleanupReason: varchar('cleanup_reason', { length: 255 }),
  createdAt: datetime('created_at').notNull(),
});
```

SQL、Drizzle、DTO 和迁移字段必须保持一致。Task 只有一个 `revision`，不设计 `progress_revision`。

## 3. 并发与幂等

- Task 行字段更新使用 `expected_revision`：

```sql
UPDATE tasks
SET progress = ?, revision = revision + 1
WHERE id = ? AND revision = ? AND deleted_at IS NULL;
```

影响行数为 0 时返回 `409 Conflict`。涉及 blocked 进入/恢复的更新必须在同一事务内同时校验并写入 `status`、`blocked_from`、`blocked_reason`、`revision` 和状态历史；不得先写主状态再补写恢复字段。Session 创建同时使用 `(task_id, idempotency_key)` 唯一约束和请求指纹：相同 key 且指纹相同返回已有记录；相同 key 但指纹不同返回 `409 Idempotency Conflict`。

## 4. 数据源边界

**REMOVED**：`tasks/data/*.yaml`、YAML 迁移、MySQL/YAML 双写和以 Git push 作为任务同步机制。`tasks/<TASK-ID>/` 仅保存 Spec、PRD 快照、发布证据等非结构化过程材料。
