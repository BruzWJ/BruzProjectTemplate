# Deliverable

Task Name: {{TASK_NAME}}
Status: draft
Project:
Branch:

> `goal.md` is the sole PM decision source. This file gives every goal requirement a detailed canonical technical resolution. Do not add, reinterpret, generalize, rename, or substitute PM decisions here. If a PM decision is missing or conflicts with project reality, record the blocker in `goal.md`.

## Goal Coverage

For each goal requirement ID, state the detailed canonical outcome. Do not add work with no direct causal link to a goal requirement.

### Goal Requirement: PM-1

- Detailed technical resolution:
- Current behavior to replace, if any:
- Directly required affected surfaces and consumer migration:
- Validation proving this goal requirement:

## Canonical Pattern Map

### Capability: TBD

- Existing peer patterns inspected:
- Closest canonical analog:
- Canonical owner:
- Required parity behavior:
- Intentional differences:
- Legacy/duplicate patterns to remove:
- Files/symbols that prove this pattern:

## Ownership / Contract Requirements

### Decision: TBD

- Owning module/domain:
- Boundary it must not cross:
- Existing contract/helper/pattern to reuse or centralize:
- New contract/helper allowed only if:
- Direct consumers to migrate:
- Files/symbols that prove this decision:

## Applicable Contract Surface

Write `N/A` with a reason for every surface that does not apply.

### Data / Schema

- Tables/columns/types:
- Nullability/defaults:
- Migration and existing-data handling:

### Lifecycle / State

- Lifecycle/status/review state:
- Source of truth and realtime/caching behavior:
- Current state behavior to remove:

### Services / APIs / Tools

- Service/repository/helper contract:
- API/RPC/MCP/Copilot input and output contract:
- Registration/discovery:
- Validation/errors:

### UI / Runtime / Permissions

- User/runtime surfaces:
- Permissions and isolation boundaries:
- Unauthorized behavior:

### Tests

- Unit/integration/UI/runtime coverage:
- Type and cleanup checks:

## Removal / Refactor Requirements

No compatibility paths are allowed.

- Direct callers/imports/routes/tests to migrate or delete:
- Legacy/duplicate contracts and helpers to remove:
- Aliases/fallbacks/wrappers/side support to remove:
- Files/symbols expected to be rewired or deleted:

## Validation

### Automated

- Command:
  - Expected result:

### Manual

- Scenario:
  - Expected result:

### Cleanup

- Search/check:
  - Expected result:

## Assumptions / Risks

- Project facts assumed:
- Delivery risks:

## References

- `goal.md`
- Request:
- Project instructions:
- Related files/patterns inspected:
