# Claude Code Plugin 机制总结

> 本文总结 Claude Code 中 plugin 的发现、注册、组件装配、运行时环境变量与外部程序集成方式。内容基于此前对官方文档机制的归纳，不依赖具体仓库实现。

## 1. 总体心智模型

Claude Code 对 plugin 的处理，不是“把整个插件目录一次性读进 prompt”，而是分成三层：

1. **注册层**：发现插件、读取 `plugin.json`、识别目录结构、建立组件注册表。
2. **连接/初始化层**：启动需要运行的组件，如 MCP、LSP、monitor，合并 hooks，准备 PATH。
3. **按需展开层**：在真正调用某个 skill、agent、tool 或 resource 时，才把具体内容或能力接入当前执行流程。

因此 plugin 更像一个“能力包”，而不是一个单独的 skill 文件夹。

---

## 2. Plugin 的来源

Claude Code 可以从多种来源识别 plugin：

### 2.1 Marketplace plugin

这是通过官方 marketplace 安装的插件。安装后 Claude 会在本地准备一个插件运行根目录，并在当前会话或下次重启时加载。

特点：
- 安装后通常需要 `/reload-plugins` 才在当前会话完整生效。
- Marketplace plugin 的运行目录可能会随升级而变化。
- 不应依赖某个固定缓存绝对路径。

### 2.2 本地目录插件

通过类似 `--plugin-dir <path>` 的方式临时加载一个目录作为 plugin root。

### 2.3 远程 URL / zip 插件

通过类似 `--plugin-url <url>` 临时加载。

### 2.4 skills-directory plugin

这是一个特殊模式：如果某个 Claude 约定的 skills 目录下，有子目录包含：

```text
.claude-plugin/plugin.json
```

Claude 会把该目录当作一个 plugin，而不是普通 skill 目录。

常见 skills 目录示例：
- `~/.claude/skills/`
- `./.claude/skills/`

例如：

```text
~/.claude/skills/my-plugin/.claude-plugin/plugin.json
```

就可能被识别为一个 plugin。

---

## 3. Plugin 的关键路径

### 3.1 插件根目录：`CLAUDE_PLUGIN_ROOT`

Claude 为每个 plugin 维护一个**运行时插件根目录**，并通过环境变量暴露为：

```bash
CLAUDE_PLUGIN_ROOT
```

它表示：
- 当前 plugin 的实际根目录
- `plugin.json`、`skills/`、`agents/`、`.mcp.json`、`.lsp.json` 等都从这里读取

注意：
- 这不是系统全局环境变量。
- 它不是 shell 登录后天然存在的变量。
- 它通常只会在 **Claude 启动插件相关组件时** 注入到对应进程环境中。

### 3.2 插件数据目录：`CLAUDE_PLUGIN_DATA`

Claude 还会为 plugin 分配一个稳定的数据目录，通过环境变量暴露为：

```bash
CLAUDE_PLUGIN_DATA
```

官方明确的物理目录约定是：

```text
~/.claude/plugins/data/{id}/
```

这个目录用于：
- 缓存
- 持久状态
- 安装依赖
- 生成产物
- node_modules / venv / 临时文件

**重要**：
- `~/.claude/plugins/data/{id}/` 不是插件源码加载目录。
- Claude 不应从这里加载 `plugin.json`、`SKILL.md`、`agents/` 等定义文件。
- 这些定义文件来自 `CLAUDE_PLUGIN_ROOT`。

### 3.3 Settings 相关路径

插件启用与 scope 会受 Claude settings 管理。常见 settings 文件：

- 用户级：`~/.claude/settings.json`
- 项目级：`./.claude/settings.json`
- 本地级：`./.claude/settings.local.json`

这些 settings 决定：
- 哪些 plugin 被启用
- 哪些 plugin 作用于当前项目/会话
- 项目 plugin 是否随仓库共享

---

## 4. Plugin 根目录结构

一个典型 plugin root 结构如下：

```text
my-plugin/
├── .claude-plugin/
│   └── plugin.json
├── skills/
├── commands/
├── agents/
├── hooks/
│   └── hooks.json
├── monitors/
│   └── monitors.json
├── .mcp.json
├── .lsp.json
├── settings.json
├── bin/
├── themes/
└── ...
```

其中最关键的约定是：

### 4.1 Manifest 固定位置

Claude 用下面这个文件来认定一个目录是 plugin：

```text
<plugin-root>/.claude-plugin/plugin.json
```

