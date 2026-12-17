# 子计划 6.2：Multica CLI 任务创建与 Issue 编排详细设计

> **所属模块**：06-agent-适配与执行模块  
> **设计目标**：定义 Multica 作为本地 Provider 之一，如何在开发者本机由 Agent Companion 调度，在既有 Task + Worktree 上受控创建、查询和记录 Multica Issue。本文不把 Multica 当作 Task 状态机，也不把未来的在线对话/停止能力描述为当前能力。

---

## 1. 定位与边界

- Multica 是 Workbench 支持的一个本地 Provider，不是 Workbench Task 的替代数据源。
- Multica 运行在开发者本地，由用户本机 Agent Companion 调度执行，与 Claude Code、Codex、AGY 保持一致的物理执行拓扑；天然具备对本地 Worktree 的读写访问能力。
- 创建 Multica Session 前，必须已有未删除的 Workbench Task 和该 Task 的唯一 Worktree。Multica Issue、Run 和 Workbench Session 均绑定这两个引用。
- 同一 Task 可以由用户明确创建多个活动 Session，包括多个 Multica Session 或与其他 Provider 并存的 Session；当前不制定同一 Worktree 的并发冲突治理。
- 创建 Session 时用户明确选择 Multica。恢复时只能使用原 Multica Provider；不可用、Issue 不存在或不支持恢复时显式失败，不切换其他 Provider。
- Agent/Multica 不直接创建 Workbench Task、修改 Task 状态或写数据库。用户确认后，Web/CLI 才能创建 Task；状态由用户通过 Web/CLI 推进，`progress` 由受控 `task` CLI 回写。

---

## 2. 服务端适配器边界

```text
用户选择 Multica
       │
       ▼
Workbench API ──校验 Task、唯一 Worktree、权限、幂等、信封──► MulticaProviderAdapter
       │                                                       │
       │                                                       ├─ API 请求体（优先）
       │                                                       └─ multica CLI stdin（次选）
       ▼                                                       ▼
 task_sessions ← Issue/Run 事实 ← Multica 服务或受控 Daemon
```

Workbench API 负责控制面验证和 Session 记录；适配器负责 Provider 发现、派发、查询和结果归一化；Multica 负责执行 Agent 工作。任何一侧失败都必须回写明确失败状态和原因，不得伪造成功或使用旧缓存覆盖失败。

---

## 3. Provider 探活 (`discover`)

探活只用于展示当前本地 Multica 能力，不创建 Task，也不推进 Task 状态。若使用 CLI，必须使用参数数组并解析结构化输出：

```bash
multica version --output json
multica user me --output json
```

适配器判定：

- CLI/服务不可用、认证失效、工作空间缺失或命令返回非零：`available: false`，返回可操作的失败原因；
- 仅当版本、服务端工作空间和必要权限均可验证时：`available: true`；
- 探活失败不切换到 Claude、Codex 或 AGY，也不改变已有 Session 的 Provider 归属。

---

## 4. 创建 Multica Session (`createSession`)

### 4.1 前置校验

服务端先校验：

1. 用户是该 Task 创建人；
2. Task 未软删除，且 `worktree_ref` 指向仍可用的唯一 Worktree；
3. `provider` 明确为 `multica`；
4. Context Envelope 通过 schema、路径、链接和敏感信息过滤；
5. `(task_id, idempotency_key)` 未重复；重复请求返回原 Session；
6. 本地 Multica 能力可用。

创建失败不得生成孤立 Issue；如果外部 Issue 已创建但本地回写失败，必须记录可查询的外部失败/待核对事实，不得标记 Session 成功。

### 4.2 上下文传递优先级

1. 优先调用 Multica 服务/API 的结构化请求体，传入 Task、Worktree 和脱敏信封；
2. 若只能使用 CLI，优先通过 `stdin` 传入信封；
3. 仅在 API 和 stdin 都不可用时，使用随机命名、最小权限、`finally` 清理的临时文件兼容方案。

**REMOVED（旧当前方案）**：固定路径 `/tmp/workbench-envelope-<TASK_ID>.md` 和把完整 JSON 默认写入临时文件不再是标准流程。旧示例只可作为兼容实现说明，不能作为推荐路径。

### 4.3 CLI 兼容示例

以下为 Provider 仅支持文件参数时的兼容示例，不是当前唯一接口。命令使用参数数组，不得通过 Shell 字符串拼接：

