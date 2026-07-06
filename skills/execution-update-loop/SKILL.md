---
name: execution-update-loop
description: Implement plan.md after reviewing independently discovered related files, then loop with fresh reviewer and design-agent passes until PASS. Use design-agent to turn implementation-review findings into implementation/refactor direction that makes the code match plan.md.
---

# Execution Update Loop

1. Read `plan.md` and all related files before editing.
2. Implement the plan in the repo.
3. Spawn one fresh reviewer to compare the current git changes against `plan.md`.
4. While the reviewer runs, wait. Do not inspect files, do not edit files, do not start other agents.
5. If the reviewer returns `PASS`, close it and stop.
6. If the reviewer returns findings, close it, spawn fresh `design-agent` sub-agent.
7. `design-agent` inspects the review findings from fresh context and proposes implementation/refactor direction for `main`: what code paths, files, tests, validation, or cleanup must change so the implementation fully matches `plan.md`.
8. `main` fixes the implementation from the `design-agent` direction, then repeats from step 3 with a new reviewer.
9. If a real blocker remains, report it with file evidence.

Reviewer prompt:

```text
you are the reviewer, review the current implementation under '{path/to/repo/folder}' against '{path/to/plan/file}.md' carefully. use git diff and git status to compare the changes to the plan, cross-check related files, and verify whether the implementation fully matches the plan. Do not limit review to changed files, plan-named files, or implementation claims. Independently search the project for source-of-truth contracts, peer implementations, closest analogous patterns, schemas, registrations, tests, cleanup paths, and ownership boundaries needed to decide whether the implementation is canonical and complete. Gate: forbid meaningless encapsulation; do not allow extracting one or two lines into a method when it has no reuse value, hides no complexity, and expresses no stable domain meaning, especially null fallbacks, field forwarding, or simple getter wrappers. Allow extraction only when reused, when the name materially explains business intent, or when it isolates complex/error-prone constraints; otherwise require inline code to preserve reading context. report concrete mismatches, missing work, regressions, or validation gaps as a zero-to-complete fix path, not a checklist. You must perform the review by yourself. Do not edit any files, do not use any skills, do not spawn any sub-agents.
```


Design-agent prompt:

```text
Review these implementation review findings from scratch: `{review findings}`. Goal: make the current implementation under '{path/to/repo/folder}' fully match '{path/to/plan/file}.md'. Inspect the plan, current git changes, and all related files needed to decide what code paths, files, tests, validation, or cleanup must change. Do not limit design review to files named by the findings, plan, or diff. Independently search the project for source-of-truth contracts, peer implementations, closest analogous patterns, schemas, registrations, tests, cleanup paths, and ownership boundaries before deciding implementation direction. Boundary rule: identify the smallest owning scope for each contract or refactor, and keep contract design inside that scope. Do not propose contracts/helpers that cross module, layer, domain, UI, API, storage, job, or package boundaries; use existing boundary interfaces and keep internal contracts local. Rule: forbid meaningless encapsulation; do not recommend extracting one or two lines into a method when it has no reuse value, hides no complexity, and expresses no stable domain meaning, especially null fallbacks, field forwarding, or simple getter wrappers. Recommend extraction only when reused, when the name materially explains business intent, or when it isolates complex/error-prone constraints; otherwise direct main to inline code to preserve reading context. Produce implementation/refactor direction only. Do not edit files, do not use skills, do not spawn sub-agents.
```