也就是说，插件身份锚点不是根目录上的 `plugin.json`，而是固定在：

```text
.claude-plugin/plugin.json
```

### 4.2 默认组件位置

若 `plugin.json` 没有显式改路径，Claude 会按约定位置寻找：

- `skills/`
- `commands/`
- `agents/`
- `hooks/hooks.json`
- `monitors/monitors.json`
- `.mcp.json`
- `.lsp.json`
- `settings.json`
- `bin/`
- `themes/`

### 4.3 只有 `plugin.json` 在 `.claude-plugin/`

其他目录一般都放在 plugin root 直接下级，而不是放进 `.claude-plugin/`。

---

## 5. 注册层：Claude 在加载 plugin 时先做什么

Claude 的“注册层”可以理解为：

> 扫描候选 plugin root，读取 plugin manifest 和目录结构，生成一张插件注册表。

这个阶段主要做的事情有：

### 5.1 发现候选 plugin

Claude 会从：
- 已安装 plugin
- 当前 settings scope 中启用的 plugin
- 临时 `--plugin-dir` / `--plugin-url`
- skills-dir plugin

中枚举候选项。

### 5.2 读取 `.claude-plugin/plugin.json`

这是注册层最核心的一步。Claude 从中提取：

- `name`
- `description`
- `version`
- `author`
- 组件声明
- 用户配置声明
- 默认设置

其中最关键的是 `name`，因为它通常决定 plugin 的逻辑标识和名字空间前缀。

### 5.3 建立插件身份对象

注册层会形成一个逻辑身份对象，通常包括：

- plugin 名称 / id
- 描述 / 版本
- source（marketplace / dir / url / skills-dir）
- scope（user / project / local / managed / temporary）
- plugin root
- plugin data
- enabled 状态

### 5.4 扫描组件

Claude 会根据默认目录与 `plugin.json` 声明，扫描该 plugin 提供哪些组件：

- skills
- commands
- agents
- hooks
- MCP server 定义
- LSP server 定义
- monitors
- settings
- bin
- themes

此阶段更偏向“索引”，而非“执行”。

### 5.5 建立名字空间

Claude 会给 plugin 相关组件分配作用域名字，例如：

- skill：`plugin-name:skill-name`
- agent：`plugin-name:agent-name`
- MCP server：`plugin:plugin-name:server-name`

名字空间是在注册层确定的，不是运行时临时猜的。

---

## 6. `plugin.json` 在注册层中的作用

`plugin.json` 是插件的 manifest，主要用于告诉 Claude：

1. 这个 plugin 是谁
2. 它有哪些组件
3. 某些组件路径是否覆盖默认目录
4. 它允许哪些用户配置
5. 它的默认设置是什么

### 6.1 身份字段

典型包含：
- `name`
- `description`
- `version`
- `author`

其中 `name` 特别重要，会参与 skill/agent/server 的命名空间。

### 6.2 组件路径字段

manifest 可以显式声明组件路径，例如：
- `skills`
- `commands`
- `agents`
- `hooks`
- `mcpServers`
- `lspServers`
- `themes`
- `monitors`

### 6.3 覆盖默认扫描的效果

对于某些组件，一旦 manifest 显式指定路径，Claude 可能不再简单沿用默认目录扫描。

实用理解：
- skills / commands / agents 更像“扫描一组路径”
- hooks / MCP / LSP 更像“读取并合并配置对象”

---

## 7. 各类组件在注册层分别发生什么

### 7.1 Skills

注册层会：
- 扫描 `skills/` 或单个 `SKILL.md`
- 读取元信息与 description
- 注册 slash command / skill 入口
- 绑定 plugin namespace

但不会在这一层把 skill 正文全量塞进 prompt。

### 7.2 Commands

`commands/` 是旧格式兼容入口，本质上也会被注册为命令型能力。

### 7.3 Agents

注册层会：
- 扫描 `agents/`
- 提取名称、描述、路径
- 注册为可委派 agent
- 使其可在 `@` 补全中出现

### 7.4 Hooks

注册层会：
- 读取 `hooks/hooks.json`
- 验证结构
- 合并进总体 hook 注册表
- 标记来源为 plugin

### 7.5 MCP

注册层会：
- 读取 `.mcp.json`
- 形成待启动 server 列表
- 分配 server 名字空间
- 准备交给 MCP 子系统启动

### 7.6 LSP

注册层会：
- 读取 `.lsp.json`
- 注册语言服务器定义
- 准备后续启动

### 7.7 Monitors

