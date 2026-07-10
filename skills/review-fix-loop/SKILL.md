---
name: review-fix-loop
description: Orchestrate goal-bounded review fixes where fresh design-agent passes turn verified macro- and micro-review findings into canonical refactors, main implements them, micro-reviewer checks local changes and disproportionate net expansion, git-agent commits, and macro-reviewer reviews the branch against staging.
---

# Review Fix Loop

Required input: the task's `goal.md`. If it is missing, ambiguous, or no longer matches the user/PM request, do not infer a goal from the branch or legacy code; ask for the task goal to be created or clarified first.

`goal.md` is the sole PM decision source: target behavior plus any explicit PM contract and architectural decisions. It determines whether a finding is relevant. Do not infer extra PM decisions from it, but do not override its stated architecture with current legacy code or reviewer preference.

Roles:
- `main`: verifies findings, orchestrates agents, and performs all edits.
- `design-agent`: sub-agent with no context, independently designs the canonical fix for verified, goal-relevant findings.
- `micro-reviewer`: fresh sub-agent withno context, reviews local changes against the goal and verified macro findings.
- `git-agent`: fresh sub-agent with no context; commits only after micro-review passes.
- `macro-reviewer`: fresh sub-agent with no context, reviews the committed branch against `staging` and the goal.

Design gate:
- Compatibility-style patching is forbidden: no second route, endpoint, helper, schema, adapter, wrapper, flag, alias, fallback, or old/new branch.
- A canonical fix has one source of truth, migrates every directly affected consumer, and removes the old contract and dead code.
- A narrow goal gets the smallest complete canonical refactor. Do not turn unrelated legacy cleanup into review scope.
- A goal that explicitly replaces behavior must not be shrunk into a local patch or made backward-compatible.
- `main` rejects a design direction that violates these rules, even when it calls itself canonical, and requests a fresh design pass.
- A local expansion ratio above `1.05` is a non-blocking design signal, not a line-count quota. It requires a fresh design-agent confirmation before `git-agent` can run.

Loop:
1. `main` reads `goal.md`, runs macro review, and classifies each finding as real and goal-relevant, false-positive, or out-of-goal. Do not fix false-positive or out-of-goal findings in this loop.
2. For verified real, goal-relevant findings, spawn a fresh `design-agent` with every verified macro-reviewer finding and no micro-reviewer findings yet.
3. `design-agent` discovers the canonical owner, direct consumers, and complete replacement/removal surface, then gives `main` system-level refactor direction.
4. `main` implements the complete direction and checks that direct consumers migrated and obsolete paths were removed.
5. Spawn a fresh `micro-reviewer` with `goal.md`, only the verified real macro findings, and local changes. Do not give it design-agent output.
6. `micro-reviewer` must calculate `A` as added lines in `git diff --numstat HEAD` plus all lines in non-ignored untracked text files, and `D` as deleted lines in `git diff --numstat HEAD`. If `D > 0` and `A / D > 1.05`, return an `EXPANSION-RATIO CHECK` with `A`, `D`, the ratio, and contributing files. If `D = 0` and `A > 0`, treat the ratio as positive infinity and return the same check. This is not a failure by itself.
7. `main` classifies ordinary micro findings as in step 1. If there are real, goal-relevant micro findings or an `EXPANSION-RATIO CHECK`, spawn a fresh `design-agent` with every verified macro-reviewer finding plus the verified micro findings and/or ratio check. Never fix a real micro finding directly. If all ordinary findings are false-positive or out-of-goal and there is no ratio check, treat micro-review as passed.
8. For a ratio check, `design-agent` either confirms that the net expansion is necessary for the canonical macro fix or gives refactor/removal direction. A confirmation is allowed only when no real micro finding remains. If it confirms, treat the micro-review as passed; otherwise `main` edits and repeats from step 5.
9. If micro-review passes, spawn `git-agent`, then a fresh `macro-reviewer`.
10. If macro review has real, goal-relevant findings, return to step 2. Stop when macro review passes.

