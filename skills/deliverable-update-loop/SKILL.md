---
name: deliverable-update-loop
description: Turn a request into a compact, lossless goal.md and a concrete deliverable.md. Use when Codex must preserve every PM behavior, contract, and architectural decision, inspect related project files, and resolve those decisions canonically without compatibility patches or unrelated scope.
---

# Deliverable Update Loop

Artifacts:
- `goal.md` is the compact, stable, sole record of PM requirements and decisions.
- `deliverable.md` is the detailed technical system-design contract that resolves those recorded decisions.

`goal.md` rules:
- Write or update it from the original request before project design work.
- Give every direct PM requirement a stable ID and preserve it one-for-one. Keep exact named tools, entities, data semantics, ownership boundaries, permissions, realtime topology, and required removals when the PM states them.
- Record target behavior, explicit PM contract and architectural decisions, behavior that must stop, acceptance scenarios, and unresolved PM questions.
- Keep the format concise, but do not generalize, omit, rename, or substitute a PM decision. Do not add agent-invented architecture, file paths, implementation steps, or refactor shape.
- Project discovery cannot change `goal.md`. Update it only when the user/PM clarifies or changes a PM decision.
- Do not record PM decisions, PM questions, or PM changes anywhere else. `deliverable.md`, `plan.md`, reviews, and implementation must reference the goal requirement ID instead.

Loop:
1. `main` writes or updates `goal.md` as the lossless PM requirement record. If the original request contains a requirement missing from goal.md, add it there; if a required PM decision is unknown, record the exact question there and ask before declaring the task ready.
2. `main` reads `goal.md`, inspects the request, and independently discovers the canonical owner, peer patterns, direct consumers, and current behavior that must change to achieve the goal. Do not limit discovery to named files.
3. `main` writes or updates `deliverable.md`. Give every goal requirement a detailed technical resolution; only decide details the PM did not prescribe and never store a new PM decision there.
4. Spawn one fresh `deliverable-reviewer` with no context.
5. If the reviewer returns `PASS`, stop.
6. If it finds a missing or ambiguous PM decision, update `goal.md` only from the user's answer and do not mark the deliverable ready.
7. For other blocking findings, update `deliverable.md` and repeat from step 4 with a fresh reviewer.

There is no goal-reviewer. The one `deliverable-reviewer` reads `goal.md` only as the PM source of truth while reviewing whether `deliverable.md` fully and faithfully resolves it.

Deliverable rules:
- `goal.md` is the sole PM source of truth. `deliverable.md` resolves each goal requirement into detailed canonical system design. Neither may silently change, generalize, rename, or substitute a goal decision.
- If an existing project pattern conflicts with an explicit PM decision, do not design a similar alternative around it. Surface the exact conflict as a PM blocker.
- Reuse existing patterns only when they are canonical. If the direct owner is legacy, duplicated, misplaced, or too narrow, refactor it and migrate its direct consumers.
- Compatibility-style patches are forbidden: no side support, fallback, alias, wrapper, duplicate contract, or old/new parallel path. A requested behavior change that replaces old behavior must retire that behavior.
- Do not expand a narrow goal into unrelated modernization. Expand the refactor only when source evidence shows it is directly required to satisfy the goal without a parallel or legacy path.
- Conversely, do not shrink an explicitly system-wide replacement into a local patch. When the goal requires replacement, define the full directly affected migration and removal surface.

Required `deliverable.md` sections:
- `Goal Coverage`: every goal requirement ID and the detailed deliverable section that resolves it. Do not duplicate PM decisions here.
- `Detailed Technical Resolution`: each goal requirement's canonical contract/refactor outcome.
- `Canonical Pattern Map`: peer patterns inspected, canonical owner, required parity, and legacy patterns to remove.
- `Ownership / Contract Requirements`: applicable data, lifecycle, services, APIs/tools, registration, permissions, UI/runtime, validation, and tests.
- `Removal / Refactor Requirements`: every direct caller, import, route, schema, helper, test, alias, fallback, or old behavior to migrate or remove.
- `Validation` and `References`.

Deliverable-reviewer prompt:

```text
Review `{path/to/deliverable.md}` using `{path/to/goal.md}` as the sole PM source, plus the manager's original request `{original request}` and the existing project. You are the only deliverable-reviewer, not a goal-reviewer. Build a one-to-one coverage check between the request, goal requirement IDs, and detailed deliverable resolutions. Return a deliverable finding when goal.md omitted, generalized, renamed, or substituted an explicit PM tool name, entity, data semantic, ownership boundary, permission rule, realtime topology, required removal, or acceptance outcome, because deliverable.md cannot faithfully resolve an absent decision. Do not place a missing PM requirement in deliverable.md: direct main to update goal.md. Then independently inspect related source files, peer implementations, canonical owners, and direct consumers needed to decide whether deliverable.md gives every goal requirement a detailed canonical technical resolution. Do not limit discovery to named files, but do not turn unrelated design defects into scope. Fail deliverable.md when it changes a goal decision, invents a similar alternative, relies on legacy/parallel compatibility, omits a directly required migration/removal, or expands beyond the goal without a direct causal need. If a project pattern conflicts with a goal decision, require an exact PM blocker in goal.md rather than a substitute design. If the goal explicitly replaces old behavior, preserving the old contract is a failure. Return PASS only when every goal requirement has a direct detailed deliverable resolution, canonical contract, migration/removal surface, and validation. Otherwise return only blocking findings or exact goal.md PM questions. Do not edit files, use skills, or spawn sub-agents.
```
