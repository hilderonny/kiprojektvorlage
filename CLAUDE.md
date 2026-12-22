# CLAUDE.md – <PROJECT>

## Goal
<One paragraph: what the product is, for whom, and its hard boundaries.>
Product spec (German, worked out with the owner, authoritative): `docs/spec.md`.

**Start every session by reading `docs/status.md`.** Read other docs only when needed (doc map).

## Commands
```
npm run check    # everything that must be green before a commit (pre-commit hook and CI run it)
```
<Add project commands here: dev server, build, tests.>

## Roles
- The owner decides goals, scope and everything users see; Claude proposes and implements.
- Accepted decisions in `docs/decisions/` are binding while implementing.
- Missing detail: make the smallest sensible assumption, record it as `assumption` (`docs/decisions/README.md`), continue. Ask only if a wrong guess is costly to undo.

## Workflow
0. **Start** (once, while this file has `<placeholders>`): `/start-project` develops the idea with the owner and writes `docs/spec.md` and this file.
1. **Plan** with the owner: `/plan-milestone` writes `plans/Mx-<name>.md`.
2. **Implement**: `/implement-plan` (owner: "Setze `plans/Mx-….md` um"), no follow-up questions.
3. **Close** every session: `/close-session` updates status and docs in the code's commit.
4. **Lessons learned** (`LL`, always last): process insights go to `docs/lessons-learned.md` as they come up.

One session per milestone; subagents only for the milestone-end review and broad research (0007).
<Branching line from `/start-project` (0009).>

## Rules
- Every fact lives in exactly one place (schema, data layer, config); everything else references it.
- Domain logic is pure (no UI, no clock, no randomness unless injected) and tested without a browser.
- A rule that can be checked by a test or hook is enforced there, not only written here.
- Language: everything Claude reads (this file, `docs/`, `plans/`, skills, code, commits) is English; UI, `README.md` and `docs/spec.md` are German. Terms: `docs/glossary.md`.
- Do not build: <explicit list of what is out of scope>.

## Changing instructions or the process
Before editing this file, `docs/meta/`, `plans/README.md` or `.claude/`: read `docs/meta/authoring.md` and use `/change-process`.

## Doc map
| Question | File |
|---|---|
| What is done, what is next | `docs/status.md` |
| What was decided and assumed | `docs/decisions/README.md` (index, then one file) |
| How the code is organised | `docs/architecture/README.md` (index, then one topic file) |
| German term ↔ identifier | `docs/glossary.md` |
| How a plan must look | `plans/README.md` |
| How instructions are written, size limits | `docs/meta/authoring.md`, `docs/meta/limits.json` |
| Finished detail (never required reading) | `docs/archive.md` |
