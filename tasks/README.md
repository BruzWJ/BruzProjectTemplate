# Tasks

This folder contains one folder per task.

Each task folder should be created from `../reference/task-folder-template/` and should contain:

- `deliverable.md`
- `plan.md`

## Task Lifecycle

1. Create `tasks/<task-name>/`.
2. Use `../skills/deliverable-update-loop/SKILL.md` to write `deliverable.md`.
3. Use `../skills/plan-update-loop/SKILL.md` to write `plan.md`.
4. Use `../skills/execution-update-loop/SKILL.md` to implement the plan.
5. Use `../skills/review-fix-loop/SKILL.md` for branch review fixes when needed.

## Deliverable Rules

`deliverable.md` is the product and architecture contract. It should define:

- objective and acceptance criteria
- canonical pattern map
- ownership and scope decisions
- contract requirements
- removal and refactor requirements
- validation expectations
- unresolved PM decisions, if any

Do not leave architecture decisions for `plan.md` to invent.

## Plan Rules

`plan.md` is the step-by-step execution document. It should:

- follow `deliverable.md` exactly
- include concrete files and symbols
- order implementation steps safely
- include cleanup and removal work
- include validation commands
- reject compatibility-style shortcuts

## Completion

A task is ready for implementation only when:

- `deliverable.md` has no unresolved product or architecture ambiguity
- `plan.md` has no open planning questions
- current legacy paths to remove or migrate are explicitly named
- validation expectations are concrete

If a task discovers missing product decisions, update `deliverable.md` first instead of working around the gap in `plan.md`.
