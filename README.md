# Wiki Hub

Wiki Hub 是面向个人工作流的统一文档入口。它聚合各项目 Git 仓库中的 `docs`，并与个人长期知识建立链接，提供跨项目检索、在线浏览和 Agent 文档审查支持。

> 当前仓库记录初始化方案和演进计划。下文描述的是目标设计，不代表相应 CLI、同步服务或网站已经实现。

## 目标

- 项目实现文档与代码留在同一个项目 Git 仓库中，代码与文档可一起提交和 Review。
- 个人总结和跨项目知识集中管理，并链接回项目中的实现依据，减少重复和冲突。
- 从统一入口按项目或主题查找知识，不要求用户记住文档所在机器或仓库。
- 通过远程仓库清单动态接入新项目，不依赖本机软连接或 Git submodule。
- 自动构建在线文档站，并默认不发布未明确允许公开的内容。

## 设计原则

1. **项目仓库是项目文档事实源**：`<project-repo>/<docs-path>` 中的 Markdown 与代码共同演进。
2. **Wiki Hub 是聚合与知识层**：保存项目登记、跨项目索引、个人总结和知识条目；项目文档镜像为生成内容，不作为第二份可编辑正文。
3. **远程仓库是跨机器边界**：项目登记使用 Git 远程地址、分支和文档路径，不将本机绝对路径写入共享配置。
4. **自动化优先**：同步、索引、链接检查和站点构建由 CLI/后台任务/CI 执行，用户只在新增项目或处理冲突时介入。
5. **默认私有，明确发布**：项目和页面默认不进入公开站点，只有显式允许发布的内容才参与构建。

## 目标结构

```text
wiki_hub/
├── README.md
├── hub.yaml                    # 项目源仓库和发布策略登记
├── knowledge/                  # 个人总结与跨项目知识
├── projects/                   # 项目入口、索引和项目知识导航
└── .generated/                 # 从项目仓库同步生成的只读文档镜像
```

项目仓库保持自身结构：

```text
projecta/
├── src/
└── docs/                        # 项目文档唯一正文，与代码同仓库
```

`.generated/` 可在本地供 Obsidian 和检索工具读取，也可在 CI 构建时临时生成；它不作为人工编辑的第二份文档库提交。跨项目总结位于 `knowledge/`，通过稳定的项目 ID 和文档路径链接到项目来源。

## 项目登记

目标清单示例：

```yaml
version: 1
projects:
  projecta:
    title: Project A
    repository: https://github.com/owner/projecta.git
    ref: main
    docs_path: docs
    enabled: true
    publish:
      default: false
      paths: []
```

登记不保存本机工作区路径。不同机器通过同一份清单获取相同来源；本机已有仓库时复用本地 checkout，否则将项目文档拉取到生成缓存。

## 目标 CLI

命令名称和参数可在实现阶段根据实际使用调整。初步接口：

```text
wiki-hub project add projecta --repo <git-url> --docs-path docs --ref main
wiki-hub project list
wiki-hub project set projecta --docs-path handbook
wiki-hub project remove projecta
wiki-hub sync [projecta|--all]
wiki-hub search "认证流程"
wiki-hub site build
wiki-hub site publish
```

`project add` 应完成登记校验、生成项目入口、检查远程仓库和文档路径，并把项目纳入同步、检索和站点构建配置。`project remove` 只移除登记和生成的镜像，不删除项目 Git 仓库或其原始文档。

## 自动化流程

### 本机同步

- 首次运行 `wiki-hub bootstrap` 后读取共享清单，准备项目文档缓存和检索索引。
- 后台同步任务在登录后启动，并在 Obsidian/Agent 查询前刷新；定期检查远程分支更新。
- 同步时只更新 `.generated/`，绝不覆盖项目仓库中的源文档或 `knowledge/` 中的人工笔记。
- 网络不可用时保留上次成功的镜像，并清楚标记镜像对应的远程提交和更新时间。

### 在线索引与部署

- CI 根据 `hub.yaml` 获取启用项目的指定 ref 和 `docs_path`，生成临时聚合内容。
- 文档有新提交时重新索引和构建；第一阶段可使用定时检查与手动触发，后续再增加仓库 push 事件触发。
- 站点生成器优先评估 Quartz，以兼容 Obsidian 风格 Markdown、内部链接和附件。
- 站点只包含显式加入发布 allowlist 的页面；发布前检查断链、缺失附件和未授权路径。
- 对私有项目，CI 使用最小权限凭据读取仓库；不把凭据或私有文档写入公开构建产物。

### Agent 开发与 Review

- 项目仓库保留简短的 `AGENTS.md`/等效指引：开发前读取相关 `docs`，结束前检查文档影响。
- 文档与代码在同一项目 Git diff 和提交中审查，不需要 Hub 再同步一份可编辑副本。
- Hub 的跨项目检索提供主题总结和来源定位；Agent 需要时回到对应项目仓库核对实现。
- Review 结果需明确说明文档已更新，或记录无需更新的原因。

## 发布安全

- 发布默认关闭，逐项目、逐路径启用。
- 私人笔记、合同、凭据、客户资料和内部风控材料不得仅因位于已登记仓库就自动公开。
- GitHub Pages 等静态站点应按公开网站处理；源仓库私有不等于生成的网站私有。
- 部署使用 CI 生成的筛选后站点，不直接发布完整源仓库或 `.generated/`。

## 初始化路线

1. **定义配置与边界**：确定 `hub.yaml`、项目 ID、文档路径、发布 allowlist 和生成目录约定。
2. **实现 CLI 基础**：完成 `bootstrap`、项目增删改查、来源校验、同步和状态报告。
3. **建立可检索聚合**：生成稳定目录镜像与索引，检查 Obsidian 链接、附件和重复路径。
4. **接入 Agent 流程**：生成项目文档指引和 Review 检查要求，让文档影响进入每次代码任务。
5. **构建在线站点**：用 Quartz 评估 Obsidian 语法兼容度，加入发布 allowlist、CI 构建和部署。
6. **试点迁移**：先接入一个项目验证多机器同步、Agent Review 和网站发布，再批量登记其他项目。

## 暂不纳入首期

- 不把项目文档迁出项目仓库。
- 不把 Git submodule 作为统一聚合机制。
- 不把软连接/目录联接作为跨机器方案。
- 不自动改写或覆盖项目文档，不默认公开任何内容。
- 暂不建设自定义数据库或完整文档服务端；优先使用 Git、Markdown、CLI 和静态站点构建。
