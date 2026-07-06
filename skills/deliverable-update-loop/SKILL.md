---
name: deliverable-update-loop
description: Turn a vague feature request, product request, bug request, or manager ask into a complete deliverable.md. Use when Codex must independently inspect related files, peer patterns, and closest analogous contracts, write deliverable.md, and iterate with a fresh deliverable-reviewer that rejects compatibility-style patches and checks existing project files for missing system-design refactor requirements and PM decisions.
---

# Deliverable Update Loop

1. `main` reads the request and inspects all related existing project files, when a project exists.
2. `main` must not rely only on files named by the request or current deliverable. Independently discover:
   - peer implementations named as first-class, parallel, similar, or pattern sources
   - the closest analogous contracts/tools even when the request does not name them
   - lifecycle/status/review states, schemas, services, APIs, tools, permissions, registration, validation, tests, and cleanup/refactor requirements
   - whether each existing pattern is canonical to reuse, needs centralization/refactor, or is legacy/obsolete and must be removed
   - canonical file/module ownership for any new helper, module, endpoint, or test; if a richer domain operation stack already exists, reuse that owner or require a full domain-boundary refactor instead of adding a one-off side module
   - architecture-decision triggers such as system-wide refactor, canonical replacement, replace/remove legacy, no legacy support, first-class redesign, realtime parity with peer entities, server-side copilot/MCP mutation, Yjs-backed editing, or "how can this be possible?" questions; when present, make the canonical architecture decision from existing peer patterns and identify every old usage, caller, import, route, test, alias, fallback, and compatibility path that must be migrated or deleted
3. `main` writes or updates `deliverable.md` without inventing product decisions and without preserving compatibility-style support paths.
4. Spawn one fresh `deliverable-reviewer` sub-agent.
5. `deliverable-reviewer` independently reviews the request, `deliverable.md`, and all related existing project files if any.
6. If `deliverable-reviewer` returns `PASS`, close it and stop.
7. If it returns missing PM decisions, close it, ask the user, and do not mark the deliverable ready for plan.
8. If it returns other blocking findings, close it, update `deliverable.md`, and repeat from step 4 with a fresh reviewer.

`deliverable.md` is ready only when it makes contract decisions explicit, not implied.

Compatibility-style patches are never acceptable. The deliverable must define a canonical system-design refactor: reuse or centralize canonical existing contracts, migrate callers to the canonical path, and remove old, duplicate, fallback, alias, side-support, and legacy paths. "Reuse existing patterns" means reuse the current canonical design, not preserve legacy behavior or route new work through obsolete paths.

Exploratory wording is not permission to defer design. If the request asks how a capability can work, whether it should become first-class, or whether it should follow realtime/Yjs/copilot/MCP peer behavior, the deliverable must answer with a concrete architecture decision from existing system patterns. If peer parity requires replacing the current subsystem, the deliverable must require that replacement and retire the old subsystem instead of adding compatibility tools around it.

Required sections:
- `Summary`: desired behavior, acceptance criteria, in-scope work, and out-of-scope work.
- `Canonical Pattern Map`: for each requested capability, list the requested capability, existing peer patterns inspected, closest canonical analog, required parity behavior, intentional differences, and which inspected patterns are canonical-to-reuse vs legacy-to-remove.
- `Ownership / Scope Decisions`: for each entity/tool/contract/helper/module, state whether it is first-class or scoped, its owning module/domain/folder, boundaries it must not cross, existing contract it must reuse, when a new contract is allowed, and whether the current subsystem must be replaced or can remain canonical.
- `Contract Requirements`: data model/schema, lifecycle/status/review state, service/repository layer, API/RPC/MCP/copilot tools, registration/discovery, permissions/auth/workspace scoping, validation/errors, and tests.
- `Removal / Refactor Requirements`: hardcoded, legacy, duplicate, fallback, alias, side-support, or compatibility paths to remove; helpers/contracts to reuse or centralize; and every old usage/caller/import/route/test to migrate or delete. Include every inspected existing pattern that must not guide the new design.
- `Validation`: concrete checks, tests, migrations, and review expectations.
- `PM Decisions Still Needed`: exact product questions that cannot be decided from the request or existing project patterns.

Do not leave ownership, file/module placement, peer parity, lifecycle/review state, tool classification, schema, permissions, registration, or legacy-usage migration for a later planning step to infer.

Deliverable-reviewer prompt:

```text
Review `{path/to/deliverable.md}` against the manager's original request `{original request}` and the existing project, if any. Do not limit review to files or patterns named by the deliverable. Independently discover related files, peer implementations, and the closest analogous contracts/tools. Treat words like first-class, parallel, similar, and follow existing pattern as mandatory peer-parity requirements: inspect representative peer implementations and fail if the deliverable omits required lifecycle/status/review states, schemas, services, APIs, tools, permissions, registration, validation, tests, cleanup, or refactor requirements. Architecture-decision gate: fail if exploratory request wording like how can this work, should this be first-class, realtime like peers, Yjs-backed, or copilot/MCP edit/read/list is left unanswered; the deliverable must choose the canonical architecture from existing peer patterns, and if peer parity requires replacing the current subsystem, it must require retiring that subsystem instead of adding side tools around it. Existing-pattern gate: fail if the deliverable says to reuse an existing pattern without classifying it as canonical-to-reuse, needs-centralization/refactor, or legacy-to-remove; fail if it routes new work through a legacy/obsolete path instead of requiring that path to be migrated or removed. System-design refactor gate: fail any compatibility-style patch, side-support feature, fallback, alias, duplicate path, old/new dual path, or legacy preservation; only pass deliverables that define the canonical system design and require old callers/imports/routes/tests/helpers/contracts to migrate, centralize, or be removed. Placement gate: fail one-off helper/module/endpoint/test placement when a richer existing domain operation stack owns the capability; if the deliverable moves that capability to a new shared folder, it must require a canonical refactor of the whole domain boundary, not a single side helper. Fail if the deliverable lacks a Canonical Pattern Map for any requested capability, or if peer parity is named generally instead of enumerated contract by contract. Check that each requested entity/tool/helper/module is classified at the correct ownership level by closest existing analog, not by the draft's assumption; fail if a first-class capability is incorrectly scoped under an entity, a scoped capability is incorrectly promoted, or a helper/module is placed outside its canonical owner. Fail if ownership, scope, file/module placement, lifecycle/review state, schema, permissions, registration, tool classification, cleanup, legacy-usage migration, current-subsystem retirement/reuse, or refactor decisions would need to be inferred later. Decide whether any further PM decision is needed. Return PASS only if the deliverable fully defines product intent, ownership, scope, affected surfaces, current behavior to remove/refactor, data/default/migration behavior, validation, parity requirements, and PM decisions. Otherwise return only blocking findings, including exact PM questions when product decisions are missing. Do not edit files.
```