```bash
multica issue create \
  --title "[TASK-CUMBER-001] 秒杀抢购任务配置改造" \
  --description-file "/restricted/tmp/random-envelope-7f3c.json" \
  --project "proj_a1b2..." \
  --output json
```

兼容临时文件必须：

- 不含 Token、Secret、Cookie、私钥、Provider/Git 凭据或未脱敏环境变量；
- 只含已验证的 Task Context Envelope；
- 创建前设置最小权限，执行结束立即清理，设置过期清理；
- 删除失败、CLI 非零、JSON 解析失败和超时均作为明确外部失败反馈。

用户确认边界：Multica 可以在执行摘要中**建议**新 Task，但不能直接调用 Workbench 内部创建接口。只有用户在 Web/CLI 确认后创建 `pending` Task，或在用户当前明确触发时由 Agent 通过固定白名单 `task` CLI 代调；建议不能自动创建编号或 Issue。

### 4.4 记录 ExecutionRef

外部创建成功且 Workbench 已确认响应后，保存：

```ts
const executionRef: ExecutionRef = {
  provider: 'multica',
  issueId: issue.id,
  runId: issue.run_id,
};
```

同时向 `task_sessions` 写入 `task_id`、`worktree_ref`、`provider = multica`、Issue/Run 引用、幂等键和初始 `queued` 状态。不要把 Issue 状态映射为 Task 状态。

---

## 5. 遥测与执行事实 (`getTelemetry`)

服务端可通过 API 或受控 CLI 查询 Issue 和 Run：

```bash
multica issue get <ISSUE_ID> --output json
multica issue runs <ISSUE_ID> --output json
```

查询结果只用于更新 Session 事实和可展示的 `progress` 摘要：

| Multica 状态 | Session 状态 | Task 状态 |
|---|---|---|
| `todo` / `queued` / `pending` | `queued` | 不变 |
| `in_progress` / `running` | `running` | 不变 |
| `completed` / `done` | `completed` | 不变，不自动 `done` |
| `failed` | `failed` | 不变，展示原因 |
| `cancelled` | `failed` 或 `unknown`（按实际 Provider 语义） | 不变 |
| 查询失败/认证失效 | `unavailable` | 不变，阻断依赖该事实的动作 |

`completed` 只证明 Multica 执行结束。Agent/Multica 不得调用 Task 状态变更接口；任何 `progress` 写入都通过受控 `task` CLI 并带 `revision`。用户仍须在 Web/CLI 中单独推进 Task，`pre → done` 仅由 Workbench API 校验生产 CI 成功。

遥测摘要可包括 Run ID、执行时间、失败原因、修改文件索引和产物索引，但不得写入完整 Transcript、工具调用日志或凭据。若 Multica 返回的状态与本地已有事实冲突，保留冲突和查询时间，不能用推测覆盖。

Provider 进程生命周期已于 2026-10-21 G2 评审裁决冻结（PARAM-09）：单会话 30 分钟 wall-clock 硬超时不可续期，到点 SIGTERM → 5 秒 → SIGKILL；独立 Process Group；不主动探活，退出码即事实；CLI 重启读 `~/.workbench/sessions.json` 校验 pid 存活，失活标记 `terminated`；启动时回收 `running` 但 pid 不存在/不属本机 Process Group 的记录（先 SIGTERM → 5 秒 → SIGKILL 再标记，回收失败写错误不阻断启动）；Session 输出缓冲 `~/.workbench/sessions/<id>.log` 随 cleanup 删除，30 天孤儿日志由清理 SOP 处理。遥测不得用探活或推测替代退出码事实。

---

## 6. 恢复 Session

“恢复”必须调用同一个 Multica Provider 的恢复语义，并保持原 Task、Worktree 和 Issue 绑定。若 Multica 只有重新排队能力，应在产品语义上明确这是**新 Run/新执行尝试**，而不是换 Provider 或篡改旧 Session：

```bash
multica issue rerun <ISSUE_ID> --output json
```

恢复/重试规则：

- 原 Issue 不存在、服务不可用或 `rerun` 失败：返回明确失败，不调用其他 Provider；
- 新 Run ID 记录到同一 Session 的执行历史或按 API 约定创建新的 Multica Session，不能覆盖原始执行事实；
- 重试不创建 Workbench Task，不自动改变 Task 状态；
- 用户如需改用 Claude/Codex/AGY，必须另行明确创建新 Session。

---

## 7. 当前不提供停止与在线聊天

