# Wiki Hub

Wiki Hub 是面向个人工作流的统一文档站点。项目实现文档与代码保存在各自项目 Git 仓库的 `docs/` 中；Wiki Hub 用 MkDocs NG 和 `mkdocs-multirepo-plugin` 聚合这些文档，并管理个人长期知识。

> 本仓库当前记录已选定的方案和配置方式。除 README 外，站点配置、迁移和部署流程尚未实现。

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
│   └── knowledge/             # 个人总结与跨项目知识
└── .github/workflows/         # 构建和部署到 GitHub Pages

projecta/
├── src/
└── docs/                      # 项目文档唯一正文
```

## 环境与本地预览

使用 MkDocs NG 作为 MkDocs 1.x 接口兼容的维护版本，并安装多仓库插件：

```bash
python -m pip install mkdocs-ng mkdocs-multirepo-plugin
mkdocs serve
```

本地预览使用 `mkdocs serve`；CI 或本地发布构建使用 `mkdocs build`。建议将生成的 `site/`、`.cache/` 和虚拟环境加入 `.gitignore`。

## 多仓库配置

在 `mkdocs.yml` 中配置 Hub 自己的知识目录和项目来源。示例：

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
      repos:
        - section: Project A
          import_url: https://github.com/<owner>/projecta?branch=main&docs_dir=docs
        - section: Project B
          import_url: https://github.com/<owner>/projectb?branch=main&docs_dir=handbook
```

`repos` 配置适合从项目仓库读取文档并按目录自动生成导航。仓库应明确指定默认分支和文档路径；不要依赖插件默认分支名。若某个项目仓库自带 `mkdocs.yml` 和导航，需要按插件的 `nav_repos` / `!import` 配置方式接入。

### 新增项目

1. 确认该项目 Git 仓库已有要聚合的 Markdown 文档目录。
2. 在 `mkdocs.yml` 的 `plugins.multirepo.repos` 下添加 `section` 和 `import_url`，设置仓库、分支与文档路径。
3. 本地运行 `mkdocs serve` 检查导航、页面和资源链接。
4. 提交 `mkdocs.yml`；CI 自动重新构建并发布 Hub。

删除来源配置只会让项目退出聚合站点，不会删除项目仓库或原始文档。

## 自动化

- **Hub 配置更新**：推送 `main` 后，GitHub Actions 构建 MkDocs 站点并部署到 GitHub Pages；另提供手动触发。
- **项目文档更新**：构建时 multirepo 插件从配置的远程分支读取文档。首期由 Hub 的定时工作流重建；如需近实时更新，后续可让项目仓库在 `docs/**` 变化时触发 Hub 的 `repository_dispatch`。
- **本地开发**：在项目仓库中直接编辑、提交 `docs/`；在 Hub 仓库中维护配置和个人知识。没有常驻同步进程，也不需要手动复制项目文档。
- **私有仓库**：CI 必须使用仅有读取权限的凭据访问来源仓库。multirepo 插件的 GitHub 集成使用 `GithubAccessToken` 环境变量；凭据只放在 GitHub Actions Secrets 中。

定时构建间隔决定网站反映项目文档更新的延迟；项目仓库的 push 事件不是 Hub 构建的默认触发器。

## 文档公开范围

项目源仓库可能包含内部资料，因此不能把所有导入内容自动发布到公开站点。

- 公开站点只配置明确允许公开的页面和附件。优先使用插件的显式文件导入/导航配置，或为公开材料维护独立的发布目录。
- 从导航中隐藏页面不等于将页面从构建产物中排除。公开构建应使用明确的导入白名单，或单独维护公开发布目录。
- GitHub Pages 按公开网站管理。源仓库私有不能自动保证生成的网站也私有。
- 如果要在线查看内部文档，先确定受访问控制的托管方式；不要将敏感内容部署到公开 Pages。

主题首期使用 MkDocs 自带的 `readthedocs` 主题，避免额外主题依赖。Material for MkDocs 已进入维护期，官方计划于 2027-05-05 结束维护；若未来改用它，需要单独评估后续主题迁移。

## Agent 开发与 Review

- 项目仓库中的 `AGENTS.md` 应要求 Agent 开发前读取相关 `docs/`，改动代码后判断文档是否需要同步，并在 Review 结论说明文档变更或不需更新的理由。
- 项目代码和项目文档在同一 Git diff 中审查、提交。Hub 的聚合站点用于统一浏览和搜索，不替代项目内的文档审查。
- Hub 中的个人总结记录适用范围并链接到项目实现依据；项目实现细节只在项目仓库维护一份。

## 现有两个 Wiki 的迁移范围

首期只处理已指定的 `cumber-wiki` 和 `consignment_wiki`：

- 从 `cumber-wiki` 筛选个人总结和跨项目知识，整理到 Hub 的 `docs/knowledge/`；不是整库无差别搬迁。
- 将 `consignment_wiki` 中仍有效的项目实现文档归回对应项目仓库的 `docs/`，由项目 Git 管理，再从 Hub 配置导入。
- 迁移 Markdown、附件和链接时保留来源与上下文；Obsidian `[[wikilink]]`、嵌入等语法需转换或验证为站点支持的格式。
- 迁移前确认哪些文档可公开；合同、风控、客户资料和其他内部内容默认不发布。

## 首期落地顺序

1. 在本仓库建立 MkDocs NG 配置、首页、知识目录和 GitHub Pages 工作流。
2. 选择一个已指定 Wiki 中的少量页面，验证 Markdown、附件、链接、搜索和发布筛选。
3. 选择一个实际项目，在其 `docs/` 中保留项目原文档并接入 multirepo 配置。
4. 配置定时重建和私有来源仓库读取凭据，确认不同机器无需本地软连接即可构建。
5. 试点通过后，再迁移这两个 Wiki 中其余确认有效的内容。

## 参考

- [MkDocs NG](https://github.com/mkdocs-ng/mkdocs)
- [mkdocs-multirepo-plugin](https://github.com/jdoiro3/mkdocs-multirepo-plugin)
- [MkDocs multirepo 插件目录与兼容情况](https://catalog.mkdocs-ng.org/plugins/mkdocs-multirepo-plugin/)
- [Material for MkDocs 维护状态](https://github.com/mkdocs-ng/mkdocs/blob/main/docs/user-guide/is-mkdocs-still-maintained.md)
