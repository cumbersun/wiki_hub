# 交付映射与 Gate 计划

> 本文件只提供导航和核对视图，不定义新的 WBS 叶子、Gate 或验收标准。事实以所引用的权威正文为准。

## 权威来源

- WBS：[01-WBS完全任务拆解与交付字典.md](./01-WBS完全任务拆解与交付字典.md)
- Gate 与 RTM：[../05-质量验证与验收/01-设计一致性验证矩阵与质量门禁.md](../05-质量验证与验收/01-设计一致性验证矩阵与质量门禁.md)
- E2E：[../05-质量验证与验收/02-全链路集成联调与端到端验收方案.md](../05-质量验证与验收/02-全链路集成联调与端到端验收方案.md)
- 证据规范：[../05-质量验证与验收/04-证据规范与验收物料.md](../05-质量验证与验收/04-证据规范与验收物料.md)
- 当前状态：[../08-风险、差距与未决事项/README.md](../08-风险、差距与未决事项/README.md)

## 阶段映射

| 范围 | 准入/退出 | 主要产物 | 证据层级 | 状态来源 |
|---|---|---|---|---|
| WBS 0 / D0–D10 | `D0-D9 → G0-G4 → D10 最终跨文档审查并记录 design_frozen → G5` | 需求、设计、决策、RTM、冻结记录 | DOC；适用时 SANDBOX | 质量门禁权威正文、冻结追踪与 Gate 矩阵 |
| WBS 1–8 | 硬依赖 G5 `dev_eligible` | 契约、数据、API、CLI、Companion、Web、机器人、集成实现 | DOC + SANDBOX；真实接入需 RUNTIME | WBS 字典与执行证据 |
| WBS 9 | 所有适用叶子、验收、RCA 和移交条件满足 | 完成审计、签署、Pilot、知识转移和归档 | DOC/SANDBOX/RUNTIME/deferred 分层汇总 | 完成关闭标准 |

> WBS 0 的阶段顺序仅作权威 Gate 映射：D0-D9 按质量门禁正文完成 G0-G4 后，D10 才进行最终跨文档审查并记录 `design_frozen`，随后进入 G5；G5 正式通过后才允许 WBS 1-8 使用 `dev_eligible`。Gate 准出条件唯一以 [设计一致性验证矩阵与质量门禁](../05-质量验证与验收/01-设计一致性验证矩阵与质量门禁.md) 第 4 节为准，本文件不定义第二套 Gate 规则。


每个 WBS 叶子至少应能追踪到：

```text
projectRef / wbsId / requirementRefs / designRefs / baselineVersion
gate / owner / reviewer / deliverables / acceptanceCases
evidencePlan / evidenceRefs / runtimeStatus
completionReviewRef / selfImprovementRef
```

缺少映射的需求、无来源 WBS、无验收叶子、无证据计划叶子和未定义依赖均登记到风险差距目录，不得默认完整。
