# Wiki Hub

Wiki Hub 是面向个人工作流的统一文档站点。项目实现文档与代码保存在各自项目 Git 仓库的 `docs/` 中；Wiki Hub 用 MkDocs NG 和 `mkdocs-multirepo-plugin` 聚合明确允许发布的页面，并管理个人长期知识。

> 当前已配置 Financehub App 作为首个聚合来源，以及 GitHub Pages 自动构建部署流程。个人知识迁移和其他项目接入尚未完成。

## 决策

- **文档事实源**：项目仓库的 `docs/` 是项目文档唯一正文，与代码一起提交和 Review。
- **聚合方式**：在本仓库的 `mkdocs.yml` 配置项目 Git 地址、分支和文档目录。multirepo 插件在构建时读取这些远程来源；不复制维护第二份正文，不用 submodule 或软连接。
- **个人知识**：个人总结和跨项目知识保存在本仓库的 `docs/knowledge/`，以 Markdown 链接指向项目文档。
- **项目登记**：新增项目就是在 `mkdocs.yml` 增加一个来源配置。首期不开发自定义 CLI、同步服务或数据库。
- **跨机器**：Hub 配置引用远程仓库和分支，不依赖某台机器的本地路径。

## 仓库布局

```text
wiki_hub/
├── mkdocs.yml                 # 站点配置和项目来源登记
├── docs/
│   ├── index.md               # Hub 首页和知识入口
│   ├── knowledge/             # 个人总结与跨项目知识
│   └── stylesheets/extra.css  # 主题宽屏布局与排版微调
└── .github/workflows/         # 构建和部署到 GitHub Pages

projecta/
├── src/
└── docs/                      # 项目文档唯一正文
```

## 环境与本地预览

使用 Python 3.12 安装锁定版本的 MkDocs NG 和多仓库插件：

```bash
python -m pip install -r requirements.txt
mkdocs serve
```

本地预览使用 `mkdocs serve`；CI 或本地发布构建使用 `mkdocs build`。建议将生成的 `site/`、`.cache/` 和虚拟环境加入 `.gitignore`。

## 多仓库配置

在 `mkdocs.yml` 中配置 Hub 自己的知识目录和项目来源。公开站点使用 `nav_repos.imports` 显式列出允许发布的文件，不用自动导入整个 `docs/`：

```yaml
site_name: Wiki Hub
site_url: https://<owner>.github.io/wiki_hub/
docs_dir: docs

theme:
  name: readthedocs

plugins:
  - search
  - multirepo:
      cleanup: true
      nav_repos:
        - name: financehub-app
          import_url: https://github.com/cumbersun/financehub-app?branch=master
          imports:
            - docs/prd.md
            - docs/prd-membership.md
            - docs/db-membership.md
            - docs/state.md
nav:
  - Financehub App:
      - 需求说明: financehub-app/docs/prd.md
      - 会员模块功能设计: financehub-app/docs/prd-membership.md
      - 会员模块数据库设计: financehub-app/docs/db-membership.md
      - 状态管理机制: financehub-app/docs/state.md
```

试点时 `repos` 自动导入会将 SQL 附件和仓库其他位置的嵌套 `src/docs/` 页面也带入构建产物。公开发布因此使用显式文件白名单；新增文件须经确认后再列入 `imports` 和导航。若需导入某个仓库自带的导航，可评估插件的 `!import` 方式，但仍需检查最终构建产物的文件范围。

### 新增项目

1. 确认该项目 Git 仓库已有要聚合的 Markdown 文档目录。
2. 在 `mkdocs.yml` 的 `plugins.multirepo.nav_repos` 下添加项目来源，并逐个列出允许公开的文件。
3. 本地运行 `mkdocs serve` 检查导航、页面和资源链接。
4. 提交 `mkdocs.yml`；CI 自动重新构建并发布 Hub。

删除来源配置只会让项目退出聚合站点，不会删除项目仓库或原始文档。

## 自动化

