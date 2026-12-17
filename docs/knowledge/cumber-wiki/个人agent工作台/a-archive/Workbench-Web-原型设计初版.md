# Workbench Web 原型设计初版

> 范围：仅设计 Workbench Web，不包含 claude-im、agent-cli 入口。
>
> 定位：Task 管理与 Agent 执行观察入口。完整对话、工具调用、Multica 工作流和执行过程保存在本地 Agent 端。

## 1. 信息架构

Workbench Web 只有一个主页面：任务看板。不设独立的候选需求、Worktree 或治理资产一级菜单。

```text
Workbench Web
└── 任务看板
    ├── 顶部：筛选 / 新建任务 / 获取候选需求
    └── Task 详情抽屉：概览 / Agent 执行 / Worktree / 交付发布 / 过程材料
```

规则、Review Checklist、发布规范等由开发维护在 Agent 端 rules/skills/workflows 中，Web 不提供规则管理页面。

## 2. 任务看板

```text
┌──────────────────────────────────────────────────────────────┐
│ ◆ Workbench  admin-fe-workspace                   当前账号   │
├──────────────────────────────────────────────────────────────┤
│ 个人工作台 · 任务看板                    新建任务 获取候选需求 │
│ 搜索…  项目  清除筛选                                         │
├──────────┬──────────┬──────────┬──────────┬──────────┬────────┤
│ pending  │ coding   │ test     │ pre      │ done     │blocked │
│ 待排期    │ 开发中    │ 提测      │ 预发      │ 已完成    │受阻    │
│ Task卡片 │ Task卡片 │ Task卡片 │ Task卡片 │ Task卡片 │卡片    │
└──────────┴──────────┴──────────┴──────────┴──────────┴────────┘
```

Task 卡片展示完整 ID、标题、项目、类型、创建人、最新 progress、分支/Worktree 提示。状态由泳道表达，不重复显示；不展示 owner/assignee 或完整 Workflow 步骤。

## 3. 获取候选需求

看板顶部按钮为 `获取候选需求`。点击后通过 Agent 调用本地 `meegle-cli` 和 `codrive MCP`，查询最近 2 周且未关联当前任务的需求和 Bug。

```text
┌──────────────────────────────────────────────────────────┐
│ 获取候选需求                                         ×  │
├──────────────────────────────────────────────────────────┤
│ 最近 2 周的新需求 / Bug                                  │
│ [执行中] 正在调用 Agent 查询 Meegle / Codrive…           │
│                                                          │
│ [bug] 订单列表筛选失效                                   │
│ 来源：Meegle · 建议项目：admin_web · MEEGLE-123           │
│                                      [接入为新 Task]      │
└──────────────────────────────────────────────────────────┘
```

- 逐条创建，不批量创建。
- 标题来自外部工作项，接入前不可修改。
- 接入前逐条确认项目和 PRD，创建后状态为 `pending`。
- 同一外部工作项已有 Task 时不重复展示。
- 查询失败展示失败原因，不展示上一次候选。

## 4. Task 详情抽屉

```text
┌──────────────────────────────────────────────────────────────┐
│ ← 返回  TASK-CUMBER-001                         [展开] [关闭] │
│ 修复订单列表筛选问题                                         │
│ admin_web · 创建人 Cumber · coding                           │
│ 最新进度：正在定位订单筛选参数的接口映射问题。               │
├──────────────────────────────────────────────────────────────┤
│ 概览 │ Agent 执行 │ Worktree │ 交付 / 发布 │ 过程材料         │
└──────────────────────────────────────────────────────────────┘
```

顶部固定展示 Task ID、标题、项目、创建人、当前状态、最新 progress。详情抽屉支持展开到近全屏。

### 4.1 概览 Tab

展示当前状态、最新 progress、系统计算的下一步建议、类型、项目、创建人、时间、Meegle/Codrive/PRD 链接、分支和 Worktree 是否准备。

- `progress` 只读，用户不能直接编辑。
- 下一步建议实时计算，不存库、不允许编辑、不作为状态机。
- 普通字段可编辑，创建人不可修改。
- 状态不提供自由切换控件，由流程事实推进。

### 4.2 Agent 执行 Tab

此 Tab 不复制 Web 聊天、不展示 Workflow 时间线或工具调用细节，只管理 Task 与本地 Agent 会话的关联。

Tab 顶部提供 Agent Companion 连接卡片：

```text
Agent Companion CLI
用于在本机创建、恢复和观察 Claude Code / Codex / AGY 会话；Multica 由 Workbench 服务端调用
[检测连接] [下载 macOS CLI]
状态：未连接 / Companion 已连接 · protocol v1 / 版本不兼容 / 项目未映射
```

