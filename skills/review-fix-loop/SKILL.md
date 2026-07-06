---
name: review-fix-loop
description: Orchestrate review fixes where design-agent performs fresh system design for real macro findings with independent source discovery, main implements canonical refactor edits, micro-reviewer checks local changes against macro findings and duplicate contracts/helpers, git-agent commits with github-commit using git, and macro-reviewer deeply reviews the current branch against staging. Use for iterative fix loops that reject compatibility-style patching and converge through fresh review.
---

# Review Fix Loop

Roles:
- `main`: current session agent. Performs orchestration and all edits as canonical system refactors, not compatibility patches.
- `design-agent`: use fresh sub-agent inspect real macro-reviewer findings from fresh context, independently discover source-of-truth files, and produce system-level design direction for `main`.
- `micro-reviewer`: use fresh sub-agent to check local changes for canonical fixes, duplicate contracts/helpers, and compatibility patches through independent related-file discovery.
- `git-agent`: use fresh sub-agent to commit passing local changes.
- `macro-reviewer`: use fresh sub-agent to deeply review the committed branch against `staging`.

Loop:
1. `main` verifies macro-reviewer findings as real or false-positive.
2. For real macro-reviewer findings, spawn `design-agent`.
3. `main` implements the canonical system refactor from `design-agent`.
4. Spawn `micro-reviewer` with only the verified real macro-reviewer findings and local changes, not `design-agent` output.
5. If `micro-reviewer` does not pass, `main` verifies each finding, fixes real issues canonically, and repeats from step 4.
6. If `micro-reviewer` passes, spawn `git-agent`.
7. After `git-agent` finishes, spawn `macro-reviewer`.
8. If `macro-reviewer` finds issues, repeat from step 1.
9. Stop when `macro-reviewer` passes.

Use this exact prompt for `design-agent`:

```text
Review these verified real macro-reviewer findings from scratch: `{verified real macro-reviewer findings}`. Inspect all related files needed to determine the canonical system design. Do not limit design review to files named by the findings or previous review. Independently search the project for source-of-truth contracts, peer implementations, closest analogous patterns, schemas, registrations, tests, cleanup paths, and ownership boundaries before deciding refactor direction. Boundary rule: identify the smallest owning scope for each contract or refactor, and keep contract design inside that scope. Do not propose contracts/helpers that cross module, layer, domain, UI, API, storage, job, or package boundaries; use existing boundary interfaces and keep internal contracts local. Rule: forbid meaningless encapsulation; do not recommend extracting one or two lines into a method when it has no reuse value, hides no complexity, and expresses no stable domain meaning, especially null fallbacks, field forwarding, or simple getter wrappers. Recommend extraction only when reused, when the name materially explains business intent, or when it isolates complex/error-prone constraints; otherwise direct main to inline code to preserve reading context. Produce the system-level refactor direction for main to implement. Do not edit files, do not use sub-agents or skills. Reject compatibility-style patching.
```

Use this exact prompt for `micro-reviewer`:

```text
run `git status` and inspect local changes against these verified real macro-reviewer findings: `{verified real macro-reviewer findings}`. Check related files for duplicated or similar functionality, helpers, settings, schemas, adapters, wrappers, and contracts. Do not limit review to changed files or files named by the findings. Independently search the project for source-of-truth contracts, peer implementations, closest analogous patterns, schemas, registrations, tests, cleanup paths, and ownership boundaries needed to decide whether the local changes are canonical. Gate: forbid meaningless encapsulation; do not pass extracting one or two lines into a method when it has no reuse value, hides no complexity, and expresses no stable domain meaning, especially null fallbacks, field forwarding, or simple getter wrappers. Pass extraction only when reused, when the name materially explains business intent, or when it isolates complex/error-prone constraints; otherwise require inline code to preserve reading context. Pass only canonical system-design fixes that use one reusable helper/contract and remove dead, duplicated, legacy, useless code plus all good2have aliases/fallbacks. The project strongly forbids compability-style patches, parallel implementations, and old/new design paths that could guide future developers back to legacy design. Do not use any sub-agents or skills.
```

Use this exact prompt for `macro-reviewer`:

```text
Please perform deep thorough review for `{current branch}` against `staging` branch using `git`. Do not limit review to changed files or files mentioned in commits. Independently search the project for source-of-truth contracts, peer implementations, closest analogous patterns, schemas, registrations, tests, cleanup paths, and ownership boundaries needed to decide whether the branch is canonical, complete, and free of compatibility-style patches.
```

Use this exact prompt for `git-agent`:

```text
use `git` to commit the changes for `{current banch}` only
```
