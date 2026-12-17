# 子计划 7.1：云主机基础拓扑与 Docker 容器编排设计

> **所属模块**：07-系统集成与部署运行方案  
> **设计目标**：定义云主机上的服务容器拓扑、端口暴露、持久化存储卷规划与完整的生产级 Docker Compose 编排。

---

## 1. 云主机端口与网络拓扑

MySQL 实例由 OPS 提供和运维，Workbench 不在 Docker Compose 中创建或暴露 MySQL。OPS 负责实例、3306 网络访问、备份和账号治理；Workbench 只使用 OPS 提供的连接串。

| 服务名称 | 容器名称 | 内部端口 | 宿主机映射端口 | 作用说明 |
| :--- | :--- | :--- | :--- | :--- |
| **OPS MySQL 8.0** | 外部 OPS 实例 | 3306 | 由 OPS 控制 | Workbench 通过连接配置访问 |
| **API 网关与业务服务** | `workbench-api` | 8080 | 无（仅 `workbench-net` 内部） | REST API、状态机、鉴权；同步由主机 systemd timer 执行，API/query 只读代码池 |
| **Lark/Feishu 机器人** | 不部署（FUTURE 设计储备） | — | — | 当前部署、环境变量、凭据和 UAT 均排除；未来重新立项后另行评审 |
| **Web 控制台** | `workbench-web` | 80 | 无（仅 `workbench-net` 内部） | 前端看板 SPA，由 gateway 反向代理 |

---

> REMOVED：Webhook 服务、8081 端口和容器内定时同步不再属于当前方案。代码同步由云主机 systemd timer 调用固定脚本完成。
>
> 历史说明：Lark/Feishu 机器人设计曾作为候选拓扑输入保留；依据 DEC-013 与 DEC-023，当前仅保留 FUTURE 追溯，不进入 Compose、`.env.production`、当前部署或 UAT。


```yaml
version: '3.8'

networks:
  workbench-net:
    driver: bridge

services:
  # 1. 统一反向代理网关 (Nginx Gateway: 唯一对外暴露 80/443)
  workbench-gateway:
    image: nginx:1.25-alpine
    container_name: workbench-gateway
    restart: always
    networks:
      - workbench-net
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - workbench-api
      - workbench-web

  # 2. API 核心服务（数据库由 OPS 提供；代码同步由 systemd timer 负责）
  workbench-api:
    image: workbench-api:latest
    container_name: workbench-api
    restart: always
    networks:
      - workbench-net
    environment:
      NODE_ENV: production
      DATABASE_URL: ${OPS_DATABASE_URL}
      JWT_SECRET: ${JWT_SECRET}
      NIMBUS_API_BASE: ${NIMBUS_API_BASE}
      NIMBUS_TOKEN: ${NIMBUS_TOKEN}
      REPOS_ROOT: /data/repos
      CODES_ROOT: /data/workbench/codes
    volumes:
      - /data/repos:/data/repos:ro       # API/query 只读；由主机 systemd 同步进程维护
      - /data/workbench:/data/workbench:ro # API/query 只读；同步 writer 不经 API 容器


  # 3. Web 控制台前端静态资源
  workbench-web:
    image: workbench-web:latest
    container_name: workbench-web
    restart: always
    networks:
      - workbench-net
    depends_on:
      - workbench-api
```

---

## 2. 当前网络绑定、防火墙与读写权限边界

- `workbench-gateway` 是当前唯一公共入口（DEC-022），仅绑定宿主机 `80/443`；主机防火墙仅允许批准的 HTTP/HTTPS 入站，直接外部访问 `8080`、容器 Web `80`、Docker bridge 和 OPS MySQL 端口一律拒绝。
- `workbench-api:8080` 与 `workbench-web:80` 只在 `workbench-net` 内部监听/可达，不配置宿主机端口发布；API/Web 不得绕过 gateway 形成第二公共入口。
- 主机 `systemd timer` 同步进程是 `REPOS_ROOT`/代码池的唯一 writer；其余 API/query、Web 和 gateway 只读或代理，不得写入同步目录。API/query 读取 `/data/repos`、`/data/workbench` 使用只读挂载；同步 writer 不经 API 容器写入。
- 以上 bind、firewall 和最小权限规则是已批准的 DOC 拓扑边界；实际 Compose/Nginx/systemd/主机配置、云主机验证和部署仍为 deferred，不在本次执行。

## 3. 环境变量配置模板 (`.env.production`)

```env
# 基础服务
NODE_ENV=production
TZ=Asia/Shanghai

# 数据库连接由 OPS 提供
OPS_DATABASE_URL=mysql://<ops-user>:<ops-password>@<ops-mysql-host>:3306/workbench

# 安全密钥
JWT_SECRET=<replace-with-secret>
# Git 凭据由同步主机环境配置，不使用 Webhook Secret

# Lark/Feishu 当前不属于部署输入；未来重新立项后单独提供凭据并完成安全/权限评审。
# Nimbus 构建平台
NIMBUS_API_BASE=https://<nimbus-host>
NIMBUS_TOKEN=<replace-with-token>
```

---

### 3.1 已冻结运维参数（PARAM-03/05/06/07；2026-10-21 G2 评审裁决冻结）

- **日志（PARAM-03）**：JSON Lines，字段枚举 `timestamp`（UTC ISO8601）/`level`(`debug`|`info`|`warn`|`error`)/`service`/`reqId`/`traceId`/`msg`，错误必带 `error_class`；Docker `max-size=100m`、`max-file=5`、保留 14 天；脱敏 = 字段黑名单（`authorization`/`cookie`/`token`/`password`/`secret` 及值模式）替换 `[REDACTED]`，脱敏失败宁可丢字段；日志不替代 PARAM-17 审计；轮转 SANDBOX 验证为 deferred 义务；服务内不设内置告警器，error 级由运维侧采集判定。
- **备份（PARAM-05）**：每日 03:00 mysqldump gzip 全备落盘 `/data/workbench/backups/daily/`，目录权限 0700、文件 0600，不额外加密（凭据均哈希/引用；如需加密后续评审），保留 30 天；每周日解压校验，校验失败写告警日志（PARAM-02 通道）并标记上次校验失败状态；远端副本 = FUTURE。
- **RPO/RTO（PARAM-06）**：RPO ≤ 24h、RTO ≤ 30min；演练标准 = SANDBOX 恢复演练计时 ≤ 30min 达标（deferred 义务）；责任角色 Platform Ops。
- **恢复演练（PARAM-07）**：`bash scripts/db-restore.sh <backup_file>`；窗口 = 每次生产部署前必须一次 SANDBOX 恢复演练 + 每季度例行一次；物证 = 演练记录（时间/输入/耗时/结果）写运维日志目录并登记 deferred 台账；演练失败 = 部署阻断项，回 D8 Runbook 整改。
