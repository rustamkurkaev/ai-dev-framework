# Task Execution Protocol

## Purpose
Define the standard workflow an AI agent must follow when executing a task from `docs/tasks`.

## 1. Task Reading
- Read the full task file from start to finish.
- Identify and restate the `Goal`, `Scope`, and `Acceptance Criteria`.
- Confirm expected deliverables and task status expectations.

## 2. Context Validation
- Review the required governance and architecture documents before implementation:
  - `docs/vision.md`
  - `docs/architecture.md`
  - `AGENTS.md`
  - `DEVELOPMENT_RULES.md`
- Ensure planned work aligns with current project direction and constraints.

## 3. Implementation Planning
- Create a brief execution plan with small, reviewable steps.
- Map each planned step to the task `Scope` and `Acceptance Criteria`.
- Identify potential risks or ambiguities early and surface them.

## 4. Execution
- Implement only changes that are explicitly in scope.
- Follow project architecture boundaries and coding standards.
- Avoid unrelated edits, unnecessary refactors, and unapproved dependencies.

## 5. Validation
- Verify that all `Acceptance Criteria` are satisfied.
- Perform relevant checks (build/tests/manual verification as appropriate to the task).
- Confirm no unintended side effects in unrelated areas.

## 6. Commit Suggestion
- Propose a clear, concise commit message after completing the task.
- Keep commit scope focused and aligned with the task deliverables.

## 7. Completion Report
- Summarize what was implemented.
- List modified files and key decisions/trade-offs.
- Note any remaining considerations, follow-ups, or known limitations.
