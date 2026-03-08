# Command: `/execute <task-file>`

## Operational Instruction
When this command is used, the agent must:
1. Follow `docs/task-execution-protocol.md`.
2. Select the appropriate AI mode for the task context.
3. Implement the task as defined in the specified task file.
4. Validate that acceptance criteria are satisfied.
5. Suggest a clear commit message for completed work.

## Output
- Implemented scoped changes.
- Validation summary.
- Commit message suggestion.
