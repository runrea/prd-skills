# requirement-to-prd Skill Package

**English (default)** | [简体中文](README.zh-CN.md)

> The two README languages must stay in sync: any change to one version must be applied to the other.

Splits "AI-assisted PRD writing" into 9 single-responsibility, guardrail-equipped skills, covering the full documentation pipeline from raw requirement clarification to change management. Methodology source: `ref.md`.

## Package Structure

```
requirement_to_prd/
├── README.md                       # This file (English, default)
├── README.zh-CN.md                 # Chinese README
├── ref.md                          # Original requirement & methodology
├── _shared/
│   ├── principles.md               # Shared principles, doc layering, pipeline, versioning rules
│   └── prd-template.md             # Standard 12-section PRD template (per-section acceptance criteria)
├── prd-requirement-disambiguate/   # 1. Requirement clarification & disambiguation (pipeline entry)
├── prd-generate/                   # 2. PRD document generation
├── prd-review-checker/             # 3. PRD self-review (read-only)
├── prd-to-tech-outline/            # 4. PRD → technical design outline
├── prd-to-testcase/                # 5. PRD → test cases
├── doc-consistency-validator/      # 6. Cross-document consistency validation
├── prd-change-manage/              # 7. Requirement change management (versioned + CHANGELOG)
├── prd-render-target/              # 8. Multi-audience rendering (executive/UI versions)
└── prd-diagram-sync/               # 9. Mermaid diagram consistency maintenance
```

## Installation

The package uses the standard skill format: each skill is a folder containing a `SKILL.md` with YAML frontmatter (`name` + `description`). It works with any agent/runtime that discovers skills by scanning for `**/SKILL.md`.

Must be installed as a **whole package** (skill folders stay siblings of `_shared/`; skills reference shared files relatively via `../_shared/...`; `_shared/` contains no SKILL.md, so it is never picked up as a skill):

- Copy all directories and files into your agent's global or project-level skills directory (see your agent's documentation for the exact path).

Restart your agent/runtime after installation for changes to take effect.

## Recommended Pipeline

| Step | Skill | Output (all under `docs/prd/`) |
|---|---|---|
| 1 | prd-requirement-disambiguate | requirement-clarified-v{N}.md (ambiguities marked with the 【待确认】 "pending confirmation" tag) |
| — | Human confirms ambiguity points | — |
| 2 | prd-generate | PRD-v0.1.md |
| 3 | prd-review-checker | PRD-review-v{X.Y}-r{N}.md |
| — | Human review | — |
| 4 | prd-to-tech-outline | tech-outline-v{X.Y}.md |
| 5 | prd-to-testcase | testcases-v{X.Y}.md |
| 6 | doc-consistency-validator | consistency-report-v{X.Y}-r{N}.md |
| 7 | prd-render-target | PRD-{business\|ui}-v{X.Y}.md |
| Later | prd-change-manage + prd-diagram-sync | New PRD version + CHANGELOG + diagram sync |

## Core Conventions

- **Output directory**: all artifacts go to `docs/prd/`; naming and versioning rules in `_shared/principles.md`.
- **Change discipline**: never overwrite an existing versioned file; changes must be versioned with a CHANGELOG entry.
- **Review discipline**: reviews are read-only; text is the source of truth, diagrams follow text.
- **Traceability discipline**: cross-document references always use requirement IDs (FR-xxx); test cases, interfaces, and risks link back to them.
