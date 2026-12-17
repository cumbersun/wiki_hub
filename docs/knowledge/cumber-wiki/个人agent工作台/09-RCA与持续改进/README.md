# RCA 与持续改进入口

本目录持久化用户问题、WBS 任务、Gate、重试、阻塞、证据缺失和流程缺陷的根因分析与改进行动。RCA 记录不能覆盖原始事实，也不能把 `blocked`、`deferred` 或 `accepted-risk` 改写为 `completed`。

## 统一记录字段

```text
reviewId / eventType / sourceId
projectRef / wbsId / requirementRefs / baselineVersion / gate
expected / actual / outcome / evidenceRefs
symptom / impact / rootCause / causeCategory
containment / correctiveAction / preventiveAction
verification / processDefect / improvementRef
owner / dueDate / followUpStatus / recurrenceRisk
```

## RCA 层级

- L0：成功且无偏差，完成轻量结果、证据和流程缺陷判断。
- L1：不确定、延期、阻塞、证据缺口、重试或纠正，完成标准根因分析和回归验证。
- L2：重复发生、规则未覆盖、错误路由、门禁失效或工具/数据系统性缺陷，进入 Self-Improvement Backlog。

## 改进生命周期

```text
发现 → 分类 → 影响评估 → 提案 → 分级审批
→ 更新规则/测试/Gate/契约/工具 → 回归验证
→ 观察窗口 → closed 或 rollback
```

改进项未完成验证和观察窗口前保持 `open`。详细记录模板见 [02-问题记录模板](./02-问题记录模板.md)，行动项见 [04-Act Backlog](./04-Act%20Backlog.md)；所有记录必须引用项目、WBS/需求、Gate 和证据路径。
