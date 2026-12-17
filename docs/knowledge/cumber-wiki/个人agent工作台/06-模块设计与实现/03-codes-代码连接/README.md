# 模块 03：codes 代码连接与工作区模块

> **模块定位**：统一云端代码镜像、本地 `codes/` 访问入口，以及按 Task 隔离的 Git Worktree 开发流程。
>
> 本模块只描述当前方案。历史方案和已移除能力集中列在文末，不得当作现行实现。

---

## 1. 当前方案与边界

代码连接分为两个互不混用的场景：

- **云端查询镜像**：定时同步服务维护只读代码池，供 `claude-im`、机器人和其他查询服务读取。
- **本地开发工作区**：开发者在 `admin-workspace` 中通过 `./task worktree` 创建 Task 专属 Worktree，完成修改、校验、提交和显式推送。

云端镜像不承载开发修改；本地 Worktree 不作为云端查询池。同步任务只负责更新云端仓库引用，不替代 Agent 或用户执行提交、推送、合并和发布。

---

## 2. 规范路径

### 2.1 云端路径

```text
真实仓库目录：/data/repos/<repo>
统一查询入口：/data/workbench/codes/<repo>

REPOS_ROOT=/data/repos
CODES_ROOT=/data/workbench/codes
```

`/data/workbench/codes/<repo>` 必须指向 `/data/repos/<repo>`。同步服务操作 `REPOS_ROOT`；查询服务、机器人和 Agent 代码反查统一通过 `CODES_ROOT` 访问。

以下路径不再使用：

- `/data/workbench/repos`
- `/data/repos/codes`
- `/var/workbench/codes`

### 2.2 本地工作区路径

本地工作区保留 `codes/` 作为各项目 checkout 的统一入口；Task Worktree 统一位于：

```text
admin-workspace/.worktrees/<project>/<task-id>/
```

`.worktrees/` 必须加入工作台 `.gitignore`。主 checkout 不因创建或使用 Worktree 而切换分支。

### 2.3 后端只读边界

工作台中的后端仓库（例如 `admin_market_be`、`admin_gateway`）默认只作为接口、DTO、字段和枚举的参照材料。未取得明确授权时不得修改或提交后端代码；前端项目及其 Task Worktree 按目标仓库规则执行开发。

---

## 3. 云端代码镜像同步

### 3.1 同步方式

使用 **systemd service + systemd timer**，每 10 分钟执行一次。同步范围由 Project Registry 中已登记项目生成；固定白名单只能作为 Registry 的配置实现，不能作为独立项目来源。任务按仓库串行执行：

1. 仓库不存在时执行首次 `git clone` 到 `/data/repos/<repo>`；
2. 仓库已存在时执行 `git fetch --all --prune`；
3. 单仓库失败重试 1 次；
4. 记录最后成功时间、最后成功 commit 和最后失败原因。

同步任务只更新镜像，不自动 checkout 到开发分支，不创建 Worktree，不执行仓库脚本，也不自动 push。

推荐 timer 语义如下：

```ini
[Timer]
OnBootSec=5min
OnUnitActiveSec=10min
Persistent=true
```

同步服务读取 `REPOS_ROOT=/data/repos`，查询服务只读访问 `CODES_ROOT=/data/workbench/codes`。

### 3.2 查询时效边界

查询结果必须带项目、分支和最后同步时间。同步失败但存在上一次成功镜像时，必须明确提示代码可能不是最新；没有成功同步记录时，不输出代码结论。

当前不提供查询触发的单分支按需 fetch。需要更新镜像时等待下一次 systemd timer，或由受控运维操作显式执行同步。

### 3.3 安全约束

- Git 子进程使用参数数组调用，禁止 Shell 字符串拼接；
- 仓库名、分支、相对路径必须校验；
- 禁止绝对路径、`..` 路径穿越和执行仓库脚本；
- 查询服务只允许访问 Registry 中登记的仓库；
- 云端镜像池不作为可写开发目录。

---

## 4. Task Worktree 开发规范

### 4.1 一 Task 一 Worktree

- 一个 Task 只能关联一个 Worktree；
- 不支持同一 Task 创建多个 Worktree，也不支持跨项目 Worktree；
- Agent Session 必须使用该 Task 的唯一 Worktree；
- Worktree 清理后不可为同一 Task 重建，后续工作必须创建新 Task；
- 已删除 Task 的 Worktree 可以查询和清理，但不得新建或恢复。

