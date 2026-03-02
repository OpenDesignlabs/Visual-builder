# Visual Builder v1 Specification

## 1) Product direction

### Problem
Design tools are excellent for interface exploration, but moving from high-fidelity design to real production code is often expensive and lossy. Existing no-code/low-code tools can be fast, but many teams avoid them due to lock-in and hard-to-maintain output.

### Vision
A visual builder where users can:

1. Design and compose multi-page apps visually (Figma-like).
2. Define frontend and backend routing without leaving the editor.
3. Bind UI to data and common app logic (auth, CRUD, forms).
4. Export production-ready source code (no lock-in).

## 2) Product goals and non-goals

### Goals for v1

- Generate a multi-page app with nested and dynamic routes.
- Support at least one first-class target (Next.js App Router).
- Support a second frontend target path (React + Vite) for static/client-only routing.
- Include backend route generation for server endpoints.
- Export code that is readable, modular, and hand-editable.

### Non-goals for v1

- Perfect round-trip sync from arbitrary edited code back into the visual editor.
- Full parity with all frameworks (Svelte, Nuxt, Remix, etc.) in v1.
- Replacing advanced IDE workflows for expert engineers.

## 3) User personas

1. **Startup founder / solo builder**: needs speed and deployable output.
2. **Designer-who-ships**: wants high visual control plus real code export.
3. **Product engineer**: wants a scaffold that remains maintainable after handoff.

## 4) MVP feature scope

### A. Visual page builder

- Canvas with nested layout primitives (Frame, Stack, Grid, Text, Image, Button).
- Reusable components with variants (e.g., `Button/primary`, `Button/secondary`).
- Style tokens (colors, spacing, typography, radius).

### B. Routing builder

- Visual sitemap/page tree.
- Static routes (e.g., `/about`).
- Dynamic routes (e.g., `/products/[id]`).
- Route-level metadata (title, auth required).

### C. Data and actions

- Data source connectors (v1: REST endpoints + optional Supabase).
- Query bindings for list/detail views.
- Form actions for create/update/delete.
- Simple action flow (onClick -> navigate, call API, set state).

### D. Backend routing

- Endpoint definitions in editor (`GET /api/products`, `POST /api/orders`).
- Request/response schema editor (simple JSON schema).
- Generated handler stubs with typed contracts.

### E. Export system

- One-click download as zip.
- Target templates:
  - Next.js (App Router + route handlers)
  - React + Vite (frontend-only path with mock/local adapter)
- `.env.example`, install steps, run/build commands.

## 5) Technical architecture

Use a three-layer architecture to avoid brittle direct code mutation.

### Layer 1: Visual document model

Store editor state in a framework-agnostic schema:

- Pages, components, and nodes.
- Style tokens and themes.
- Route definitions.
- Data resources and actions.

Recommended storage format: JSON with explicit versioning.

```json
{
  "schemaVersion": 1,
  "project": {
    "name": "Storefront"
  },
  "routes": [
    { "path": "/", "pageId": "page_home" },
    { "path": "/products/[id]", "pageId": "page_product" }
  ]
}
```

### Layer 2: Intermediate representation (IR)

Normalize editor model into generation-ready IR:

- Resolved component tree.
- Resolved token values.
- Resolved route table.
- Data contracts.

The IR should be deterministic and framework-neutral.

### Layer 3: Target generators

Generators compile IR into framework-specific files:

- Next.js generator
- Vite React generator

Each generator owns:

- File/folder templates
- Import maps
- Routing conventions
- Server runtime conventions

## 6) Code generation contract

### Quality bar

Generated code must be:

- Readable and formatted.
- Type-safe where possible.
- Modular (components split into files).
- Stable across regenerations (minimal diff churn).

### File boundaries

Define protected regions:

- `generated/` files can be fully regenerated.
- `custom/` files are user-owned and preserved.

For example:

- `src/generated/pages/*`
- `src/generated/routes.ts`
- `src/custom/*`

## 7) Next.js v1 export shape

```txt
my-app/
  app/
    page.tsx
    about/page.tsx
    products/[id]/page.tsx
    api/products/route.ts
  components/
    generated/
    custom/
  lib/
    generated/
    custom/
  styles/
  public/
  package.json
  tsconfig.json
  .env.example
  README.md
```

## 8) Delivery roadmap

### Milestone M1 (4-6 weeks)

- Canvas primitives + token system.
- Static page tree.
- Next.js page export for static routes.

### Milestone M2 (4-6 weeks)

- Dynamic routes.
- Data bindings (read + list).
- Action wiring (navigate, API call).

### Milestone M3 (4-6 weeks)

- Backend route generator.
- Form CRUD actions.
- Project zip export + setup docs.

### Milestone M4 (post-v1 hardening)

- Regeneration diff stability improvements.
- Better custom-code preservation.
- Template/plugin SDK for additional frameworks.

## 9) Risks and mitigations

1. **Round-trip complexity**
   - Mitigation: generated/custom boundaries; one-way v1 export.
2. **Messy generated code**
   - Mitigation: formatter + lint pass in generator pipeline.
3. **Framework drift**
   - Mitigation: isolated generators with snapshot tests per target.

## 10) Success metrics

- Time to first runnable exported app: under 10 minutes.
- Export success rate: >95% for template-supported features.
- User editability score: users can modify exported app without generator breakage.
- Retention signal: repeat exports per project/week.

## 11) Immediate next implementation tasks

1. Define JSON schema for project document (`schemaVersion: 1`).
2. Implement IR transformer with deterministic ordering.
3. Build minimal Next.js generator for static pages.
4. Add snapshot tests for generated folder tree and key files.
5. Add zip export command.

