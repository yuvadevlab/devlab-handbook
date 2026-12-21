# Git Workflow, CI/CD & Release Processes

> **Back to Hub:** [Engineering Handbook](../README.md)

---

## 1. Trunk-Based Branching & Deployment Flow

- **Single Long-Lived Branch (`main`):** All feature, fix, docs, and chore branches branch from `main` and merge back to `main` via Pull Request.
- **Automated Staging → Gated Production ("Build Once, Promote Everywhere"):**
  1. Merging to `main` automatically deploys to **`staging`** (`*-staging` Cloud Run + `*-staging-yuvadevlab.vercel.app`) and runs `/api/v1/health` smoke checks.
  2. **`promote-prod`** (`environment: production`) pauses for 1-click reviewer approval, then promotes the verified build to **`prod`**.
- **Branch Naming:** Use descriptive, scoped branch names:
  - `feat/<short-topic>`
  - `fix/<short-topic>`
  - `docs/<short-topic>`
  - `chore/<short-topic>`

---

## 2. Secrets & Environment Management (Infisical)

- **Single Source of Truth:** Manage `dev` (local), `staging` (hosted staging), and `prod` (hosted prod) configs in **Infisical Cloud (US Region)** using `/api`, `/gateway`, and `/web` folders.
- **Local Development:** Run apps via `infisical run --env=dev --path=/api -- ...` (zero plaintext `.env` files on disk).

---

## 3. Commit & Attribution Standards

- **Conventional Commits (`commitlint`):** All commits use `<type>(<scope>): <summary>` (for example, `docs(portal): add dual-lens feature specs` or `feat(auth): enforce PKCE verifier`).
- **Standard Attribution:** All author and committer metadata across all repositories uses `Yuva DevLab <yuva.devlab@gmail.com>`. Do not add `@author` tags in source code file headers; keep attribution in git commit metadata, `package.json`, licenses, and top-level docs.
- **Strict Explicit-Consent Policy:** Automated AI agents may write, format, and test code locally, but must **never** commit, push, or open PRs without explicit user instruction.

---

## 4. Changesets (`devlab-shared`)

- Any PR modifying files under `devlab-shared/packages/*` triggers the `🏷️ Changesets` CI validation (`pnpm changeset status --since=origin/main`).
- **Code/API changes:** Run `pnpm changeset` to declare `patch`, `minor`, or `major`.
- **Docs-only changes inside `packages/*`:** Run `pnpm changeset --empty` (adds a frontmatter-only `.changeset/*.md` file) so CI passes without bumping npm package versions.
