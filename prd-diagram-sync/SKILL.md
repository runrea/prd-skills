---
name: prd-diagram-sync
description: "PRD 中 Mermaid 图表（流程图/状态机/ER/时序图）与文字规则的一致性维护。Keep Mermaid diagrams (flowchart / state machine / ER / sequence) in sync with the written rules of a PRD. Use when PRD 修改业务规则后流程图、状态机可能过时，或图与文字对不上，或 diagrams may be stale after PRD rule changes or disagree with the text. 触发词/Triggers: 图更新、流程图校验、图文字不一致、状态图同步、图过时 / diagram sync, update flowchart, diagram out of date. 很多 PRD 失效就是图和文字对不上，本技能负责图与文字同源。"
---

# Mermaid 图表自动维护

先读取 `../_shared/principles.md`（原则与产出物约定）。
**依赖前提**：本技能须整包安装（技能目录与 `_shared/` 同级）；若共享文件不可读，以本文件内嵌的护栏与输出契约为准执行，禁止脑补缺失规则。

## 输入

- 一份 PRD（或含 Mermaid 图的任一流水线文档：tech-outline、testcases 等）
- 可选：指定只校验某类图

## 校验的图类型与文字基准

| 图类型 | Mermaid 语法 | 文字基准（唯一事实来源） |
|---|---|---|
| 业务流程图 | `flowchart TD` | PRD 第 4 节流程描述 + 第 5.1 节业务规则 |
| 状态机图 | `stateDiagram-v2` | PRD 第 5.2 节状态流转表 |
| 实体关系图 | `erDiagram` | PRD 第 5/6 节实体与数据字典 |
| 时序图 | `sequenceDiagram` | PRD 流程规则 + 状态流转表 |

**规则：文字为准，图服从文字。** 若发现文字规则本身矛盾（如状态表内部冲突），回写问题给 PRD（走 `prd-change-manage`），不自行定论。

## 输出

1. **不一致清单**：

```markdown
# 图表一致性报告（针对 {文档名} v{X.Y}）

| 编号 | 图位置 | 图类型 | 不一致类型 | 图上内容 | 文字基准 | 建议 |
|---|---|---|---|---|---|---|
| D1 | 5.2 状态图 | stateDiagram | 图缺失流转 | 无 待审核→已驳回 | 状态流转表第 3 行 | 补充该流转 |
```

不一致类型：图缺失（文字有图没有）/ 图多余（图有文字没有）/ 图错误（流转/条件/参与方与文字不符）/ 语法错误（Mermaid 无法渲染）。

2. **更新后的完整 Mermaid 代码**：每张有问题的图给出可直接替换的完整新代码 + 变更说明（增/删/改了哪些节点与边）。
3. 若文字基准存在矛盾：单独列出「回写给 PRD 的问题清单」。

## 工作步骤

1. 从 PRD 文字抽取规则源：流程步骤与判定条件（流程图）、状态流转表逐行（状态机）、实体关系（ER）、角色-系统交互（时序）。
2. 解析现有 Mermaid 代码，列出全部节点、边、判定条件。
3. 双向比对：文字→图（图缺失）、图→文字（图多余/图错误）。
4. 逐图给出更新后的完整 Mermaid（保证语法可渲染）与变更说明。

## 护栏（硬约束）

- 文字为准，图服从文字；禁止为了迁就图而反向解释规则。
- 输出的 Mermaid 必须语法合法（stateDiagram-v2 用 `state "中文名" as alias` 处理中文状态名）。
- 不改动 PRD 正文文字规则；只产出报告与更新后的图代码。**图的替换写回由本技能负责**：经用户确认后直接更新对应文档中的图代码；若变更源于业务规则调整，须先走 `prd-change-manage` 完成 PRD 文字变更，再由本技能同步图。
- 图更新后状态机仍需满足：无死状态、无不可达状态、与枚举总表一致。

## 完成前自检

- [ ] 每张图都做过双向比对（文字→图、图→文字）
- [ ] 每处不一致都有文字基准引用（章节/表格行）
- [ ] 更新后的 Mermaid 语法完整可渲染
- [ ] 文字矛盾（如有）已单独列出，未自行定论

## 上下游

- 上游：`prd-generate` 初稿后；`prd-change-manage` 修改业务规则后必须触发本技能复查。
- 下游：确认后的图代码更新进 PRD；跨文档的图（tech-outline 时序图等）用 `doc-consistency-validator` 复核。