- **Hub 配置更新**：推送 `main` 后，`.github/workflows/deploy.yml` 构建 MkDocs 站点并部署到 GitHub Pages；另提供手动触发。
- **项目文档更新**：每 6 小时定时重建，multirepo 插件从配置的远程分支读取白名单文件。后续如需近实时更新，可让项目仓库在 `docs/**` 变化时触发 Hub 的 `repository_dispatch`。
- **本地开发**：在项目仓库中直接编辑、提交 `docs/`；在 Hub 仓库中维护配置和个人知识。没有常驻同步进程，也不需要手动复制项目文档。
- **私有仓库**：CI 必须使用仅有读取权限的凭据访问来源仓库。multirepo 插件的 GitHub 集成使用 `GithubAccessToken` 环境变量；凭据只放在 GitHub Actions Secrets 中。

定时构建间隔决定网站反映项目文档更新的延迟；项目仓库的 push 事件不是 Hub 构建的默认触发器。GitHub Actions 的定时任务按 UTC 执行，且工作流文件必须位于默认分支才会触发。

## 文档公开范围

项目源仓库可能包含内部资料，因此不能把所有导入内容自动发布到公开站点。

- 公开站点当前仅配置 Financehub App 的 4 个 Markdown 页面；`v1.sql` 和 `src/docs/ThemeUsageGuide.md` 未导入。
- 公开站点只配置明确允许公开的页面和附件。使用显式文件导入白名单，或为公开材料维护独立的发布目录。
- 从导航中隐藏页面不等于将页面从构建产物中排除。公开构建应使用明确的导入白名单，或单独维护公开发布目录。
- GitHub Pages 按公开网站管理。源仓库私有不能自动保证生成的网站也私有。
- 如果要在线查看内部文档，先确定受访问控制的托管方式；不要将敏感内容部署到公开 Pages。

站点使用 `mkdocs-ng-material` 主题，并通过 `docs/stylesheets/extra.css` 扩展宽屏布局。该包是 Material for MkDocs 的 MkDocs NG 维护分支；上游 Material 计划于 2027-05-05 结束维护，NG 分支继续维护安全与兼容性修复。

## Agent 开发与 Review

- 项目仓库中的 `AGENTS.md` 应要求 Agent 开发前读取相关 `docs/`，改动代码后判断文档是否需要同步，并在 Review 结论说明文档变更或不需更新的理由。
- 项目代码和项目文档在同一 Git diff 中审查、提交。Hub 的聚合站点用于统一浏览和搜索，不替代项目内的文档审查。
- Hub 中的个人总结记录适用范围并链接到项目实现依据；项目实现细节只在项目仓库维护一份。

## 现有两个 Wiki 的迁移范围

首期接入 Financehub App 验证聚合和自动发布；迁移 `cumber-wiki` 和 `consignment_wiki` 时按内容类型分别处理：

- `cumber-wiki` 已将确认纳入范围的 Markdown 文档与相关附件迁入 `docs/knowledge/cumber-wiki/`，保留目录结构；个人知识索引单独维护。后续新增内容继续逐批确认是否适合公开。
- 将 `consignment_wiki` 中仍有效的项目实现文档归回对应项目仓库的 `docs/`，由项目 Git 管理，再从 Hub 配置导入。
- 迁移 Markdown、附件和链接时保留来源与上下文；Obsidian `[[wikilink]]`、嵌入等语法需转换或验证为站点支持的格式。
- 迁移前确认哪些文档可公开；合同、风控、客户资料和其他内部内容默认不发布。

## 首期落地顺序

1. 已完成：加入 Financehub App 的 4 个 Markdown 页面白名单、首页和 Pages 自动部署工作流。
2. 首次推送后在仓库 Settings → Pages 将 Source 设为 GitHub Actions，并检查 Actions 构建和发布结果。
3. `cumber-wiki` 已完成本轮文档迁移；`consignment_wiki` 后续按项目归属与公开范围逐批处理。
4. 如接入私有来源，改用受访问控制的站点托管方式，并为 CI 配置只读仓库凭据；不要将私有内容部署到公开 Pages。

## 参考

- [MkDocs NG](https://github.com/mkdocs-ng/mkdocs)
- [MkDocs NG Material](https://github.com/mkdocs-ng/mkdocs-material)
- [mkdocs-multirepo-plugin](https://github.com/jdoiro3/mkdocs-multirepo-plugin)
- [MkDocs multirepo 插件目录与兼容情况](https://catalog.mkdocs-ng.org/plugins/mkdocs-multirepo-plugin/)
- [Material for MkDocs 维护状态](https://github.com/mkdocs-ng/mkdocs/blob/main/docs/user-guide/is-mkdocs-still-maintained.md)
