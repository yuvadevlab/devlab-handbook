# Frontend, Design System & Semantic CSS Standards

> **Back to Hub:** [Engineering Handbook](../README.md)

---

## 1. Platform CSS & W3C Cascade Layers (`@layer dl-*`)

- **Pure Platform CSS:** All styling uses modern platform CSS, W3C Cascade Layers (`@layer dl-*`), and design tokens from `@yuva-devlab/tokens`.
- **Legacy Framework Prohibition:** Zero references to legacy utility-first CSS frameworks anywhere in code, comments, stylesheets, or documentation.

---

## 2. Semantic Component Architecture (90 / 10 Rule)

- **90% Semantic Component Styles:** Components (`AppCard`, `ProcessSupervisorDrawer`, `ApiKeysTable`, etc.) declare purpose-revealing semantic class names (`.dl-card`, `.app-card`, `.dl-table`) defined in modular domain stylesheets (`< 200` lines, strictly `< 250` lines) inside `@layer dl-components`.
- **Zero Utility Soup in JSX:** Long chains of atomic layout/visual classes in JSX markup are prohibited.
- **10% Macro Layout Glue:** `@layer dl-utilities` is reserved strictly for one-off page-level grid/spacing orchestration (`.dl-grid`, `.md:grid-cols-2`, `.mt-6`, `.hidden`).
- **Component-Scoped CSS Custom Properties:** Dynamic variants and accent colors are parameterized via CSS custom properties (e.g., `--card-accent`, `--card-padding`) mapped to `@yuva-devlab/tokens`.

---

## 3. Zero Hardcoded UI Copy

- **Rule:** User-facing labels, tooltips, empty states, error banners, placeholders, and descriptions must never be hardcoded inline inside JSX components.
- **Pattern:** Centralize all copy in dedicated UI copy catalogs (e.g., `lib/ui-copy/` or `constants/`).

---

## 4. Frontend Layering & `@<app>/ui` Boundary

- **Single CSS Home:** Keep all semantic component stylesheets under `packages/ui/src/styles/` and export them via `@<app>/ui/styles.css`. Do not duplicate component stylesheets inside `apps/web/src/styles/`.
- **App Boundary:** Feature modules under `apps/web/src/features/**` import UI primitives strictly from `@<app>/ui` rather than directly from `@yuva-devlab/ui` or `@yuva-devlab/tokens`.
- **Thin Route Files:** Keep Next.js `app/**/page.tsx` and `app/**/layout.tsx` focused on SSR, SEO metadata, and initial data loading; construct UI inside `apps/web/src/features/<feature>/components/`.
