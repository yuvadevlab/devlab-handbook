# <Feature / Domain Name> (Dual-Lens Spec)

Covers `<routes>` and `<controllers>` in `<repo>`.

> **Back to Index:** [Features Catalog](./README.md) · [Architecture](../architecture.md)

---

## 1. <Screen / Feature Name> (`<route>`)

### User Perspective (Product & UX)

- **Route:** `<route>` (inside `<route-group>`)
- **Target Personas:** `<roles>`
- **User Journey:**
  1. Step 1
  2. Step 2
- **UI States:**
  - **Loading:** Skeleton / spinner behavior
  - **Empty:** Empty state CTA
  - **Validation / Error:** Inline & toast feedback
  - **Access Control:** `403 AccessDeniedScreen` / Maintenance state

### Technical Perspective (End-to-End Trace)

- **Frontend:** `apps/web/src/app/...` → `apps/web/src/features/...`
- **Backend Endpoints:**
  - `METHOD /path` (`*.controller.ts`, Guards: `@UseGuards(...)` / `@Roles(...)`) — Behavior & persistence (`Prisma` / `Redis`)

```mermaid
sequenceDiagram
  autonumber
  participant User as Browser
  participant API as Backend API
  participant DB as Database / Cache

  User->>API: Request
  API->>DB: Read / Write
  API-->>User: Response
```
