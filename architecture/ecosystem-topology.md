# Ecosystem Topology & Cross-Service Architecture

> **Back to Hub:** [Engineering Handbook](../README.md)

This document defines the canonical network topology, identity boundaries, data isolation, and runtime communication contracts across all deployed **Yuva DevLab** services (co-located in **US-East**: `us-east1` Cloud Run, `iad1` Vercel, `aws-us-east-1` Neon, `us-east-1` Upstash / Infisical).

---

## 1. Canonical Port & Deployment Matrix

| Service                        | Local Port | Staging (Vercel / Cloud Run `us-east1`)                          | Prod (Vercel / Cloud Run `us-east1`)                     | Database Provider & Name             |
| :----------------------------- | :--------- | :--------------------------------------------------------------- | :------------------------------------------------------- | :----------------------------------- |
| **`yuvaraj-portfolio` Web**    | `:3000`    | `yuvaraj-pattabi-staging.vercel.app`                             | `yuvaraj-pattabi.vercel.app`                             | —                                    |
| **`devlab-portal` Web**        | `:3001`    | `portal-staging-yuvadevlab.vercel.app`                           | `portal-yuvadevlab.vercel.app`                           | —                                    |
| **`devlab-portal` API**        | `:4001`    | `devlab-portal-api-staging-293436328335.us-east1.run.app`        | `devlab-portal-api-293436328335.us-east1.run.app`        | Neon (`devlab_portal`)               |
| **`fin-ai` Web**               | `:3003`    | `fin-ai-staging-yuvadevlab.vercel.app`                           | `fin-ai-yuvadevlab.vercel.app`                           | —                                    |
| **`fin-ai` API**               | `:4003`    | `fin-ai-api-staging-293436328335.us-east1.run.app`               | `fin-ai-api-293436328335.us-east1.run.app`               | Neon (`fin_ai`)                      |
| **`devlab-ai-studio` Web**     | `:3002`    | `ai-studio-staging-yuvadevlab.vercel.app`                        | `ai-studio-yuvadevlab.vercel.app`                        | —                                    |
| **`devlab-ai-studio` API**     | `:4002`    | `devlab-ai-studio-api-staging-293436328335.us-east1.run.app`     | `devlab-ai-studio-api-293436328335.us-east1.run.app`     | Neon (`devlab_ai_studio`)            |
| **`devlab-ai-studio` Gateway** | `:8002`    | `devlab-ai-studio-gateway-staging-293436328335.us-east1.run.app` | `devlab-ai-studio-gateway-293436328335.us-east1.run.app` | —                                    |
| **`quant-ai` Web**             | `:3004`    | `quant-ai-staging-yuvadevlab.vercel.app`                         | `quant-ai-yuvadevlab.vercel.app`                         | —                                    |
| **`quant-ai` API**             | `:4004`    | `quant-ai-api-staging-293436328335.us-east1.run.app`             | `quant-ai-api-293436328335.us-east1.run.app`             | Neon (`quant_ai`)                    |
| **`quant-ai` Engine**          | `:8004`    | `quant-ai-engine-staging-293436328335.us-east1.run.app`          | `quant-ai-engine-293436328335.us-east1.run.app`          | —                                    |
| **`devlab-shared` UI Docs**    | `:3050`    | `ui-docs-staging-yuvadevlab.vercel.app`                          | `ui-docs-yuvadevlab.vercel.app`                          | —                                    |
| **`devlab-shared` Storybook**  | `:6050`    | `ui-storybook-staging-yuvadevlab.vercel.app`                     | `ui-storybook-yuvadevlab.vercel.app`                     | —                                    |

---

## 2. Identity & Zero-Trust Authentication (`devlab-portal`)

- **Asymmetric RS256 Authority:** `devlab-portal` holds a persistent 2048-bit RSA private key (`JWT_PRIVATE_KEY`) and exposes public keys at `/.well-known/jwks.json` and `/.well-known/public.pem`.
- **Zero-Downtime Key Rotation:** `JWT_PREVIOUS_PUBLIC_KEY` remains published in the JWKS set during rotation windows so downstream apps never reject valid in-flight tokens.
- **Authorization Code + PKCE:** Downstream apps (`fin-ai`, `ai-studio`, `quant-ai`) redirect unauthenticated users to Portal `/login`, receive a single-use authorization code backed by Upstash Redis (`us-east-1`), and exchange it at `POST /oauth/token`.
- **Per-App Access Control:** Every JWT carries `role`, `tenant_id`, and `apps` (`UserAppAccess`). Downstream `PortalAuthGuard` verifies both the RS256 signature and that the caller's `apps` claim authorizes the target `APP_ID`. Unauthorized users receive `403` (`AccessDeniedScreen`).

---

## 3. Shared Infrastructure Isolation

- **Database Isolation:** Each backend service owns its own dedicated PostgreSQL database on Neon (`aws-us-east-1` — `devlab_portal`, `fin_ai`, `devlab_ai_studio`, `quant_ai`) with isolated `staging` and `prod` branches/environments. Cross-service state is shared only via authenticated APIs or sync webhooks.
- **Redis Key Prefix Isolation:** Upstash Redis (`us-east-1`) is shared cleanly via `REDIS_KEY_PREFIX` (`staging:portal:` vs `prod:portal:`), preventing cross-environment session or cache collisions.
- **Transactional Email & Alerts (`devlab-portal`):** Outbound transactional email is centralized in `devlab-portal` API (`NotificationsModule`) via the Resend REST API (`https://api.resend.com/emails`, using `RESEND_API_KEY`, `EMAIL_FROM`, and `ADMIN_NOTIFICATION_EMAIL`) alongside optional Discord webhook alerts (`DISCORD_WEBHOOK_URL`), so spoke apps do not manage separate email provider credentials.
- **AI Gateway Routing (`:8002`):** Consumer apps such as `fin-ai` never store raw LLM provider keys. Requests flow through `devlab-ai-studio` Gateway (`:8002`), which resolves versioned agent profiles and AES-256-GCM encrypted provider keys from Studio API (`:4002`), streams SSE responses, and emits async usage telemetry back to `POST /telemetry/ingest`.
