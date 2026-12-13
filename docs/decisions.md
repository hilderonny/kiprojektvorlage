# Decisions

Append only, one line per entry, never renumber. A changed decision gets a new entry ("replaces D3"). Format:

`- D<n> (YYYY-MM-DD, owner|assumption): <decision> – <reason in a few words>`

`owner` = decided by the owner, binding. `assumption` = made by Claude while implementing; the owner may overturn it.

- D1 (2026-12-13, owner): Development model is Claude Opus (`.claude/settings.json`) – one model for all work.
- D2 (2026-12-13, owner): Instructions for Claude have size limits enforced by test (`docs/meta/limits.json`) – always-loaded text costs every session.