以下旧内容已从当前交付移除：

```bash
multica issue cancel-task <TASK_RUN_ID> --issue <ISSUE_ID> --output json
```

该命令可作为未来 Provider 取消能力的调研例子，但当前 Web 不提供“终止 Agent”按钮，适配器也不把 `stop()` 作为当前公共契约。在线聊天、流式消息、Web 停止 Session、取消后的残留进程回收和并发取消治理统一标记为 **FUTURE**，需独立设计 Provider 协议、权限、审计和失败语义后实现。

---

## 8. 适配器实现约束示例

```ts
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';

const execFileAsync = promisify(execFile);

export class MulticaProviderAdapter implements ProviderAdapter {
  readonly providerName = 'multica' as const;

  async discover(): Promise<ProviderCapability> {
    try {
      const { stdout } = await execFileAsync('multica', ['version', '--output', 'json']);
      const version = JSON.parse(stdout);
      return { available: true, version: version.version ?? 'unknown' };
    } catch (error) {
      return { available: false, reason: 'MULTICA_DISCOVERY_FAILED' };
    }
  }

  async createSession(input: SessionLaunchInput): Promise<ExecutionRef> {
    // 实际实现优先调用 API；此处仅表示 CLI/stdin 兼容入口。
    const args = ['issue', 'create', '--output', 'json'];
    const { stdout } = await execFileAsync('multica', args, {
      // 由实现写入受控 stdin；禁止把完整信封塞入 args。
      input: JSON.stringify(input.context),
    });
    const issue = JSON.parse(stdout);
    return { provider: 'multica', issueId: issue.id, runId: issue.run_id };
  }

  async resumeSession(ref: ExecutionRef): Promise<ExecutionRef> {
    if (!ref.issueId) throw new Error('EXTERNAL_SESSION_NOT_FOUND');
    const { stdout } = await execFileAsync('multica', [
      'issue', 'rerun', ref.issueId, '--output', 'json',
    ]);
    const run = JSON.parse(stdout);
    return { provider: 'multica', issueId: ref.issueId, runId: run.task_id ?? run.id };
  }

  async getTelemetry(ref: ExecutionRef): Promise<SessionTelemetry> {
    if (!ref.issueId) {
      return {
        sessionId: 'unknown', provider: 'multica', status: 'unavailable',
        modifiedFiles: [], durationSeconds: 0, failureReason: 'ISSUE_ID_MISSING',
      };
    }
    // 查询 Issue/Run，归一化为 SessionTelemetry；失败必须抛出可识别错误。
    return await queryAndMapTelemetry(ref);
  }
}
```

> 代码仅为适配器边界示例。实际 stdin/API 选型、Multica CLI 参数、超时、进程回收和临时文件策略仍需在实现阶段以已验证的 Provider 能力为准；不能把示例命令当成已核验的外部契约。

---

## 9. 安全、权限与失败处理

1. 本地 Companion 适配器只访问配置的 Multica 工作空间和 Provider 凭据；凭据不进入 Context Envelope、Issue 描述、日志、Session 摘要或 Task 过程材料。
2. 子进程使用 `execFile`/`spawn` 参数数组；Provider、项目、Issue、路径和引用均须白名单/格式校验；不执行任意 Shell、脚本或用户传入命令。
3. API、CLI、认证、解析、超时、Issue 创建、遥测查询和回写任一环节失败，都返回可定位错误并保留失败事实；不能回退到缓存成功结果。
4. 外部成功事实必须来自 Multica/Nimbus 等系统的可查询响应；Agent 自述“完成”不构成 Task 完成或 CI 成功。
5. 适配器重试必须使用幂等键和明确的重试边界，避免重复 Issue；失败重试不会改变 Task 状态。

---

## 10. FUTURE / REMOVED 清单

### FUTURE

- Web 在线 Agent 对话和流式消息；
- Web 停止/取消 Session 与 Provider 取消协议；
- 多活动 Session 的文件覆盖、Worktree 锁和冲突治理；
- Multica API、CLI、Daemon 的完整能力协商和事件订阅。

### REMOVED

- Multica 直接创建 Workbench Task；
- Multica/Agent 直接推进 Task 状态；
- `completed` 自动映射为 `done`；
- 恢复时切换 Provider；
- 固定临时文件作为默认上下文协议；
- 将 Token、Secret 或本地凭据写入 Issue 描述；
- 将当前 Web 终止按钮、取消命令或在线聊天写成已交付能力。