注册层会：
- 读取 `monitors/monitors.json`
- 建立 monitor 定义
- 记录触发条件（如 always / on-skill-invoke）

### 7.8 `bin/`

注册层会：
- 发现 `bin/` 存在
- 记录该目录将被加入 PATH

### 7.9 `settings.json`

注册层会：
- 读取插件默认 settings
- 校验支持的字段
- 准备参与 settings 合成

---

## 8. 各组件在运行时如何“展开”

注册完以后，不同组件的展开方式不同。

### 8.1 Skills：按需加载正文

Skill 最典型：
- 启动时先知道有这个 skill
- 真正调用 `/plugin-name:skill-name` 时，才把 `SKILL.md` 正文装进当前任务上下文

因此：
- **注册早**
- **正文懒加载**

### 8.2 Agents：调用时构造 agent 上下文

Agent 会先被注册为可用 delegate，但具体 prompt 与子代理上下文通常在实际调用时参与构造。

### 8.3 Hooks：事件触发执行

Hooks 不是 prompt 文本，而是事件监听器。它们在：
- PreToolUse
- PostToolUse
- ConfigChange
- 等事件

发生时执行。

### 8.4 MCP：先连 server，再动态发现能力

MCP 不是扫描 markdown 文件，而是：
1. 插件注册并启动 server
2. Claude 连接 server
3. 动态发现：
   - tools
   - prompts
   - resources

所以 MCP 的“展开”是动态发现，不是静态文件展开。

### 8.5 MCP prompts

MCP prompt 不是 skill，但会在连接后被暴露为类似命令的入口。

### 8.6 MCP resources

MCP resource 会出现在 `@` 引用补全中，而不是 `/skill` 入口。

### 8.7 LSP

LSP 启动后为 Claude 提供：
- diagnostics
- go to definition / references
- hover / symbols
- 代码导航

### 8.8 Monitors

Monitors 是后台持续运行的组件，向 Claude 推送事件，不是一次性命令。

---

## 9. 名字空间与优先级

### 9.1 Plugin skill 的名字空间

Plugin skill 通常是：

```text
/plugin-name:skill-name
```

因此：
- plugin skill 更像“新增能力”
- 不直接和 project/user 的普通 skill 裸名冲突

### 9.2 Plugin agent 的优先级

根据此前总结，plugin agent 通常优先级较低，更像兜底补充项；更近层的 managed / CLI / project / user agent 可能覆盖同名定义。

### 9.3 Hooks 的合并

Plugin hooks 更像 merge，而不是简单覆盖。官方对精确执行顺序未完全公开。

### 9.4 MCP / LSP

它们更像是向系统注册额外 server，而不是覆盖单一对象。

---

## 10. Marketplace plugin 的本地路径与源码加载

这是最容易混淆的一点。

### 10.1 Claude 从哪里加载 plugin 定义

对于 marketplace plugin：
- Claude 从插件的本地运行根目录加载定义文件
- 这个根目录通过 `CLAUDE_PLUGIN_ROOT` 表示
- 这里包含：
  - `.claude-plugin/plugin.json`
  - `skills/`
  - `agents/`
  - `.mcp.json`
  - `.lsp.json`
  - `hooks/`
  - 等组件文件

### 10.2 不从 `~/.claude/plugins/data/` 加载源码

`~/.claude/plugins/data/{id}/` 不是源码加载目录。它只应放：
- 缓存
- 运行状态
- 持久数据
- 依赖
- 生成物

也就是说：
- `CLAUDE_PLUGIN_ROOT` = 插件定义与静态资源
- `CLAUDE_PLUGIN_DATA` = 插件运行数据

---

## 11. `CLAUDE_PLUGIN_ROOT` 什么时候能获取

### 11.1 不是系统环境变量

`CLAUDE_PLUGIN_ROOT` 不是系统级、登录 shell 常驻的变量。你不能默认在普通终端里 `echo $CLAUDE_PLUGIN_ROOT` 就拿到值。

### 11.2 Claude 何时知道它

Claude 在插件注册阶段，其实已经**内部知道**某个 plugin 的 root path，否则它无法读取 manifest 和组件。

但“Claude 知道这个路径”不等于“它已经把这个路径放进全局环境变量”。

### 11.3 什么时候注入为环境变量

通常在 Claude 代表 plugin 启动某个相关进程/命令时，才会把它注入进程环境，例如：
- hook 命令
- MCP server
- LSP server
- monitor
- plugin `bin/` 下脚本
- 其他插件相关外部进程