Use this exact prompt for `design-agent`:

```text
Read `{path/to/goal.md}` first. It is the sole PM decision source, including explicit PM contract and architectural decisions; do not infer extra PM decisions or override stated ones with legacy code. Review every verified macro-reviewer finding from scratch: `{verified real macro-reviewer findings}`. Also review these verified micro-reviewer findings or expansion-ratio check, if present: `{verified micro-reviewer findings or none}`. The macro findings remain the primary objective; use local findings only to improve the proposed fix. Independently inspect the canonical owner, peer patterns, every directly affected consumer, schema, registration, test, cleanup path, and every module, layer, domain, UI, API, storage, job, or package boundary crossed by local additions. Design the smallest complete canonical refactor that resolves the goal decisions exactly. When an expansion-ratio check is present, confirm whether the net expansion is necessary for the macro fix and whether dead, legacy, duplicated, useless, or cross-boundary code can be removed or consolidated into the canonical owner. Do not introduce a new cross-boundary contract or helper unless the existing canonical boundary requires it; otherwise keep the contract inside its owner. Do not reduce line count by deleting required tests, compressing readable code, or hiding code behind wrappers; remove only code that is genuinely obsolete, duplicated, dead, or unnecessary. Reject any parallel path, alias, fallback, wrapper, adapter, side support, old/new branch, duplicate contract, or meaningless one- or two-line abstraction. State the replacement contract, direct consumer migration, removal surface, cross-boundary result, and validation. Return `CONFIRMED` only when an expansion-ratio check is the only remaining local issue and the net expansion is necessary for the canonical macro fix; otherwise return refactor direction for main to implement. If a finding is not goal-relevant or needs a missing PM decision, return that blocker for goal.md instead of designing around it. Do not edit files, use skills, or spawn sub-agents.
```

Use this exact prompt for `micro-reviewer`:

```text
Read `{path/to/goal.md}` and run `git status`. Inspect local changes against the goal and these verified real macro-reviewer findings: `{verified real macro-reviewer findings}`. goal.md is the sole PM decision source; fail a local change that generalizes, renames, substitutes, or contradicts a stated PM requirement. Independently inspect directly related canonical owners, peer patterns, and consumers. Calculate `A` as the added-line column of `git diff --numstat HEAD` plus every non-ignored untracked text file, and `D` as the deleted-line column of `git diff --numstat HEAD`; list binary untracked files separately. If `D > 0` and `A / D > 1.05`, return `EXPANSION-RATIO CHECK` with `A`, `D`, the ratio, and contributing files. If `D = 0` and `A > 0`, treat the ratio as positive infinity and return the same check. This is non-blocking but requires fresh design-agent confirmation before git-agent. Report only ordinary issues that block the goal or show a direct regression in its target behavior; do not propose unrelated cleanup. Treat behavior that goal.md explicitly ends as intentional, not a regression. Fail any compatibility patch, parallel path, alias, fallback, wrapper, adapter, duplicate contract, incomplete direct migration, dead legacy code, or meaningless one- or two-line abstraction unless it is reused, has stable domain meaning, or isolates complex/error-prone constraints. Return PASS only when local changes are a complete canonical fix for the goal and no expansion-ratio check is required. Do not use sub-agents or skills.
```

Use this exact prompt for `macro-reviewer`:

```text
Read `{path/to/goal.md}`. Please perform deep thorough review for `{current branch}` against `staging` branch using `git`. Review against every PM decision recorded in goal.md, not legacy implementation preference. Return only findings that block a goal decision or show a direct regression in its required behavior, contract, or architecture; do not require preserving behavior that goal.md explicitly ends or expand into unrelated cleanup.
```

Use this exact prompt for `git-agent`:

```text
use`git` to commit local changes. Do not edit files, use skills, or spawn sub-agents. Do not push after commit; leave that to the user. Return only the commit hash and message.
```
