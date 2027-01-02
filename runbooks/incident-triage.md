# Production Incident & Recovery Runbook

> **Back to Hub:** [Engineering Handbook](../README.md) · [Ecosystem Topology](../architecture/ecosystem-topology.md)

Use this runbook to diagnose and recover high-impact failures across the deployed Yuva DevLab fleet.

---

## 1. `devlab-portal` — RS256 JWKS Rotation & Auth Failures

- **Symptom:** Downstream apps (`fin-ai`, `quant-ai`, `ai-studio`) return `401 Unauthorized` right after key rotation.
- **Root Cause:** Old in-flight JWTs were signed with the previous RSA keypair, or JWKS cache is stale.
- **Recovery:**
  1. Ensure `JWT_PREVIOUS_PUBLIC_KEY` in Cloud Run / GCP Secret Manager matches the prior public key so `GET /.well-known/jwks.json` serves both `kid`s.
  2. Verify `GET https://devlab-portal-api-293436328335.us-east1.run.app/.well-known/jwks.json` returns HTTP `200` with both keys.
  3. Confirm Redis connectivity (`us-east-1` Upstash) and `REDIS_KEY_PREFIX` (`staging:portal:` vs `prod:portal:`).

---

## 2. `devlab-portal` — Emergency App Kill-Switch (`MAINTENANCE`)

- **Symptom:** Need to immediately halt end-user access to a downstream app (`fin-ai`, `quant-ai`, or `ai-studio`).
- **Action:**
  1. Open Portal `/apps` → toggle the target app's Kill-Switch (`PATCH /api/v1/apps/:id/status`) to `MAINTENANCE`.
  2. Downstream apps polling `GET /api/v1/platform/apps/:appId/status` render their Maintenance screen immediately.

---

## 3. `fin-ai` — `403 AccessDeniedScreen` After Login

- **Symptom:** User logs into Portal successfully, redirects back to `fin-ai`, and sees `403 AccessDeniedScreen`.
- **Root Cause:** User lacks `fin-ai` in their Portal `UserAppAccess` list, or `APP_ID` mismatch.
- **Recovery:**
  1. In Portal `/team`, open **Edit Member Access** (`PATCH /api/v1/users/:id`) and enable `fin-ai`.
  2. Have the user click **Switch Account** / re-authenticate so Portal issues a fresh JWT containing `"fin-ai"` in `apps`.

---

## 4. `devlab-ai-studio` — Gateway (`:8002`) Timeouts or Provider Errors

- **Symptom:** FinAI AI Advisor or Studio `/playground` fails to stream SSE tokens.
- **Recovery:**
  1. Check Studio `/providers` to verify the upstream provider is active and its key is valid (encrypted via `ENCRYPTION_KEY`).
  2. Check Studio `/profiles` (`FallbackModelsField`) to ensure a secondary fallback model is configured and published.
  3. Inspect `/telemetry` for upstream latency spikes or error status codes.
