# 模块 07：系统集成与部署运行方案

> **方案定位**：将当前组件模块（task 核心服务、workbench-web、Companion、codes 镜像池和 nimbus 发布引擎）组装为目标部署拓扑，并定义 G5 后在云主机落地的端到端集成工程规范。飞书/机器人属于 FUTURE，不进入当前装配、操作面或验收。

---

> REMOVED：Webhook 服务、8081 端口、30 分钟调度、3 秒同步承诺、懒加载 fetch、npm/私仓分发均不属于当前方案。


```text
┌────────────────────────────────────────────────────────────────────────┐
│                              开发者终端                                 │
│  [task CLI] ───(HTTP / Bearer Token)───┐                              │
└────────────────────────────────────────┼───────────────────────────────┘
┌────────────────────────────────────────┼───────────────────────────────┐
│                             浏览器 Web 端                              │
│  [workbench-web SPA] ──(HTTP / Cookie)─┤                              │
└────────────────────────────────────────┼───────────────────────────────┘
                                         ▼
┌────────────────────────────────────────────────────────────────────────┐
│                       云主机常驻环境 (Cloud Host)                      │
│                                                                        │
│   ┌──────────────────────────────────────────────────────────────┐     │
│   │ 1. API 网关与业务服务 (workbench-api: 端口 8080)             │     │
│   │    • 承接 CLI / Web 请求   • 任务状态机控制   • 鉴权校验     │     │
│   └───────────────┬──────────────────────────────┬───────────────┘     │
│                   │ 读写数据库                   │ 触发/状态查询       │
│                   ▼                              ▼                     │
│   ┌──────────────────────────────────────────────────────────────┐     │
│   │ 2. OPS 提供的 MySQL 数据库 (端口 3306)                        │     │
│   │    • Workbench 只消费连接配置，实例、网络、备份由 OPS 运维     │     │
│   └──────────────────────────────────────────────────────────────┘     │
│                   │                                                    │
│                   ▼                                                    │
│   ┌──────────────────────────────┐                                     │
│   │ 3. Companion / Provider      │                                     │
│   │    执行桥接                   │                                     │
│   │    • 仅桥接用户明确发起的     │                                     │
│   │      受控操作                 │                                     │
│   │    • 不承担独立业务授权       │                                     │
│   └───────────────┬──────────────┘                                     │
│                   │                                                     │
│                   ▼                                                     │
│   ┌──────────────────────────────────────────────────────────────┐      │
│   │ 4. 代码查询池                                                │      │
│   │    • systemd timer 每 10 分钟执行一次同步                  │      │
│   │    • 真实仓库 /data/repos/<repo>，入口 /data/workbench/codes/<repo> │ │
│   └──────────────────────────────────────────────────────────────┘      │
└────────────────────────────────────────────────────────────────────────┘
```

### 组件通信契约表

| 调用方 | 被调用方 | 通信协议 | 鉴权方式 | 核心业务行为 |
| :--- | :--- | :--- | :--- | :--- |
| **`task` CLI** | **`workbench-api`** | HTTP REST | `Authorization: Bearer <Token>` | 任务查阅 (`list`)、新增 (`add`)、状态变更 (`update`) |
| **`workbench-web`**| **`workbench-api`** | HTTP REST / SSE | HttpOnly/Secure/SameSite Cookie | 看板泳道展示、候选需求接入、抽屉元数据拉取 |
| **systemd timer** | **GitLab / 代码查询池** | Git CLI / SSH | 主机 Deploy Key | 每 10 分钟串行 `git fetch --all --prune`，失败重试一次并记录结果 |
| **`claude-im` / 飞书机器人** | **FUTURE** | 不进入当前装配、操作面、通信契约或验收；未来重新立项时另行定义身份映射、查询和回调边界 |
| **`nimbus-release`**| **Nimbus 平台** | HTTPS REST | 云端集中配置的 Nimbus Token | 触发多环境构建流水线并长轮询结果 |


---

## 2. 统一身份鉴权打通

```text
       ┌─────────── 用户名 / 密码注册与登录 ───────────┐
       │                                              │
       ▼                                              ▼
[workbench-web 登录]                              [task CLI 登录]
注册或登录后建立 HttpOnly/Secure/Lax              终端运行 `./task login`
Web Session Cookie                                  通过 API 获取单一 CLI Bearer Token
       │                                              │
       └──────────────────────┬───────────────────────┘
                              ▼
                 统一匹配至 MySQL `users` 表记录
                 所有新建 Task 记录当前创建人

飞书/机器人身份映射、OpenID、回调和卡片确认属于 FUTURE，
不进入当前认证链路、部署装配或验收。 
```

---

## 3. 云主机部署编排方案 (Docker Compose)

在云主机部署根目录下编排常驻服务。MySQL 实例由 OPS 提供和运维，Workbench 只通过 OPS 提供的连接信息访问，不在本 Compose 中创建数据库服务：

