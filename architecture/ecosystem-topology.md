# Ecosystem Topology & Cross-Service Architecture

> **Back to Hub:** [Engineering Handbook](../README.md)

This document defines the canonical network topology, identity boundaries, data isolation, and runtime communication contracts across all deployed **Yuva DevLab** services.

---

## 1. Canonical Port & Deployment Matrix

| Service                        | Local Port | Vercel / Cloud Run (Dev)                               | Vercel / Cloud Run (Prod)                          | Neon Database      |
| :----------------------------- | :--------- | :----------------------------------------------------- | :------------------------------------------------- | :----------------- |
| **`devlab-portal` Web**        | `:3000`    | `portal-dev-yuvadevlab.vercel.app`                     | `portal-yuvadevlab.vercel.app`                     | —                  |
| **`devlab-portal` API**        | `:4000`    | `devlab-portal-api-dev-3vk6wlo5vq-as.a.run.app`        | `devlab-portal-api-3vk6wlo5vq-as.a.run.app`        | `devlab_portal`    |
| **`fin-ai` Web**               | `:3001`    | `fin-ai-dev-yuvadevlab.vercel.app`                     | `fin-ai-yuvadevlab.vercel.app`                     | —                  |
| **`fin-ai` API**               | `:4001`    | `finai-api-dev-3vk6wlo5vq-as.a.run.app`                | `finai-api-3vk6wlo5vq-as.a.run.app`                | `finai`            |
| **`devlab-ai-studio` Web**     | `:3002`    | `ai-studio-dev-yuvadevlab.vercel.app`                  | `ai-studio-yuvadevlab.vercel.app`                  | —                  |
| **`devlab-ai-studio` API**     | `:4002`    | `devlab-ai-studio-api-dev-3vk6wlo5vq-as.a.run.app`     | `devlab-ai-studio-api-3vk6wlo5vq-as.a.run.app`     | `devlab_ai_studio` |
| **`devlab-ai-studio` Gateway** | `:8002`    | `devlab-ai-studio-gateway-dev-3vk6wlo5vq-as.a.run.app` | `devlab-ai-studio-gateway-3vk6wlo5vq-as.a.run.app` | —                  |
| **`devlab-shared` UI Docs**    | `:3030`    | `ui-docs-dev-yuvadevlab.vercel.app`                    | `ui-docs-yuvadevlab.vercel.app`                    | —                  |
| **`devlab-shared` Storybook**  | `:6005`    | `ui-storybook-dev-yuvadevlab.vercel.app`               | `ui-storybook-yuvadevlab.vercel.app`               | —                  |

---

## 2. Identity & Zero-Trust Authentication (`devlab-portal`)

- **Asymmetric RS256 Authority:** `devlab-portal` holds a persistent 2048-bit RSA private key (`JWT_PRIVATE_KEY` in GCP Secret Manager) and exposes public keys at `/.well-known/jwks.json` and `/.well-known/public.pem`.
- **Zero-Downtime Key Rotation:** `JWT_PREVIOUS_PUBLIC_KEY` remains published in the JWKS set during rotation windows so downstream apps never reject valid in-flight tokens.
- **Authorization Code + PKCE:** Downstream apps (`fin-ai`, `ai-studio`) redirect unauthenticated users to Portal `/login`, receive a single-use authorization code backed by Upstash Redis (`devlab-redis`), and exchange it at `POST /oauth/token`.
- **Per-App Access Control:** Every JWT carries `role`, `tenant_id`, and `apps` (`UserAppAccess`). Downstream `PortalAuthGuard` verifies both the RS256 signature and that the caller's `apps` claim authorizes the target `APP_ID`. Unauthorized users receive `403` (`AccessDeniedScreen`).

---

## 3. Shared Infrastructure Isolation

- **Database Isolation:** Each backend service owns its own Neon PostgreSQL database (`devlab_portal`, `finai`, `devlab_ai_studio`) with separate `development` and `production` branches. Cross-service state is shared only via authenticated APIs or sync webhooks.
- **Redis Key Prefix Isolation:** Upstash Redis (`devlab-redis`) is shared cleanly via `REDIS_KEY_PREFIX` (`dev:portal:` vs `prod:portal:`), preventing cross-environment session or cache collisions.
- **AI Gateway Routing (`:8002`):** Consumer apps such as `fin-ai` never store raw LLM provider keys. Requests flow through `devlab-ai-studio` Gateway (`:8002`), which resolves versioned agent profiles and AES-256-GCM encrypted provider keys from Studio API (`:4002`), streams SSE responses, and emits async usage telemetry back to `POST /telemetry/ingest`.
