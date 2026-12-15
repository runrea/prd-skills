---
name: prd-change-manage
description: "PRD 需求变更管理，版本化 + 变更记录 + 影响分析。Versioned requirement change management with CHANGELOG and impact analysis. Use when 已有版本化 PRD 需要修改需求，或 a versioned PRD needs requirement changes. 触发词/Triggers: 需求变更、改需求、PRD 变更、变更影响、需求调整 / requirement change, change PRD, update requirements, change impact. 禁止直接覆盖旧 PRD，强制保留变更轨迹。"
---

# 需求变更管理

先读取 `../_shared/principles.md`（版本号规则、产出物约定）。
**依赖前提**：本技能须整包安装（技能目录与 `_shared/` 同级）；若共享文件不可读，以本文件内嵌的护栏与输出契约为准执行，禁止脑补缺失规则。

## 输入

- 旧版 PRD（版本 v{X.Y}，必须是版本化文件）
- 变更说明（一段话/口头描述/评审意见均可）

## 输出

1. **新版 PRD**：`docs/prd/PRD-v{X'.Y'}.md`（在旧版内容基础上应用变更；**旧版文件原样保留，禁止覆盖**）
2. **变更记录**：向 `docs/prd/CHANGELOG.md` 追加条目（该文件只追加，不改写历史）
3. **变更影响报告**（正文或独立小节）：影响范围 + 需同步更新的附属文档清单

## CHANGELOG 条目格式

```markdown
## [v{X.Y}] - {YYYY-MM-DD}
- 变更原因：{一句话}
- 提出人：{提出人}
- 评审人：{评审人，未评审时写「待评审」}
- 变更内容：
  - 新增：FR-xxx {摘要}
  - 修改：FR-xxx {旧规则 → 新规则}
  - 删除：FR-xxx {原因}
- 影响范围：功能 / 状态机 / 权限 / 接口 / 测试用例 / 上下游系统
- 风险评估：{对已上线功能/存量数据的风险}
- 需同步更新：tech-outline / testcases / 流程图与状态图 / 埋点
```

## 工作步骤

1. **读取旧版 PRD 与变更说明**；变更说明含糊时，先列出澄清问题交用户确认，禁止按猜测执行变更。
2. **生成变更 diff 摘要**：按章节列出 old → new（哪些需求 ID 新增/修改/删除，哪些规则变化）。
3. **影响分析**：变更涉及的功能、状态机流转、权限、接口（引用 tech-outline 的接口清单）、测试用例（引用 testcases 的用例 ID）、上下游系统、存量数据。
4. **版本号升级**（按 principles.md 规则）：功能级增删改 → `X.(Y+1)`；范围/方向级重构 → `(X+1).0`；草稿期排版修订 → 版本号不变。
5. **产出新版 PRD 文件**：完整复制旧版内容并应用变更；更新文档头版本号与第 1.3 节版本历史表。
6. **追加 CHANGELOG 条目**。
7. **输出需同步更新清单**：逐项列出受影响的 tech-outline / testcases / Mermaid 图（流程图、状态图）/ 埋点表，提示用户后续调用对应技能重新生成或同步（图表更新经确认后由 `prd-diagram-sync` 写回，本技能不直接改图）。

## 护栏（硬约束）

- **禁止直接覆盖原 PRD**：旧版本文件必须原样保留，变更轨迹可追溯。
- **禁止夹带**：只执行变更说明中明确要求的修改；顺带发现的其他问题单独列出，经确认后才处理。
- 每次变更必须记录变更原因与评审人（可占位「待评审」）。
- 需求 ID 稳定：修改需求不改 ID；删除的需求 ID 不复用（标记删除）。
- 变更影响存量数据/已上线功能时，风险评估必须明示。

## 完成前自检

- [ ] 旧版 PRD 文件未被修改
- [ ] 新版 PRD 版本历史表已追加本次变更行
- [ ] CHANGELOG 已追加完整条目
- [ ] 影响分析覆盖 功能/状态机/权限/接口/测试/上下游 六项
- [ ] 需同步更新清单已输出

## 上下游

- 上游：任何阶段的 PRD（`prd-generate` 产出或历史版本）。
- 下游：受影响文档按清单同步 —— `prd-to-tech-outline`、`prd-to-testcase` 重新生成；`prd-diagram-sync` 校验/更新图表；`doc-consistency-validator` 复核跨文档一致性；`prd-review-checker` 对新版 PRD 复审。
