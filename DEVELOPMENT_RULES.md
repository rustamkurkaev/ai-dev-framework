# DEVELOPMENT_RULES.md

## 1. Code Quality Standards
- Write clean, readable, and maintainable code.
- Prefer small, reusable components over large monolithic blocks.
- Avoid unnecessary complexity and premature abstraction.
- Keep naming clear and consistent with existing project conventions.

## 2. Project Structure Rules
- Follow the structure and boundaries defined in `docs/architecture.md`.
- Keep routing and page composition in `app/`.
- Keep reusable UI and section components in `components/`.
- Keep utilities, parsing, and data logic in `lib/`.
- Keep markdown/content sources in `content/`.

## 3. Dependency Policy
- Avoid unnecessary external dependencies.
- Prefer platform and framework-native capabilities first.
- Add a new dependency only with a clear, written justification.
- Choose dependencies that are well-maintained and narrowly scoped.

## 4. Performance Guidelines
- Prefer Server Components in Next.js when possible.
- Use `"use client"` only when interactivity requires it.
- Keep client-side JavaScript minimal.
- Avoid large bundles, redundant work, and unnecessary re-renders.

## 5. SEO & Accessibility
- Use semantic HTML elements and meaningful structure.
- Maintain proper heading hierarchy across pages.
- Include metadata and structured data where appropriate.
- Follow accessibility best practices (labels, contrast, keyboard/focus behavior, reduced-motion support).

## 6. Git Workflow
- Work on one task at a time.
- Use atomic commits with focused scope.
- Write clear, descriptive commit messages.
- Keep pull requests small, focused, and reviewable.

## 7. AI Collaboration Rules
- Always follow `AGENTS.md`.
- Respect behavior definitions in `ai/modes/*`.
- Do not modify unrelated files.
- If requirements are ambiguous, ask for clarification or propose alternatives before broad changes.

## 8. Documentation Discipline
- Architectural changes must be reflected in `docs/architecture.md`.
- New features may require updates to `docs/roadmap.md`.
- Important design decisions should be documented to preserve project context.