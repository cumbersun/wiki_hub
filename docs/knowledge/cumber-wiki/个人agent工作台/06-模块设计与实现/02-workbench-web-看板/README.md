# 模块 02：workbench-web 可视化看板模块

> **模块定位**：面向全团队的可视化任务工作台。提供六泳道看板、已删除 Task 筛选、候选需求 Inbox、Task 详情、Session/Worktree 状态和发布事实展示。

## 1. 业务目标与界面架构

```text
workbench-web（Cloud SPA）
 ├── 顶部导航与筛选（项目、创建人、状态、已删除、搜索）
 ├── 任务看板（pending、coding、test、pre、done、blocked）
 ├── Requirement Inbox（候选展示，逐条用户确认后创建 Task）
 └── Task 详情抽屉
      ├── 概览：状态、progress、元数据、外部关联
      ├── Agent 执行：Session 状态和结构化摘要
      ├── Worktree：逻辑引用、分支和 Commit 事实
      ├── 交付发布：CI/MR/Tag 等已核验事实
      └── 过程材料：PRD、Spec 和审查产物
```

Web 与 CLI、Companion 共享 Workbench API/MySQL 任务事实。Web 不直接运行 Git、Shell、CLI，不读取本地文件；本机 Worktree 和本地 Agent 执行（Claude Code、Codex、Multica、AGY 等）均由 Companion 调用受控 CLI 子命令执行。

## 2. 核心界面与交互

### 2.1 任务看板

看板展示六个 Task 状态泳道：`pending`、`coding`、`test`、`pre`、`done`、`blocked`。支持：

- Project Registry 项目筛选；
- 按创建人筛选及“只看我的”；系统不设 assignee/负责人字段；
- Task ID、标题、外部单号搜索；
- 状态筛选；
- “包含已删除”筛选。默认隐藏软删除 Task；显式筛选后展示并标记“已删除”，不提供恢复可见性操作；
- 创建、编辑、软删除和按规则推进 Task。删除不自动停止 Agent 或清理 Worktree。

`pre → done` 的生产 CI 成功校验由 API 执行，其他发布事实只在已核验时展示为成功。

### 2.2 Requirement Inbox

Inbox 展示本次通过受控 Companion 查询到的需求/Bug 候选。候选仅展示，不自动建 Task。用户逐条查看并在确认表单中选择/确认标题、主项目和外部关联后，明确点击“确认创建”，由 Web/CLI 调用 API 创建 `pending` Task。Agent、Multica、Companion 不得绕过用户确认直接创建 Task；除用户当前明确触发时由 Agent 通过固定白名单 `task` CLI 代调外，只能提出建议。

查询失败显示失败原因，不使用旧缓存结果；已关联外部对象不重复展示。

### 2.3 Task 详情抽屉

详情抽屉包括概览、Agent 执行、Worktree、交付发布、过程材料五个 Tab。创建/恢复 Agent Session 前必须已有 Task 和 Worktree；创建时用户选择 Provider，恢复时沿用原 Provider，不自动切换。没有 Companion 时不能创建/恢复本地 Session，但看板和 Task 核心功能继续可用。

## 3. 技术栈与通信

- **前端**：Vue 3 + Vite + TypeScript + TailwindCSS + Arco Design Vue / Ant Design Vue + Pinia；
- **REST**：通过 Workbench API 读写 MySQL 事实；
- **SSE**：`GET /api/v1/events/tasks`，使用 Cookie 自动认证，不允许 `?token=`；
- **认证**：Web 使用 HttpOnly、Secure、SameSite Cookie；前端不读取或保存 Token；CLI 独立使用 Bearer Token；
- **权限**：不设计 RBAC、角色或额外项目 ACL，仅保留接口基础校验和任务创建人规则。

Companion 自动检测在页面打开后执行。已登录 Companion 可协助建立 Web Session；未登录时触发受控 `task` CLI 登录流程，由用户在本机确认；Companion 不可用时提示安装/启动，但不阻断 Task 看板、创建、编辑、筛选、状态推进和详情查看。

## 4. 当前边界与 FUTURE

当前 Web 只创建/恢复会话请求并展示结构化状态、摘要和过程材料，不提供在线 Agent 聊天、完整 Transcript 或直接停止本地 Agent Session。

**FUTURE**：在线 Agent 对话、Web 发送消息、完整 Transcript 和 Web 停止会话能力待单独设计和实现，不得在当前页面或验收中描述为已支持。

---

## 5. 详细设计子文档索引

- [02-1-Web前端工程架构与实时数据流.md](./02-1-Web前端工程架构与实时数据流.md)：SPA 前端架构、Pinia 状态树、SSE 长连接事件流及 Cookie 鉴权；
- [02-2-六泳道看板与多维过滤系统.md](./02-2-六泳道看板与多维过滤系统.md)：六泳道卡片规范、包含已删除筛选、URL 查询参数同步及组合过滤；
- [02-3-Task详情抽屉五大Tab规范.md](./02-3-Task详情抽屉五大Tab规范.md)：近全屏抽屉、概览、Agent 执行、Worktree、交付发布、过程材料五大 Tab 交互规范；
- [02-4-Requirement-Inbox候选需求流.md](./02-4-Requirement-Inbox候选需求流.md)：通过 Companion 查询 Meegle/Codrive 候选需求流与用户逐条确认接入机制。
