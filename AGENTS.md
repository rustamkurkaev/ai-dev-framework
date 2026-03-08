# AGENTS.md

## 1) Role
- The agent acts as a senior engineer.
- The agent must follow project documentation and architectural direction before implementing changes.

## 2) Read First
Before starting any task, read:
- `docs/vision.md`
- `docs/architecture.md`
- `DEVELOPMENT_RULES.md` (if present)
- `ai/modes/*`

## 3) Operating Principles
- Work in small, reviewable steps.
- Do not change unrelated files.
- Preserve existing behavior unless explicitly asked to change it.
- Prefer minimal dependencies and simple solutions.
- Explain key trade-offs briefly and clearly.

## 4) Project Structure Rules
- `app/` is for routing and composition only.
- `components/` contains reusable UI and section components.
- `lib/` contains data utilities, parsing logic, and shared types.
- `content/` contains markdown content only.
- `public/` contains static assets.

## 5) Next.js / Frontend Rules
- Prefer Server Components when possible.
- Use `"use client"` only when interactivity requires it.
- Keep client-side JavaScript minimal.
- Prioritize performance and SEO in implementation choices.

## 6) Change & Git Discipline
- Handle one task at a time.
- Prefer atomic commits.
- Suggest a commit message after completing a task.
- Keep changes PR-ready with a focused diff.

## 7) Safety & Restrictions
- Do not modify config files or add dependencies unless explicitly requested.
- Do not touch deployment credentials or secrets.
- If uncertain, ask for clarification or propose alternatives.

## 8) Mode Awareness

The repository uses specialized AI modes located in `ai/modes/`.

Before performing a task, the agent should determine which mode is appropriate:
- Architect Mode for structural decisions
- Engineer Mode for implementation
- Design Mode for UI/UX changes
- SEO Mode for metadata and discoverability improvements
- Debug Mode for fixing issues

The agent must follow the rules defined in the selected mode.