### 4.2 创建流程

使用固定命令创建，不直接手工拼接任意路径：

```bash
./task worktree create <task-id>
```

创建流程必须完成并记录：

1. 校验 Task、项目和 Worktree 绑定关系；
2. 从最新 `origin/master` 创建或绑定开发分支；
3. 创建 `admin-workspace/.worktrees/<project>/<task-id>/`；
4. 配置 Husky；
5. 验证 Husky 生效；
6. 回写逻辑 `worktree_ref` 和创建时 commit；
7. 默认不改变 Task 状态，不自动 push。

`worktree_ref` 只保存项目、Task 和分支等逻辑引用，不保存物理绝对路径。

### 4.3 分支与基线

分支名遵循：

```text
feature/YYYYMMDD-<name>
bugfix/YYYYMMDD-<name>
```

开发分支必须基于最新 `origin/master`，不得基于 `dev`、`test`、`pre`、`pre-release` 或 `master` 的本地工作分支继续开发。环境集成分支之间禁止互相 Merge；需求通过干净的 `feature/*` 或 `bugfix/*` 分支进入对应环境。

示例：

```bash
git -C codes/admin_market fetch origin master
git -C codes/admin_market switch --no-track -c feature/20261012-example origin/master
git -C codes/admin_market worktree add .worktrees/admin_market/TASK-001 feature/20261012-example
```

若已存在绑定分支，创建流程必须校验其项目归属、命名和基线，不得静默改绑。

### 4.4 Push 边界

Worktree 创建、恢复和清理均不自动 push。首次推送及后续远程同步必须由用户或 Agent 以独立、明确的操作执行；系统不得因创建 Worktree、Session 或状态变化隐式推送代码。

---

## 5. Husky 配置与验证

创建 Worktree 后必须配置并验证 Git hooks：

```bash
git -C admin-workspace/.worktrees/<project>/<task-id> config core.hooksPath .husky
git -C admin-workspace/.worktrees/<project>/<task-id> config --get core.hooksPath
```

验证结果必须确认 `core.hooksPath` 为 `.husky`，并检查 `.husky` 目录及必要钩子可访问。若配置或验证失败，Worktree 创建流程失败，不得把 Worktree 标记为可用，也不得推进 Task 状态。

使用 Git Worktree 且复用依赖时，必须先执行项目要求的 Husky 安装/准备命令（例如 `pnpm run prepare`），再进行钩子验证。不得因为复用 `node_modules` 而跳过 hooks 配置。

---

## 6. 依赖复用与重新安装

- 未修改 `package.json` 或 lockfile 时，可以将主 checkout 的 `node_modules` 软链接到 Worktree；
- 只要 `package.json`、`pnpm-lock.yaml`、`package-lock.json`、`yarn.lock` 或等效 lockfile 发生变化，必须移除 `node_modules` 软链接；
- 依赖变化后必须在 Worktree 内重新安装，并重新执行项目要求的 prepare/Husky 设置与验证；
- 重新安装完成前不得把 Worktree 标记为可交付，也不得依赖主 checkout 的旧依赖继续校验。

Worktree 清理前需确认无未提交变更、无运行中的 Agent Session，并记录最后 commit、清理时间和未提交变更情况。默认拒绝清理含未提交变更的 Worktree；用户必须先提交、推送或单独明确丢弃变更。

---

## 7. 当前能力与已移除方案

### 当前能力

- `/data/repos/<repo>` 云端真实仓库与 `/data/workbench/codes/<repo>` 查询软链接；
- systemd timer 每 10 分钟同步；
- 本地 `admin-workspace/.worktrees/<project>/<task-id>/` 隔离开发；
- 一 Task 一 Worktree，清理后不可重建；
- `origin/master` 基线、规范分支名、Husky 验证、依赖变化后重新安装；
- 创建 Worktree 不自动 push。

### REMOVED：不得作为当前方案描述

- GitLab Webhook；
- `apps/codes-sync`；
- 查询触发的按需 fetch / lazy-fetch；
- **REMOVED**：`workbench-api` 内置 30 分钟 Cron 作为同步机制；
- `/var/workbench/codes`、`/data/workbench/repos` 等旧路径；
- 将云端查询镜像当作开发 Worktree；
- 创建 Worktree 后自动 push；
- 清理 Worktree 后为原 Task 自动重建。