本地 Agent 的首次使用流程为：下载并安装 macOS Companion → 启动 Companion → 点击“检测连接” → 在本机确认项目目录映射 → 再允许新建或恢复 Claude Code、Codex、AGY 会话。Multica 不依赖 Companion，由 Workbench 服务端创建或继续 Issue/Run。Web 不接收 Token、Cookie、完整本地路径或完整对话内容；连接失败、未安装、版本不兼容和项目未映射都应在卡片内给出下一步提示。

“检测连接”只读取 Companion 的健康状态、协议版本、Provider 能力摘要和已登记项目摘要；不会启动 Agent。新建、恢复、继续、重试和停止才会创建本地调度作业，Provider 由用户手动选择，Web 不自动切换 Agent。

```text
最新进度：正在定位订单筛选参数的接口映射问题。

关联 Agent 会话
● 当前会话  Multica · 执行中 · 最近活跃：刚刚   [在本地 Agent 中继续]
○ 修复分析  Claude Code · 已完成 · 2026-09-25 17:20 [恢复会话]
○ 接口查询  Codex · 已完成 · 2026-09-24 11:05 [恢复会话]

                                      [＋ 新建 Agent 会话]
```

Web 只保存 `session_id`、Agent 类型、状态、创建时间、最近活跃时间和本地引用，不保存完整 Transcript。

Companion 通过本机回环接口与浏览器交换本地 Agent 的控制请求和摘要事件，浏览器采用轮询读取。浏览器关闭时，Companion 暂存事件；重新打开 Workbench 后由已登录页面继续回写，不能让 Companion 持有用户 SSO Cookie。Multica 状态由浏览器轮询 Workbench 服务端执行接口。会话状态只表达执行观察结果，不能直接把 Agent/Multica 的完成消息当作 Task 完成。

新建会话时用户手动选择 Claude Code、Codex、AGY 或 Multica，默认不预选；Web 自动带入当前 Task、项目、分支和外部链接，然后打开本地 Agent 原生窗口。恢复已有会话时不能切换 Agent 类型；想换 Agent 就新建会话。同一 Task 可关联多个会话，是否并行由本地 Agent 端控制。

### 4.3 Worktree Tab

Worktree 只在对应 Task 详情中展示，Web 不直接执行 Git 命令。

```text
Worktree 状态：已创建
项目       admin_web
分支       bugfix/20260926-order-filter
Worktree   ~/code/worktrees/TASK-CUMBER-001
基线       origin/master
最新 Commit abc1234

[在 Agent 中继续] [查看变更摘要] [重新检查状态]
```

未创建时显示“尚未创建 Worktree”，并提供“交给 Agent 创建”。Worktree 的创建、执行、清理由本地 Agent 完成，Web 只展示回写的元数据和摘要。

### 4.4 交付 / 发布 Tab

只展示外部发布事实，不伪造状态：

```text
环境   状态       事实
dev    已受理     Nimbus 构建 #123
test   未开始     等待 dev 完成
pre    未开始     —
prod   未开始     —

MR !248 · Commit abc1234 · CI running · 审批未提交
```

状态事实：`pending → coding`（分支创建并核验）；`coding → test`（Nimbus dev 被受理）；`test → pre`（Nimbus pre 被受理）；`pre → done`（Nimbus prod 构建被受理）。Agent/Multica 完成本身不能直接推进状态。

### 4.5 过程材料 Tab

只展示本 Task 产生或关联的 PRD、Spec、Transcript 引用、分析结果、Review、CI、发布记录和失败/reconcile 记录。不提供规则、Prompt、Skill、Workflow 编辑。

## 5. 状态下的详情行为

- `pending`：展示上下文、外部链接、未创建分支提示；可交给 Agent 开始，创建人可删除。
- `coding`：展示 Worktree、Agent 会话和执行摘要；可在本地 Agent 中打开。
- `test/pre`：展示对应环境的发布事实和 CI；可重新读取外部状态。
- `done`：展示最终 Commit、MR/Tag、CI 和发布证据；可创建新关联 Task，不重新打开原任务。
- `blocked/unknown`：展示阻塞或不确定原因；可重试、reconcile、继续或查看失败详情。

## 6. 数据边界

Web 保存 Task、Task-Session 关联、最新 progress、revision、外部链接、材料引用和发布事实引用。

Web 不保存 Workflow 定义、完整 Transcript、工具详细日志、Multica 子任务细节、rules/skills/prompts 或本地认证信息。真实会话、工具调用、Multica 编排、动态 Workflow 和本地配置均由 Agent 端负责。

## 7. 待定项

1. 同一 Task 是否允许多个 Agent 会话同时执行。
2. 候选需求弹框是否需要忽略列表。
3. 详情抽屉默认宽度和近全屏展开方式。
4. 交付 Tab 是否区分 Nimbus 受理与 CI 成功。
