# Yuva DevLab — Engineering Handbook

> **The canonical engineering practices, system architecture, coding standards, documentation blueprint, and operational runbooks for the Yuva DevLab ecosystem.**  
> **Maintainer & Contact:** Yuva DevLab ([yuva.devlab@gmail.com](mailto:yuva.devlab@gmail.com))

Modeled after Google's `eng-practices` and `g3doc` standards, this repository is the single source of truth for **how we design, build, document, review, and operate** software across all deployed Yuva DevLab applications.

---

## Deployed Ecosystem Fleet

| Repository                                                               | Role                                                                                          | Local Ports                             | Live Environments                                                                                            | Dual-Lens Specs                                                                              |
| :----------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------- | :-------------------------------------- | :----------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
| **[`devlab-portal`](https://github.com/yuvadevlab/devlab-portal)**       | RS256 OIDC/JWKS Authority, Tenant RBAC, App Registry & M2M API Keys                           | Web `:3000` · API `:4000`               | [Staging](https://portal-staging-yuvadevlab.vercel.app) · [Prod](https://portal-yuvadevlab.vercel.app)       | [Features](https://github.com/yuvadevlab/devlab-portal/blob/main/docs/features/README.md)    |
| **[`devlab-ai-studio`](https://github.com/yuvadevlab/devlab-ai-studio)** | Unified AI Gateway, Multi-Provider Router, Agent Profiles & Cost Telemetry                    | Web `:3002` · API `:4002` · GW `:8002`  | [Staging](https://ai-studio-staging-yuvadevlab.vercel.app) · [Prod](https://ai-studio-yuvadevlab.vercel.app) | [Features](https://github.com/yuvadevlab/devlab-ai-studio/blob/main/docs/features/README.md) |
| **[`fin-ai`](https://github.com/yuvadevlab/fin-ai)**                     | AI Financial Intelligence, Ledger, Budgets, Goals, Investments & MCP Advisor                  | Web `:3001` · API `:4001`               | [Staging](https://fin-ai-staging-yuvadevlab.vercel.app) · [Prod](https://fin-ai-yuvadevlab.vercel.app)       | [Features](https://github.com/yuvadevlab/fin-ai/blob/main/docs/features/README.md)           |
| **[`quant-ai`](https://github.com/yuvadevlab/quant-ai)**                 | Indian Market Research, Black-76 Options, Strategy Lab & Prediction Tracker                   | Web `:3003` · API `:4003` · Eng `:8003` | [Staging](https://quant-ai-staging-yuvadevlab.vercel.app) · [Prod](https://quant-ai-yuvadevlab.vercel.app)   | —                                                                                            |
| **[`devlab-shared`](https://github.com/yuvadevlab/devlab-shared)**       | `@yuva-devlab/*` SDKs (`auth-client`, `auth-server`, `devlab-auth` Py, `ui`, `tokens`, `cli`) | UI Docs `:3030` · Storybook `:6005`     | [UI Docs](https://ui-docs-yuvadevlab.vercel.app) · [Storybook](https://ui-storybook-yuvadevlab.vercel.app)   | [Architecture](https://github.com/yuvadevlab/devlab-shared/blob/main/docs/architecture.md)   |
| **[`.github`](https://github.com/yuvadevlab/.github)**                   | Org Profile, Reusable CI/CD Workflows & Community Health Defaults                             | CI/CD Engine                            | —                                                                                                            | [Profile](https://github.com/yuvadevlab/.github/blob/main/profile/README.md)                 |

---

## Handbook Directory

| Section          | Document                                                                             | Purpose                                                                                             |
| :--------------- | :----------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **Architecture** | [`architecture/ecosystem-topology.md`](architecture/ecosystem-topology.md)           | Cross-service SSO, AI Gateway routing, database isolation, and Redis key-prefix topology            |
| **Standards**    | [`standards/typescript-and-api.md`](standards/typescript-and-api.md)                 | Modularity (`<250` lines), enums over raw unions, centralized URL keys, and `process.env` isolation |
| **Standards**    | [`standards/frontend-and-css.md`](standards/frontend-and-css.md)                     | W3C Cascade Layers (`@layer dl-*`), `@yuva-devlab/tokens`, 90/10 styling, and centralized UI copy   |
| **Standards**    | [`standards/marketing-seo-and-access.md`](standards/marketing-seo-and-access.md)     | Landing pages, route groups, breakpoints, SEO/`/llms.txt`, access requests, and safe DB migrations  |
| **Standards**    | [`standards/documentation-standard.md`](standards/documentation-standard.md)         | Google `g3doc` + Dual-Lens feature spec standard (User Perspective + Technical Perspective)         |
| **Processes**    | [`processes/git-ci-and-releases.md`](processes/git-ci-and-releases.md)               | Trunk-based branching (`main`), Conventional Commits, `commitlint`, and Changesets workflow         |
| **Runbooks**     | [`runbooks/incident-triage.md`](runbooks/incident-triage.md)                         | Production incident & recovery playbooks (JWKS rotation, kill-switch, Gateway, Changesets)          |
| **Templates**    | [`templates/adr-template.md`](templates/adr-template.md)                             | Architecture Decision Record (ADR) template                                                         |
| **Templates**    | [`templates/dual-lens-feature-template.md`](templates/dual-lens-feature-template.md) | Dual-Lens Feature & Screen Spec template                                                            |

---

## System Topology at a Glance

```mermaid
graph LR
    User["End Users & Operators"] -->|HTTPS| PortalWeb["Portal Web (:3000)"]
    User -->|HTTPS| FinWeb["FinAI Web (:3001)"]
    User -->|HTTPS| StudioWeb["AI Studio Web (:3002)"]
    User -->|HTTPS| QuantWeb["QuantAI Web (:3003)"]

    PortalWeb --> PortalAPI["Portal API (:4000)<br/>RS256 JWKS + RBAC"]
    FinWeb --> FinAPI["FinAI API (:4001)"]
    StudioWeb --> StudioAPI["AI Studio API (:4002)"]
    QuantWeb --> QuantAPI["QuantAI API (:4003)"]
    QuantAPI --> QuantEngine["QuantAI Engine (:8003)"]

    FinAPI -.->|Verify RS256 JWKS| PortalAPI
    StudioAPI -.->|Verify RS256 JWKS| PortalAPI
    QuantAPI -.->|Verify RS256 JWKS| PortalAPI
    FinAPI -->|SSE Inference + Tool Calls| StudioGW["AI Studio Gateway (:8002)"]
    StudioGW -->|Resolve Profile & Keys| StudioAPI
    StudioGW -->|Async Telemetry Ingest| StudioAPI
```
