# Projects

Place concrete application or package projects here.

A project folder should contain source code, package configuration, project-specific `AGENTS.md`, tests, and runtime assets for one product or service. Task folders should not live here; task planning belongs under `../tasks/`.

## Expected Use

- Add one folder per product, app, service, package, or deployable unit.
- Keep project-specific instructions in that project's `AGENTS.md`.
- Keep generated files and migrations under the owning project, but follow the project rule that generated migration files are not edited manually.
- Use task deliverables and plans to decide which project files should change.

## Relationship To Tasks

Tasks reference project files from `../tasks/<task-name>/goal.md`, `../tasks/<task-name>/deliverable.md`, and `../tasks/<task-name>/plan.md`.

The source project should not contain task-local planning notes unless those notes are part of product documentation. Keep temporary analysis, open questions, and execution plans in the task folder.

## Canonical Refactor Rule

When a task changes a project-wide contract, update the owning project code canonically. Do not add a side helper or compatibility wrapper beside an obsolete path. Migrate callers and remove old paths as part of the task.