```yaml
version: '3.8'

services:
  # 1. API 网关与核心服务
  workbench-api:
    build:
      context: ./services/api
    container_name: workbench-api
    restart: always
    ports:
      - "8080:8080"
    environment:
      NODE_ENV: production
      DATABASE_URL: ${OPS_DATABASE_URL}
      JWT_SECRET: ${JWT_SECRET}
      NIMBUS_TOKEN: ${NIMBUS_TOKEN}
    
  # Webhook 服务已移除（REMOVED）：代码同步由 systemd timer 统一负责。

  # 飞书机器人服务属于 FUTURE，不进入当前 Compose 装配或验收。
  # 未来若重新立项，必须单独定义身份、网络、凭据和操作绑定边界。
  # 2. Web 控制台前端
  workbench-web:
    build:
      context: ./services/web
    container_name: workbench-web
    restart: always
    ports:
      - "80:80"
    depends_on:
      - workbench-api
```

---

## 4. 云主机一键初始化与装配脚本 (`scripts/cloud-bootstrap.sh`)

新云主机交付时，执行该脚本完成云端只读查询池、软链接和 Workbench 服务装配；OPS MySQL 连接配置需在服务启动前由 OPS 提供。

```bash
#!/usr/bin/env bash
set -e

echo "=== 1. 创建基础目录结构 ==="
mkdir -p /data/repos
mkdir -p /data/workbench/codes

# 示例伪代码：运行时范围必须由 Project Registry 生成；此处仅表示 Registry 返回的目标集合。
mapfile -t REPOS < <(workbench registry list-sync-targets --format names)

echo "=== 2. 初始化/同步云端只读代码查询池 ==="
cd /data/repos
for repo in "${REPOS[@]}"; do
  if [ ! -d "$repo" ]; then
    echo "Cloning read-only query checkout: git.company.com:frontend/$repo.git..."
    git clone "git@git.company.com:frontend/$repo.git" "$repo"
  else
    echo "Updating query checkout..."
    git -C "$repo" fetch --all --prune
  fi
done

echo "=== 3. 建立 codes/ 统一软链接目录 ==="
cd /data/workbench/codes
for repo in "${REPOS[@]}"; do
  ln -sfn "/data/repos/$repo" "$repo"
done

echo "=== 4. 启动容器编排服务 ==="
cd /data/workbench
docker compose up -d

echo "=== 基础装配命令执行完成，请继续按 DOC/SANDBOX/RUNTIME 流程完成健康检查与分层验收 ==="
```

---

## 5. 端到端验收与巡检清单 (Acceptance Checklist)

> 本清单是系统集成模块级部署/巡检清单，不替代 `05-质量验证与验收/` 的跨模块 DOC/SANDBOX/RUNTIME 总验收方案。以下条目是执行设计，未有相应真实证据时不得标记为已通过。

- [ ] **1. CLI 链路验证**：在任意本地终端运行 `./task login`，按认证流程登录后运行 `./task list`，确认返回任务数据；不把未定义的毫秒/秒级响应当作通过条件；
- [ ] **2. Web 看板验证**：浏览器打开 `http://workbench.internal`，确认 6 大泳道正常展现，能点击【获取候选需求】并接入新 Task；
- [ ] **3. 代码镜像同步验证**：确认主机 systemd timer 每 10 分钟执行一次全量同步，失败重试一次并留下日志/结果记录；
- [ ] **4. 飞书机器人与 Multica 查询验证**：FUTURE，不进入当前验收；未来重新立项后另行定义测试范围和证据要求；本阶段只验证 Registry 驱动的代码同步、只读查询入口及同步状态。
- [ ] **5. 上线归档闭环验证**：针对任意处于 `pre` 阶段的任务，确认 Workbench API 查询到生产 CI `SUCCESS` 后执行 `pre → done`；构建中、失败、非生产环境或查询异常时拒绝归档，不额外强制 MR、Release Tag、BPM 审批或部署终态。

---

## 6. 详细设计子文档索引

- [07-1-云主机基础拓扑与Docker容器编排设计.md](./07-1-云主机基础拓扑与Docker容器编排设计.md)：服务网络拓扑、生产 Docker Compose 编排与端口映射；
- [07-2-云端代码镜像池与定时拉取自愈方案.md](./07-2-云端代码镜像池与定时拉取自愈方案.md)：systemd timer 每 10 分钟同步、串行执行、失败重试一次；Webhook、3 秒同步和懒加载 fetch 已移除；
- [07-3-统一身份鉴权与跨端认证打通方案.md](./07-3-统一身份鉴权与跨端认证打通方案.md)：用户名/密码注册登录、HttpOnly Session Cookie、单一 CLI Bearer Token 与 Companion 边界；飞书身份映射属于 FUTURE；
- [07-4-自动化一键装配脚本与端到端验收方案.md](./07-4-自动化一键装配脚本与端到端验收方案.md)：服务器自动化装配与一键验收测试用例；
- [07-5-开发仓库Monorepo工程规范与分发交付设计.md](./07-5-开发仓库Monorepo工程规范与分发交付设计.md)：平台开发仓 `admin-workbench` Monorepo 架构、依赖管理、本地开发拓扑、分发交付流水线及跨组件契约防漂移保障机制。


