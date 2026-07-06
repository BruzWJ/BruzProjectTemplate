# Bruz Project Template

This template turns a request into a reviewed implementation through four local skills:

```mermaid
flowchart LR
    A[Request] --> B[deliverable.md]
    B --> C[plan.md]
    C --> D[Implementation]
    D --> E[Reviewed branch]
```

Compatibility-style patches are not allowed. Work must end as a canonical system design: reuse or centralize canonical contracts, migrate callers, and remove old, duplicate, fallback, alias, side-support, and legacy paths.

## Layout

- `projects/`: application or package source projects.
- `reference/`: reusable templates and stable reference material.
- `tasks/`: task folders created from `reference/task-folder-template`.
- `skills/`: local workflow skills used by agents.

## Task Lifecycle

1. Create `tasks/<task-name>/` from `reference/task-folder-template/`.
2. Use `skills/deliverable-update-loop/SKILL.md` to write `deliverable.md`.
3. Use `skills/plan-update-loop/SKILL.md` to write `plan.md`.
4. Use `skills/execution-update-loop/SKILL.md` to implement `plan.md`.
5. Use `skills/review-fix-loop/SKILL.md` when branch review finds issues.

## Skill Loops

### `deliverable-update-loop`

Creates the product and architecture contract.

```mermaid
flowchart LR
    A[Request] --> B[main writes deliverable]
    B --> C{reviewer}
    C -->|PASS| D[stop: ready for plan]
    C -->|PM decision missing| E[stop: ask PM]
    C -->|findings| B
```

Stop when `deliverable.md` has explicit product intent, ownership, canonical pattern map, contract requirements, removal/refactor requirements, validation, and PM decisions.

### `plan-update-loop`

Turns `deliverable.md` into executable steps.

```mermaid
flowchart LR
    A[deliverable.md] --> B[main writes plan]
    B --> C{reviewer}
    C -->|PASS| D[stop: ready for execution]
    C -->|findings| E[design-agent]
    E --> F{deliverable gap?}
    F -->|yes| G[stop: update deliverable or ask PM]
    F -->|no| B
```

Stop when `plan.md` is concrete, preserves deliverable decisions, names files/symbols, includes cleanup, and leaves no architecture decisions for execution.

### `execution-update-loop`

Implements `plan.md`.

```mermaid
flowchart LR
    A[plan.md] --> B[main edits]
    B --> C{reviewer}
    C -->|PASS| D[stop: implementation done]
    C -->|findings| E[design-agent]
    E --> B
    C -->|blocker| F[stop: report blocker]
```

Stop when local changes fully match `plan.md`, or when a real blocker is reported with file evidence.

### `review-fix-loop`

Fixes review findings until the branch passes macro review.

```mermaid
flowchart LR
    A[macro findings] --> B[main verifies]
    B --> C{real?}
    C -->|no| H[macro-reviewer]
    C -->|yes| D[design-agent]
    D --> E[main edits]
    E --> F{micro-reviewer}
    F -->|fail| E
    F -->|pass| G[git-agent]
    G --> H{macro-reviewer}
    H -->|PASS| I[stop: reviewed branch]
    H -->|findings| B
```

Stop when macro-reviewer passes. Main performs edits; review agents do not edit files.

## Quality Rules

- `deliverable.md` is the source of product and architecture truth.
- `plan.md` must follow `deliverable.md`; it must not invent or weaken decisions.
- Existing patterns must be classified as canonical-to-reuse, needs-refactor, or legacy-to-remove.
- First-class, realtime, Yjs-backed, MCP/copilot edit/read/list, and system-wide refactor requests require explicit architecture decisions.
- If current behavior is obsolete, migrate callers and remove the old path.
- Do not preserve old/new dual paths, aliases, fallbacks, or compatibility support.
- Do not edit generated migration files.
- Prefer deleting complexity over adding abstractions.
