# Reference

This folder stores reusable templates and stable reference material.

Reference files are inputs for planning and implementation. They are not active task folders and should not be modified to track one task's progress.

## Contents

- `task-folder-template/`: starter files for a new task folder.
- Additional reference folders may contain external docs, copied examples, system diagrams, API notes, or project-specific design references.

## Task Folder Template

Use `task-folder-template/` when creating a new task:

```text
tasks/<task-name>/goal.md
tasks/<task-name>/deliverable.md
tasks/<task-name>/plan.md
```

After copying the template, fill the task-local files under `tasks/`. Do not edit the template to capture task-specific decisions.

## Reference Quality

Reference material should be:

- stable enough to reuse across tasks
- clearly named
- scoped to one technology, system, or design area
- cited from deliverables or plans when it informs a decision

If a reference becomes obsolete, update or remove it. Do not let old references guide new design as if they were canonical.
