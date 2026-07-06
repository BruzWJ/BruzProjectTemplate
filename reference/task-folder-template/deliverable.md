# Deliverable

Task Name: {{TASK_NAME}}
Status: draft
Project:
Branch:

> Replace every `TBD` before marking this deliverable ready. If a section does not apply, write `N/A` with the reason. Do not leave ownership, peer parity, lifecycle/review state, schema, permissions, registration, tool classification, cleanup, or refactor decisions for planning to infer.

## Summary

### Objective

TBD

### Desired End State

TBD

### Acceptance Criteria

- TBD

### Task Mode

TBD

## Stop Conditions

Stop and ask for PM/technical decision before continuing if:

- TBD

## Scope

### In Scope

- TBD

### Out of Scope

- TBD

### Explicit Non-Goals

- TBD

## Canonical Pattern Map

For each requested capability, add one block. Do not rely only on files named by the request. Inspect peer implementations and the closest existing analogs.

### Capability: TBD

- Requested capability:
- Existing peer pattern(s) inspected:
- Closest canonical analog:
- Required parity behavior:
- Required lifecycle/status/review state:
- Required schemas/contracts:
- Required service/API/tool/registration surfaces:
- Intentional differences from peer patterns:
- Files/symbols that prove this pattern:

## Ownership / Scope Decisions

For each entity, tool, API, schema, helper, or contract, state the canonical ownership explicitly.

### Decision: TBD

- First-class or scoped:
- Owning module/domain:
- Boundary it must not cross:
- Existing contract/helper/pattern it must reuse:
- New contract/helper allowed only if:
- Why this is the canonical scope:
- Files/symbols that prove this decision:

## Contract Requirements

### Data Model / Schema

- Tables/columns/types:
- Nullability/defaults:
- Indexes/uniqueness:
- Migration expectations:
- Existing data handling:

### Lifecycle / Status / Review State

- Lifecycle states:
- Review/staging states:
- Acceptance/rejection/apply behavior:
- Replay/conflict/staleness behavior:
- Current behavior to remove:

### Services / Repositories / Helpers

- Existing helpers to reuse:
- Helpers/contracts to centralize:
- Duplicated or legacy helpers to remove:
- New helper boundaries, if allowed:

### API / RPC / MCP / Copilot Tools

- External surfaces:
- Internal surfaces:
- Tool classification, first-class vs entity-scoped:
- Registration/discovery:
- Input contract:
- Output contract:
- Error contract:

### UI / Runtime Surfaces

- User/admin/widget/editor surfaces:
- Runtime/service/job/workflow surfaces:
- State source of truth:
- Realtime/caching behavior:

### Permissions / Auth / Workspace Scope

- Actor:
- Workspace/user/org scope:
- Permission checks:
- Isolation boundaries:
- Unauthorized behavior:

### Validation / Errors

- Validation rules:
- Error messages or error types:
- Edge cases:

### Tests

- Unit tests:
- Integration tests:
- UI/runtime tests:
- Type checks:

## Removal / Refactor Requirements

Remove or refactor these as part of the deliverable. Do not keep compatibility paths, aliases, fallbacks, duplicate contracts, or old/new parallel implementations.

- Hardcoded behavior to remove:
- Legacy behavior to remove:
- Duplicate functionality/contracts to collapse:
- Fallbacks/aliases to delete:
- Files/symbols expected to be removed or rewired:
- Existing behavior that must not remain as side support:

## Constraints / Invariants

- Follow project `AGENTS.md`.
- Do not edit generated migration files.
- Do not add legacy support, compatibility backfills, dual paths, or fallback runtimes.
- Prefer removing complexity over adding new abstractions.
- Reuse existing canonical patterns before creating new contracts.
- Do not extract tiny helper methods unless they provide reuse, hide real complexity, or express stable domain meaning.
- TBD

## Success Criteria

- TBD

## Validation

### Automated

- Command:
  - Expected result:

### Manual

- Scenario:
  - Expected result:

### Repository Cleanup Checks

- Search/check:
  - Expected result:

## Risks / Assumptions

### Risks

- TBD

### Assumptions

- TBD

## PM Decisions Still Needed

Leave this section empty only when there are no unresolved product choices.

### Decision: TBD

- Exact unanswered product decision:
- Options:
- Why existing project patterns cannot decide it:
- Why planning/implementation cannot proceed safely without it:

## References

### Request

- TBD

### Project Instructions

- `AGENTS.md`

### Related Files / Patterns Inspected

- TBD

### External References

- TBD
