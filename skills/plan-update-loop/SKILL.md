---
name: plan-update-loop
description: Review goal.md as the sole PM decision source, deliverable.md as its detailed canonical resolution, and related files, then write or update plan.md without changing PM decisions, preserving legacy paths, or expanding into unrelated work.
---

# Plan Update Loop

Input authority:
- `goal.md` is the sole PM decision source: target behavior plus explicit PM contract and architectural decisions.
- `deliverable.md` gives those goal decisions their detailed canonical architecture and direct refactor scope.
- `plan.md` is the detailed execution instruction for both. It must not invent, weaken, broaden, rename, or substitute either document.

Loop:
1. Read `goal.md`, `deliverable.md`, and all related files needed to understand the canonical design, direct consumers, tests, and constraints.
2. Write or update `plan.md` as detailed, step-by-step execution instructions. Name concrete files and symbols, preserve the deliverable's canonical placement/refactor decisions, migrate direct consumers, and remove obsolete paths.
3. Spawn one fresh read-only reviewer with no context.
4. While the reviewer runs, wait. Do not inspect files, edit files, or start other agents.
5. If the reviewer returns `PASS`, stop.
6. If it returns findings, spawn a fresh `design-agent` with no context
7. `design-agent` reads `goal.md`, `deliverable.md`, the findings, and related files. It gives plan-only direction that preserves goal behavior and deliverable architecture.
8. `main` updates `plan.md` and repeats from step 3 with a new reviewer.

Rules:
- Do not add compatibility-style side paths, aliases, fallbacks, wrappers, or duplicate contracts.
- Do not preserve legacy behavior that `goal.md` says must end. Do not treat the requested behavior change as a regression.
- Preserve every explicit PM decision in `goal.md` exactly. The plan may decide only details not prescribed by PM.
- Do not broaden a narrow goal into unrelated refactoring. Expand only when the deliverable proves a direct canonical migration/refactor is required.
- If a PM decision is missing or must change, update `goal.md` first. If `deliverable.md` conflicts with it, return a blocker; do not design around the gap or store a PM decision outside goal.md.

Reviewer prompt:

```text
Review `{path/to/plan.md}` against `{path/to/goal.md}`, `{path/to/deliverable.md}`, and all directly related project files. goal.md is the PM authority for target behavior and explicit contract/architecture decisions; deliverable.md resolves them canonically. Check that every goal requirement has a direct plan step and that no exact PM name, data semantic, ownership boundary, permission rule, realtime topology, or required removal was generalized or substituted. Independently discover source-of-truth contracts, peer patterns, and direct consumers, but report only blockers to the goal or deliverable, not unrelated improvement opportunities. Fail a plan that weakens a PM decision, preserves a legacy path, adds a compatibility/parallel path, omits a directly required migration/removal, contradicts the deliverable, or expands beyond the goal without a direct causal need. Require concrete file/symbol steps and validation. Return PASS only when the plan is detailed, canonical, and executable. Otherwise return only blocking findings with file evidence. Do not edit files, use skills, or spawn sub-agents.
```

Design-agent prompt:

```text
Review these plan findings from scratch: `{review findings}`. Read `{path/to/goal.md}` first for target behavior and explicit PM contract/architecture decisions, then `{path/to/deliverable.md}` for their canonical resolution, then `{path/to/plan.md}` and directly related files. Produce only plan-update direction. Do not reinterpret, generalize, rename, or substitute a PM decision; do not restore behavior goal.md intentionally removes, weaken deliverable decisions, or invent a broader refactor. Independently inspect canonical owners, peer patterns, and direct consumers to decide the smallest complete canonical migration. Reject compatibility paths, aliases, fallbacks, wrappers, duplicate contracts, and old/new parallel paths. If a finding exposes a missing PM decision, a goal/deliverable conflict, or genuinely required scope beyond the deliverable, return it as a blocker instead of designing around it. Do not edit files, use skills, or spawn sub-agents.
```
