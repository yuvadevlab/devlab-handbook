# Marketing, SEO, Access Requests & Safe Migrations Standard

> **Scope:** All deployed Yuva DevLab applications (`devlab-portal`, `devlab-ai-studio`, `fin-ai`, `quant-ai`, and future apps such as `knowledg-ai`, `incident-ai`, and `orchestr-ai`).  
> **Maintainer:** `yuva.devlab@gmail.com`

This standard keeps every public landing page, documentation route, SEO artifact, access request workflow, and database migration rollout uniform across the ecosystem.

---

## 1. Public Root (`/`) & CTA Hierarchy

- **Never auto-redirect `/` for signed-in users.** Keep `/` accessible as a static/CDN-cacheable public landing page in every app.
- **Hydration-safe auth state:** Initialize client auth state from SSR props (`initialToken`) and read `localStorage`/cookies inside `useEffect` (with JWT expiration checks) so SSR and client hydration never flicker between **Sign In** and **Open Dashboard**.
- **Uniform CTA hierarchy** (no open self-signup):
  - **Primary:** **`Sign In`** (routes to `devlab-portal` `/login`) or **`Open Console` / `Open Dashboard`** when signed in.
  - **Secondary:** **`Request Access`** (never "Request Early Access" or "Private Beta") for visitors requesting app access, a live demo, or integration details.
- **Context-aware banners:** Every marketing page's bottom CTA banner accepts props (`title`, `subtitle`, `primaryAction`, `secondaryAction`) from centralized UI copy catalogs and points **forward** — never linking back to the current page.

---

## 2. Canonical Next.js App Router Structure

Zero URL changes; uniform route-group organization in every app:

```text
src/app/
  (marketing)/       # Public SEO pages, docs, legal, blog (PublicHeader + PublicFooter)
  (auth)/            # Login / reset routes (where hosted)
  (dashboard)/       # Authenticated workspace routes (auth guard + app shell)
  api/               # Route handlers
  layout.tsx         # Root HTML/providers
  globals.css
  robots.ts
  sitemap.ts
  manifest.ts
  opengraph-image.tsx
  apple-icon.tsx
  icon.svg
  llms.txt/route.ts  # Curated crawl manifest for AI search & knowledg-ai
```

---

## 3. Canonical Responsive Breakpoints

Aligned with `@yuva-devlab/tokens` (`responsive-tokens.ts`):

| Tier        | Width Range    | Preferred (`min-width`)      | Fallback (`max-width`)       |
| :---------- | :------------- | :--------------------------- | :--------------------------- |
| Mobile      | `0 – 639px`    | Base styles (no media query) | `@media (max-width: 639px)`  |
| Large Phone | `640 – 767px`  | `@media (min-width: 640px)`  | `@media (max-width: 767px)`  |
| Tablet      | `768 – 1023px` | `@media (min-width: 768px)`  | `@media (max-width: 1023px)` |
| Desktop     | `1024px+`      | `@media (min-width: 1024px)` | —                            |

- Never use `@media (max-width: 768px)` for phone-only styles — it hits tablet portrait (`768px`). Use `max-width: 767px` (or `639px`).
- Avoid ad-hoc off-grid breakpoints (`600px`, `680px`, `850px`, `860px`, `868px`, `900px`, `960px`, `1100px`).

---

## 4. SEO & `knowledg-ai` Crawl Readiness

Every app ships:

- Unique `<title>`, `description`, and canonical URL per `(marketing)` page.
- Dynamic `opengraph-image.tsx`, `apple-icon.tsx`, `icon.svg`, `manifest.ts`, `robots.ts`, and `sitemap.ts` (auto-listing every public route).
- Reusable `JsonLdScript` component emitting:
  - Home: `Organization` + `WebSite` + `SoftwareApplication` + `FAQPage`
  - Docs/feature/legal pages: `BreadcrumbList` + `TechArticle`
- **`/llms.txt` route** summarizing every public page, doc, feature guide, and policy URL so future `knowledg-ai` crawling and AI search engines can ingest grounded content cleanly.
- Strict semantic HTML (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `h1` → `h2` → `h3`) and self-contained rendered copy.
- **Zero hardcoded UI strings** — all labels, metadata, FAQs, and doc tables live in centralized UI copy catalogs (`lib/ui-copy/` or `constants/`).

---

## 5. Centralized Access / Demo Requests & Notifications

- **Single database & API in `devlab-portal`:**
  - Prisma model: `AccessRequest` (`access_requests` table, status enum: `PENDING` | `APPROVED` | `REJECTED`).
  - Public throttled endpoint: `POST /api/v1/access-requests` (honeypot filtering, rate limit 5/min).
  - Admin endpoints (`SUPER_ADMIN` / `ADMIN` only): `GET /api/v1/access-requests`, `PATCH /api/v1/access-requests/:id`.
  - Public standalone page: `devlab-portal/request-access?app=<id>`.
  - Admin moderation view: `devlab-portal/access-requests`.
- **Spoke app integration:** Link to `${PORTAL_WEB_URL}/request-access?app=<app-id>`, or proxy a local modal (like `fin-ai`) directly to Portal's `POST /api/v1/access-requests`. Never persist requests to local JSON files.
- **Notifications (`NotificationsModule` in `devlab-portal`):**
  - Outbound email via Resend REST API (`https://api.resend.com/emails` using `RESEND_API_KEY` and `EMAIL_FROM`, defaulting to `DevLab Portal <onboarding@resend.dev>`, zero extra SDK deps).
  - Admin alert email to `ADMIN_NOTIFICATION_EMAIL` (default `yuva.devlab@gmail.com`) + optional Discord webhook (`DISCORD_WEBHOOK_URL`).
  - Gracefully logs when provider env vars are unset.

---

## 6. Safe Zero-Data-Loss Prisma Migrations

- **Local / Dev (manual):** Run `pnpm db:migrate -- --name <desc>` and commit `prisma/schema.prisma` + `prisma/migrations/`.
- **Staging (automatic on push to `main`) & Prod (automatic on promote):** Use the shared reusable workflow `yuvadevlab/.github/.github/workflows/reusable-prisma-migrate.yml@main`:
  - Never run migrations at container startup (`CMD`).
  - Never run `prisma db push` in staging/prod — always use `prisma migrate deploy`.
  - Blocks destructive SQL (`DROP TABLE`, `DROP COLUMN`, `TRUNCATE`, broad `DELETE FROM ...;`) unless `allow-destructive: true` is explicitly passed after taking a backup/snapshot.
  - Uses `concurrency` with `cancel-in-progress: false` and prefers unpooled `DIRECT_URL` over pooled `DATABASE_URL` for Postgres advisory-lock safety.
  - Follow **Expand-and-Contract** (add nullable → deploy & backfill → remove old column in a later PR) for zero-downtime breaking schema changes.
