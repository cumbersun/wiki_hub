# 子计划 2.3：Task 详情抽屉五大 Tab 规范

> **所属模块**：02-workbench-web 可视化看板模块  
> **设计目标**：承载单个 Task 的生命周期事实、Session、Worktree、发布事实和过程材料；Web 仅调用 API 展示与发起受控请求。

---

## 1. 抽屉全局框架与头部布局

抽屉由屏幕右侧滑出，默认宽度约占视口 60%，支持近全屏模式：

```text
┌──────────────────────────────────────────────────────────────┐
│ ← 返回   [TASK-CUMBER-001]                     [全屏] [关闭] │
│ 修复秒杀抢购任务列表分页参数异常                             │
│ 项目: admin_market · 创建人: Cumber · 状态: coding           │
│ 最新进度: 已完成数据转换函数编写，正在执行检查。              │
├──────────────────────────────────────────────────────────────┤
│ [1. 概览] │ [2. Agent执行] │ [3. Worktree] │ [4. 交付发布] │ [5. 过程材料]│
└──────────────────────────────────────────────────────────────┘
```

若从“包含已删除”筛选进入已删除 Task，头部必须明确标记“已删除”。不提供恢复可见性操作。

---

## 2. 五大业务 Tab 详细规约

### 2.1 Tab 1：概览 (`OverviewTab`)

- 展示状态、最新 progress、创建人、主项目、外部关联和删除标记；
- 根据状态和缺失事实计算下一步提示，不将提示当作已执行结果；
- 提供符合状态机的状态推进、软删除和编辑操作；并发更新携带 `revision`；
- 允许跳过中间状态但不可回退，`pre → done` 仍由服务端校验生产 CI 成功；
- 已删除 Task 仍可按规则查看、编辑和推进状态，删除不会自动停止 Session 或清理 Worktree。

### 2.2 Tab 2：Agent 执行 (`AgentExecutionTab`)

展示该 Task 关联的 Session 摘要：

- Provider（Claude Code、Codex、Multica、AGY）；
- Session 状态、开始时间、持续时长和结构化产物摘要；
- 不展示未经清洗的大量 raw log、Token、Cookie、Secret 或私钥；
- 创建 Session 前必须已有该 Task 和 Worktree；创建时由用户明确选择 Provider；恢复时必须使用原 Provider；
- 只有 Task 创建人可以为该 Task 创建、恢复或停止 Session，但 Web 停止本地 Agent Session 属于 FUTURE；当前页面只展示状态并发起创建/恢复请求；
- Companion 不可用时不能创建或恢复本地 Session，但看板和 Task 核心功能不受影响。

### 2.3 Tab 3：Worktree (`WorktreeTab`)

展示云端同步或 Companion 回写的 Git 事实：

- 项目仓库、特性分支、`origin/master` 基线、Worktree 逻辑引用和最近 Commit；
- 不展示本地绝对路径；
- Web 不直接访问文件系统或执行 Git；创建、检查、清理由 Companion 调用固定 CLI 子命令完成；
- 一个 Task 只能有一个 Worktree，清理后不能为同一 Task 重建；创建 Worktree 不自动推进 Task 状态。

### 2.4 Tab 4：交付与发布 (`ReleaseTab`)

展示 Dev / Test / Pre / Prod 的发布事实、Nimbus 构建记录、MR/Tag 和失败摘要。生产 CI 成功是 `pre → done` 的当前唯一强门禁；MR、Release Tag、审批和生产部署终态可作为事实展示，但不是当前额外强门禁。未核验内容不得显示为成功。

### 2.5 Tab 5：过程材料 (`MaterialsTab`)

索引并链接：

- 外部 PRD、Bug、需求和 Spec；
- Task 必须保留的前端 Spec 过程材料；
- Review、构建和执行摘要；
- 过程材料默认保留，用户可主动清理；不得包含凭据。

---

## 3. Session 创建/恢复前置条件

Web 发起请求前和服务端均需校验：

1. Task 存在且未软删除；已删除 Task 不允许创建新的 Session；
2. Task 已关联唯一 Worktree；没有 Worktree 时仅提示先创建，不隐式创建；
3. 创建时用户明确选择 Provider；恢复时沿用原 Provider，不自动切换或降级；
4. Session 与 Task 绑定，不能创建脱离 Task 的临时 Session；
5. 使用幂等键避免重复创建；活动 Session 可并行存在；
6. Web 只请求受控执行，不直接运行 Git/Shell、不读取本地文件。

## 4. FUTURE：在线 Agent 对话与停止会话

Web 在线 Agent 对话、发送消息、完整 Transcript 以及 Web 停止会话能力均标记为 **FUTURE**，不属于当前交付。当前只支持创建/恢复请求和执行摘要展示。
