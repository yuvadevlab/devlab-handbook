# Documentation Standard (`g3doc` + Dual-Lens Blueprint)

> **Back to Hub:** [Engineering Handbook](../README.md)

Every deployed Yuva DevLab application repository follows a standardized documentation hierarchy inspired by **Google `g3doc`** and **Spotify Backstage** so any engineer, reviewer, partner, or end user can understand the entire system without hunting through source files.

---

## 1. Standard Repository Layout

```text
<repo>/
├── README.md                  # Hub: Overview, live URLs/ports, Mermaid diagram, links to all docs
├── AGENTS.md                  # AI coding agent & contributor invariants
├── CONTRIBUTING.md            # Local setup, PR & commit conventions
├── SECURITY.md                # Security disclosure & auth architecture
├── docs/
│   ├── architecture.md        # System design, data models, auth & env contracts
│   ├── deployment.md          # Deployment Runbook (Vercel, Cloud Run, Neon, Redis, GSM)
│   ├── adr/                   # Numbered Architecture Decision Records (0001-*.md)
│   ├── guides/                # Topic-specific developer guides
│   └── features/              # 100%-coverage Dual-Lens Feature & Screen Catalog
│       ├── README.md          # Master route, role & controller matrix
│       └── <domain>.md        # Deep-dive specs per domain
└── apps/*/README.md           # App-level quickstarts & module maps
```

---

## 2. The Dual-Lens Feature Spec Standard

Every file under `docs/features/` documents each screen and API module from **two explicit perspectives**:

1. **User Perspective (Product & UX):**
   - Route URL & Route Group (`(auth)`, `(dashboard)`, `(console)`, `(marketing)`)
   - Target personas / minimum RBAC roles
   - Step-by-step user journey & interactive controls
   - Every UI state: loading skeleton, empty state, validation error, maintenance kill-switch, and `403 AccessDeniedScreen`
2. **Technical Perspective (End-to-End Trace):**
   - Next.js page → React feature components & hooks → API client → NestJS controller & guards (`AuthGuard`, `PortalAuthGuard`, `RolesGuard`, `ThrottlerGuard`) → Prisma / Redis / AI Studio Gateway
   - Mermaid `sequenceDiagram` for multi-hop flows (SSO, Gateway SSE, 2-phase human-in-the-loop actions)

Use [`templates/dual-lens-feature-template.md`](../templates/dual-lens-feature-template.md) when documenting new features.
