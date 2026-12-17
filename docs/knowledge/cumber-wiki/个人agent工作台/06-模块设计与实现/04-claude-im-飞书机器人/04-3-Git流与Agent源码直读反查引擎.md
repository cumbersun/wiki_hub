# 子计划 4.3：Git 流与 Agent 源码直读反查引擎详细设计

> **所属模块**：04-claude-im 飞书机器人模块  
> **范围说明**：云端只读查询，不修改代码、不执行仓库脚本、不触发代码同步。仓库、ref 和路径必须来自 Project Registry 或其校验结果。

---

## 1. 核心原则：同步快照上的受限只读检索

代码同步由定时任务完成。机器人只读取 Registry 指定的代码池仓库和最近一次成功同步的 ref，不执行 Webhook 同步或查询时 lazy-fetch。没有成功同步记录，不输出代码结论。

```text
[提问]
   │
   ▼
1. Registry 解析项目和允许的 ref
2. 校验最近一次成功同步记录
3. 校验关键词、相对文件路径和读取限额
4. git grep 定位候选文件
5. git show 读取已同步 Git 对象
6. Agent 语义分析并返回项目/ref/同步时间/证据路径
```

## 2. 输入校验与执行边界

- `repo` 只能是 Registry 返回的仓库标识，不能接受任意本地路径；
- `ref` 只能是 Registry 允许的 `dev`、`test`、`pre`、`master`；
- 文件路径必须是仓库内相对路径，拒绝空值、绝对路径、Windows 驱动器路径、包含 `..` 的路径和规范化后越界路径；
- 关键词长度、命中文件数、行数和源码字节数均有限制；
- 只允许 `git grep` / `git show` 等固定 Git 子命令；禁止执行仓库内脚本、package scripts、shell 字符串和用户提供的命令；
- 使用 `execFile` / `spawn` 的参数数组，禁止 `exec`、`sh -c` 或字符串拼接；
- 读取后仍须确认返回对象属于指定 ref，不能把工作树未提交内容当作同步快照。

## 3. 核心执行引擎示例

```ts
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';

const execFileAsync = promisify(execFile);
const MAX_KEYWORD = 128;
const MAX_RESULTS = 5;
const MAX_SOURCE_BYTES = 5 * 1024 * 1024;

function assertRelativePath(value: string): string {
  if (!value || value.startsWith('/') || /^[A-Za-z]:[\\/]/.test(value)) {
    throw new Error('path 必须是仓库内相对路径');
  }
  const normalized = value.replaceAll('\\', '/');
  if (normalized.split('/').includes('..')) {
    throw new Error('path 不允许包含 ..');
  }
  return normalized;
}

function assertKeyword(value: string): string {
  const keyword = value.trim();
  if (!keyword || keyword.length > MAX_KEYWORD || /[\0\r\n]/.test(keyword)) {
    throw new Error('关键词无效或超出长度限制');
  }
  return keyword;
}

export class CodeIntelligenceEngine {
  async locateTargetFiles(
    repoDir: string,
    ref: string,
    keyword: string,
  ): Promise<{ file: string; line: number; snippet: string }[]> {
    const safeKeyword = assertKeyword(keyword);
    const result = await execFileAsync(
      'git',
      ['-C', repoDir, 'grep', '-n', '-i', safeKeyword, ref, '--', 'src/'],
      { maxBuffer: 1024 * 1024 },
    );
    return parseGitGrepOutput(String(result.stdout)).slice(0, MAX_RESULTS);
  }

  async fetchSourceFromGit(repoDir: string, ref: string, relativePath: string): Promise<string> {
    const safePath = assertRelativePath(relativePath);
    const result = await execFileAsync(
      'git',
      ['-C', repoDir, 'show', `${ref}:${safePath}`],
      { maxBuffer: MAX_SOURCE_BYTES },
    );
    return String(result.stdout);
  }
}
```

> 示例中的参数顺序和 `parseGitGrepOutput` 需按实际 Git CLI 契约测试确认；关键要求是不使用 Shell 字符串。生产实现应从 Registry 生成 `repoDir` 和 ref，并在执行前再次校验，而不是信任调用方传入的路径。

## 4. 证据与回答约束

语义分析输入只包含受限源码片段和可选接口文档引用，不包含 Token、Cookie、私钥或任意命令。输出必须列出：

1. 项目；
2. 环境/ref；
3. 最近一次成功同步时间和 commit；
4. 相对文件路径与行号；
5. 数据字段、格式化逻辑、接口来源；
6. 失败或不确定项。

同步失败但存在旧快照时，允许基于旧快照回答，但必须明确“同步失败，结果可能不是最新版本”。无成功同步记录、ref 不存在、路径越界或读取失败时，禁止输出代码结论。

## 5. 回答质量 RCA 记录

回答关闭前必须关联问题/会话 ID、Project/ref、最近成功同步 commit、文件与行号证据、结论和不确定项。若用户纠正、下游事实冲突、旧快照导致结果过期或查询重试后才成功，必须保留原回答和失败事实，记录症状、影响、根因类别、纠正措施、回归查询和流程缺陷判断。确认查询路由、同步、证据门禁或分析规则存在系统性缺陷时，创建 Self-Improvement Backlog；未完成回归验证前不得关闭改进项。

不建设 AST/符号索引作为当前交付前提，也不引入复杂项目 ACL/RBAC；访问范围由 Project Registry 和统一身份的基础校验确定。