所以最准确的说法是：

- **Claude 在注册时内部知道 plugin root**
- **在插件执行上下文里才把它作为 `CLAUDE_PLUGIN_ROOT` 暴露**

---

## 12. 外部程序如何获取 `CLAUDE_PLUGIN_ROOT`

外部程序一般不能直接、可靠地“全局读取 Claude 当前会话中的 `CLAUDE_PLUGIN_ROOT`”，因为它不是系统级全局变量。

### 12.1 最推荐：让 Claude 直接启动外部程序

如果你的程序由 plugin 组件启动，那么程序里直接读取：

- `CLAUDE_PLUGIN_ROOT`
- `CLAUDE_PLUGIN_DATA`

即可。

示例：

#### Go
```go
pluginRoot := os.Getenv("CLAUDE_PLUGIN_ROOT")
pluginData := os.Getenv("CLAUDE_PLUGIN_DATA")
```

#### Node.js
```js
const pluginRoot = process.env.CLAUDE_PLUGIN_ROOT;
const pluginData = process.env.CLAUDE_PLUGIN_DATA;
```

#### Python
```python
import os
plugin_root = os.environ.get("CLAUDE_PLUGIN_ROOT")
plugin_data = os.environ.get("CLAUDE_PLUGIN_DATA")
```

### 12.2 推荐桥接：写入 `CLAUDE_PLUGIN_DATA`

若外部程序不是 Claude 直接启动，可以让 Claude 在 plugin 上下文里把 root 写到稳定文件，再由外部程序读取。

例如：

```bash
printf '%s\n' "$CLAUDE_PLUGIN_ROOT" > "$CLAUDE_PLUGIN_DATA/plugin-root"
```

或者写成 JSON：

```json
{
  "plugin_id": "my-plugin",
  "version": "1.2.3",
  "plugin_root": "/actual/runtime/root",
  "plugin_data": "/Users/you/.claude/plugins/data/my-plugin",
  "updated_at": "2026-07-22T12:34:56Z"
}
```

### 12.3 也可用本地 IPC

例如：
- localhost HTTP
- Unix socket
- named pipe

由 Claude 插件脚本把 `CLAUDE_PLUGIN_ROOT` 主动发给外部守护进程。

### 12.4 不推荐的方式

不建议：
- 从 `~/.claude/plugins/data/` 猜源码目录
- 硬编码 marketplace 插件缓存路径
- 扫描缓存目录反推当前 plugin root

因为这些都不是稳定公开 API。

---

## 13. `/reload-plugins` 的作用

`/reload-plugins` 可以理解为：

> 让 Claude 重新执行一遍插件注册与组件重绑定流程。

它大致会：
1. 重新枚举启用中的插件
2. 重新读取 `plugin.json`
3. 重新扫描组件目录
4. 重新建立 namespaced 注册项
5. 刷新 slash commands / agents / hooks / MCP / LSP 等注册表

对于很多 plugin 结构变更，这是当前会话生效的标准手段。

---

## 14. 一个简明总结

### 核心区分

- `CLAUDE_PLUGIN_ROOT`：插件定义与静态资源所在目录
- `CLAUDE_PLUGIN_DATA`：插件持久数据目录，对应 `~/.claude/plugins/data/{id}/`

### 注册层在做什么

- 发现 plugin
- 读取 `.claude-plugin/plugin.json`
- 扫描约定目录
- 为 skills / agents / hooks / MCP / LSP / monitors / bin / settings 建立注册项
- 分配名字空间

### 运行层在做什么

- 按需加载 skill 正文
- 调用 agent
- 启动 MCP / LSP / monitor
- 在插件相关外部进程中注入 `CLAUDE_PLUGIN_ROOT` / `CLAUDE_PLUGIN_DATA`

### 对外程序集成最稳妥的方案

- 不要猜 plugin root 路径
- 不要从 `~/.claude/plugins/data/` 读取源码
- 让 Claude 在插件执行上下文中把 `CLAUDE_PLUGIN_ROOT` 直接传给程序，或写入 `CLAUDE_PLUGIN_DATA` 再由外部程序读取

---

## 15. 推荐理解方式

一句话记忆：

> Claude Code 先把 plugin 注册成一组 namespaced 组件，再按组件类型分别启动、连接或按需展开；插件定义从 `CLAUDE_PLUGIN_ROOT` 读取，持久状态放在 `CLAUDE_PLUGIN_DATA`，后者通常位于 `~/.claude/plugins/data/{id}/`。
