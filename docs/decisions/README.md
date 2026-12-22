# Decisions

One file per decision: `NNNN-short-title.md` (four digits, no gaps, never renumbered). This index lists every file with its status; `tests/meta.test.mjs` checks both.

## Format
```markdown
# NNNN – <title>

- **Status:** accepted | assumption | superseded by NNNN
- **Date:** YYYY-MM-DD

## Context
## Decision
## Rationale
## Alternatives
```

- `accepted` = decided by the owner, binding.
- `assumption` = made by Claude while implementing; the owner may overturn it (then a new file replaces it).
- A changed decision gets a new file; the old one is kept with `Status: superseded by NNNN`. Never rewrite an accepted decision; add a `Note:` line pointing to the newer one.

## Index
| No. | Title | Status |
|---|---|---|
| [0001](0001-development-model-opus.md) | Development model is Claude Opus | accepted |
| [0002](0002-instruction-size-limits.md) | Size limits for instructions, enforced by test | accepted |
| [0003](0003-start-project-dialogue.md) | New projects start with `/start-project` in dialogue | accepted |
| [0004](0004-one-file-per-decision.md) | One file per decision with context and alternatives | accepted |
| [0005](0005-milestones-as-only-work-list.md) | Milestone table is the only work list | accepted |
| [0006](0006-lessons-learned-milestone.md) | Lessons learned is always the last milestone | accepted |
| [0007](0007-token-efficiency.md) | Token efficiency: quiet checks, one session per milestone, targeted subagents | accepted |
| [0008](0008-hosting-asked-at-start.md) | Hosting is asked at the start; Pages projects get a deploy job and a link | accepted |
| [0009](0009-branching-asked-at-start.md) | Branching is asked at the start | accepted |
| [0010](0010-mockups-for-ui-milestones.md) | UI milestones are planned with mockups stored in the repository | accepted |
| [0011](0011-claude-projects.md) | Claude projects: the repository is the source | accepted |
