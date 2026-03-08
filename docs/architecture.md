# Architecture

## 1. Project Structure

### `app/`
Application routing layer (Next.js App Router).  
Contains page entry points, route-level metadata, and layout composition.  
Responsibilities:
- Define URL structure and page boundaries.
- Compose sections/components into complete pages.
- Attach page-specific SEO and structured data where needed.

### `components/`
Reusable UI building blocks and section-level presentation units.  
Responsibilities:
- Encapsulate visual and interaction logic.
- Keep page files focused on composition, not implementation details.
- Support reuse across current and future pages.

### `content/`
Content source layer (Markdown and frontmatter-driven data).  
Responsibilities:
- Store human-editable text and project content.
- Separate copy/content management from UI code.
- Enable consistent rendering pipelines for sections/projects.

### `public/`
Static assets served directly (images, social previews, icons).  
Responsibilities:
- Host optimized static resources used by pages and metadata.
- Keep asset naming predictable for maintainability and SEO consistency.

### `lib/`
Domain utilities and content-processing logic.  
Responsibilities:
- Parse content files and normalize data for UI consumption.
- Define shared types and helper functions.
- Keep business/data logic out of UI components.

### `docs/`
Product, architecture, and delivery documentation.  
Responsibilities:
- Capture strategic intent (`vision`, `specs`, `roadmap`).
- Provide implementation guidance and decision history.
- Align product and engineering decisions over time.

## 2. Content Strategy

Content should remain file-based and structured through frontmatter + Markdown body:
- One file per content entity (hero/about/skills/contact/project item).
- Stable schema per content type (e.g., `title`, `summary`, `image`, `ctaText`, `ctaHref`).
- Slug-driven project organization (e.g., `content/projects/<slug>.md`).
- Presentation-neutral content: no styling logic in content files.

Guidelines:
- Add new sections by introducing a content file and a rendering component.
- Keep copy updates independent from component refactors.
- Validate required frontmatter fields at load time in `lib/` to avoid runtime breakage.

## 3. Component Architecture

Adopt a layered component model:
- Page composition components in `app/` (route orchestration only).
- Reusable UI/section components in `components/`.
- Data preparation in `lib/`, passed into components via typed props.

Design rules:
- Prefer small, single-purpose components.
- Keep components stateless unless interaction requires local state.
- Reuse primitives (buttons, section shells, content renderers) instead of duplicating markup.
- Keep client components minimal and explicit (`'use client'` only where required by interactivity).

## 4. Styling System

Tailwind is the primary styling system with shared design tokens and utility composition.

Principles:
- Use `app/globals.css` for global tokens, shared surface styles, and motion primitives.
- Use utility classes for local styling in components/pages.
- Avoid ad hoc one-off patterns when a shared class can enforce consistency.
- Preserve a single visual language (spacing scale, radii, border opacity, shadows, typography hierarchy).

Consistency rules:
- Define reusable “surface” patterns (e.g., glass cards, nav shells, media frames) once and reuse.
- Keep interaction states consistent (hover/focus/active) across navigation, cards, and CTA.
- Respect reduced-motion preferences for animated effects.

## 5. Performance Strategy

Performance should be a first-class constraint:
- Keep pages mostly server-rendered; use client components only for necessary interactivity.
- Optimize images with `next/image` and explicit dimensions.
- Prefer static content loading paths and avoid unnecessary runtime work.
- Minimize animation overhead; use GPU-friendly transforms and short effect stacks.
- Avoid large JS payload growth by limiting client-side dependencies and heavy logic in UI layers.

Operationally:
- Track Core Web Vitals and regressions before expanding visual complexity.
- Treat performance budgets as architecture constraints, not post-launch fixes.

## 6. SEO Strategy

SEO should be built into routing, metadata, and document semantics:
- Use route-level metadata definitions (title, description, OG/Twitter, canonical).
- Keep semantic HTML structure (`header`, `main`, `section`, heading hierarchy).
- Maintain structured data (JSON-LD) for relevant entities (person/projects/pages).
- Ensure sitemap/robots remain aligned with the active page set.

Content and discoverability:
- Keep slugs stable and human-readable.
- Use descriptive alt text and meaningful link labels.
- Ensure content is crawlable without client-side-only rendering dependencies.
