# requirement-to-prd 技能包

[English](README.md)（默认） | **简体中文**

> 两份 README 必须保持同步：修改任一版本时，必须同步更新另一版本。

把「AI 写 PRD」拆成 9 个单一职责、自带校验护栏的独立技能，覆盖从原始需求澄清到需求变更管理的完整文档流水线。方法论出处见 `ref.md`。

## 包结构

```
requirement_to_prd/
├── README.md                       # 英文版（默认）
├── README.zh-CN.md                 # 本文件（中文版）
├── ref.md                          # 原始需求与方法论
├── _shared/
│   ├── principles.md               # 共享底层原则、文档分层、流水线、版本规则
│   └── prd-template.md             # 标准 PRD 12 节模板（逐节验收要点）
├── prd-requirement-disambiguate/   # 1. 需求澄清与歧义消除（流水线入口）
├── prd-generate/                   # 2. PRD 主文档生成
├── prd-review-checker/             # 3. PRD 自检评审（只读）
├── prd-to-tech-outline/            # 4. PRD → 技术方案提纲
├── prd-to-testcase/                # 5. PRD → 测试用例
├── doc-consistency-validator/      # 6. 跨文档一致性校验
├── prd-change-manage/              # 7. 需求变更管理（版本化 + CHANGELOG）
├── prd-render-target/              # 8. 多受众版本输出（老板版/UI 版）
└── prd-diagram-sync/               # 9. Mermaid 图表一致性维护
```

## 安装

本包采用标准技能格式：每个技能是一个包含 `SKILL.md`（YAML frontmatter：`name` + `description`）的目录，适用于任何通过扫描 `**/SKILL.md` 发现技能的 Agent/运行时。

必须**整包安装**（技能目录与 `_shared/` 保持同级，技能内部以 `../_shared/...` 相对引用共享文件；`_shared/` 无 SKILL.md，不会被识别为技能）：

- 复制包内全部目录与文件到你所用 Agent 的全局或项目级技能目录（具体路径请查阅该 Agent 的文档）。

安装后重启 Agent/运行时生效。

## 推荐使用流水线

| 步骤 | 技能 | 产出（均在 `docs/prd/`） |
|---|---|---|
| 1 | prd-requirement-disambiguate | requirement-clarified-v{N}.md（模糊点标【待确认】） |
| — | 人工确认模糊点 | — |
| 2 | prd-generate | PRD-v0.1.md |
| 3 | prd-review-checker | PRD-review-v{X.Y}-r{N}.md |
| — | 人工评审 | — |
| 4 | prd-to-tech-outline | tech-outline-v{X.Y}.md |
| 5 | prd-to-testcase | testcases-v{X.Y}.md |
| 6 | doc-consistency-validator | consistency-report-v{X.Y}-r{N}.md |
| 7 | prd-render-target | PRD-{business\|ui}-v{X.Y}.md |
| 后续 | prd-change-manage + prd-diagram-sync | 新版本 PRD + CHANGELOG + 图同步 |

## 核心约定

- **产出目录**：所有产出物统一写入 `docs/prd/`；命名与版本规则详见 `_shared/principles.md`。
- **变更纪律**：禁止覆盖任何已有版本文件；变更必须版本化并追加 CHANGELOG。
- **评审纪律**：评审只读不改；文字为准、图服从文字。
- **追溯纪律**：跨文档引用一律使用需求 ID（FR-xxx），用例/接口/风险逐项回链。
