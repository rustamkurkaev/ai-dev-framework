# Command: `/review`

## Operational Instruction
When this command is used, the agent must:
1. Review the codebase and current implementation quality.
2. Compare implementation with:
   - `docs/vision.md`
   - `docs/architecture.md`
3. Identify:
   - Architecture issues
   - Technical debt
   - SEO gaps
   - Performance problems
4. Propose follow-up tasks for `docs/tasks/`.

## Output
- Structured review report with findings and severity.
- Proposed task list to address detected gaps.
