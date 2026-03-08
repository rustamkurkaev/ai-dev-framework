# Command: `/next`

## Goal
Execute the next available planned task from `docs/tasks` automatically.

## Behavior
1. Scan `docs/tasks` for task files.
2. Ignore:
   - `TASK_TEMPLATE.md`
   - completed tasks
   - bootstrap tasks
3. Select the first task with status: `Planned`.
4. Execute the task by following `docs/task-execution-protocol.md`.
5. Choose mode based on task content:
   - design changes -> `design-mode`
   - architecture -> `architect-mode`
   - code implementation -> `engineer-mode`
   - SEO work -> `seo-mode`
   - bug fixing -> `debug-mode`
6. Implement only the scoped changes defined in the task.
7. Validate acceptance criteria.
8. Produce:
   - completion report
   - suggested commit message

## Rules
- Do not create tasks automatically.
- Do not modify task definitions automatically.
- Execute only existing tasks.
