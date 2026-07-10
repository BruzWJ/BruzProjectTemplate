---
name: execution-update-loop
description: Implement plan.md after reading goal.md as the sole PM decision source, deliverable.md as its detailed canonical resolution, and independently discovered related files. Use fresh reviewer and design-agent passes without compatibility-style patching or unrelated scope expansion.
---

# Execution Update Loop

Reviewer: fresh sub-agent with no context.

1. Read `goal.md` for PM decisions, `deliverable.md` for their detailed canonical architecture, `plan.md`, and directly related files before editing.
2. Implement the plan in the repo. Do not restore behavior that `goal.md` intentionally ends or introduce compatibility/parallel paths.
3. Spawn one fresh reviewer to compare current changes against `goal.md`, `deliverable.md`, and `plan.md`.
4. While the reviewer runs, wait. Do not inspect files, edit files, or start other agents.
5. If the reviewer returns `PASS`, stop.
6. If it returns findings, spawn `design-agent` with no context.
7. `design-agent` inspects the goal, deliverable, plan, findings, current changes, and directly related files, then gives implementation/refactor direction for `main`.
8. `main` fixes real, goal-relevant findings from that direction and repeats from step 3 with a new reviewer.
9. Report a real blocker only when it prevents a goal decision or canonical deliverable from being completed.

Reviewer prompt:

```text
Review the current implementation under `{path/to/repo/folder}` against `{path/to/goal.md}`, `{path/to/deliverable.md}`, and `{path/to/plan.md}`. goal.md is the sole PM decision source; deliverable.md gives it detailed canonical architecture; plan.md defines execution. Use git diff and git status, then independently inspect directly related source-of-truth contracts, peer patterns, and consumers. Fail a change that generalizes, renames, substitutes, or contradicts a goal requirement. Report only concrete mismatches, regressions, or validation gaps that block the goal or deliverable; do not turn unrelated design improvements into scope. Fail compatibility paths, aliases, fallbacks, duplicate contracts, old/new parallel behavior, incomplete direct migrations, dead legacy code, and meaningless one- or two-line wrappers unless they are reused, express stable domain meaning, or isolate complex/error-prone constraints. A goal requirement explicitly replacing old behavior is not a regression. Return a zero-to-complete fix path. Do not edit files, use skills, or spawn sub-agents.
```

Design-agent prompt:

```text
Review these implementation findings from scratch: `{review findings}`. Read `{path/to/goal.md}`, `{path/to/deliverable.md}`, `{path/to/plan.md}`, current changes, and directly related files. Produce implementation/refactor direction only. Preserve every goal decision and its detailed canonical architecture; do not restore intentionally removed behavior, add compatibility paths, or broaden the task into unrelated cleanup. Independently identify the canonical owner and direct consumers necessary for a complete fix. Keep contracts inside their owning boundary and avoid meaningless one- or two-line abstractions unless reused, domain-meaningful, or isolating complex/error-prone constraints. If a finding conflicts with the goal/deliverable or needs an unresolved PM decision, return a blocker for goal.md instead of designing around it. Do not edit files, use skills, or spawn sub-agents.
```
