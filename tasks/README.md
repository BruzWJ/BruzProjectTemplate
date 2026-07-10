# Tasks

This folder contains one folder per task.

Each task folder should be created from `../reference/task-folder-template/` and should contain:

- `goal.md`: compact, sole PM requirement and decision record.
- `deliverable.md`: detailed canonical technical resolution of goal requirements.
- `plan.md`: detailed execution instructions.

## Task Lifecycle

1. Create `tasks/<task-name>/`.
2. Use `../skills/deliverable-update-loop/SKILL.md` to write `goal.md` and `deliverable.md`.
3. Use `../skills/plan-update-loop/SKILL.md` to write `plan.md`.
4. Use `../skills/execution-update-loop/SKILL.md` to implement the plan.
5. Use `../skills/review-fix-loop/SKILL.md` for branch review fixes when needed.

## Goal Rules

Keep `goal.md` concise and lossless. It contains:

- every direct PM behavior, contract, and architectural decision
- exact PM identifiers, data semantics, ownership boundaries, permissions, realtime requirements, removals, and acceptance outcomes
- unresolved PM questions

It must not contain agent-invented source paths, implementation steps, refactor instructions, or substitute designs.

## Deliverable Rules

`deliverable.md` is the detailed technical architecture contract. It should define:

- direct mapping from every goal requirement ID to detailed canonical resolution
- canonical pattern map
- ownership and scope decisions
- contract requirements
- removal and refactor requirements
- validation expectations

Do not add work with no direct causal link to a goal behavior.

Do not leave architecture decisions for `plan.md` to invent.

## Plan Rules

`plan.md` is the step-by-step execution document. It should:

- follow `goal.md` and `deliverable.md` exactly
- include concrete files and symbols
- order implementation steps safely
- include cleanup and removal work
- include validation commands
- reject compatibility-style shortcuts

## Completion

A task is ready for implementation only when:

- `goal.md` has no unresolved PM behavior ambiguity
- `deliverable.md` has no unresolved architecture ambiguity
- `plan.md` has no open planning questions
- current legacy paths to remove or migrate are explicitly named
- validation expectations are concrete

If a task discovers a missing or changed PM decision, update `goal.md` from PM input first. Do not work around the gap or record the decision in `deliverable.md` or `plan.md`.
