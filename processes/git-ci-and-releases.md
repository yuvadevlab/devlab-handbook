# Git Workflow, CI/CD & Release Processes

> **Back to Hub:** [Engineering Handbook](../README.md)

---

## 1. Branching & Pull Request Flow

- **Integration Branch (`dev`):** All feature, fix, and documentation branches target `dev` via Pull Request.
- **Production Branch (`main`):** Only `dev` (or automated `changeset-release/*` branches in `devlab-shared`) merges into `main`.
- **Branch Naming:** Use descriptive, scoped branch names:
  - `feat/<short-topic>`
  - `fix/<short-topic>`
  - `docs/<short-topic>`
  - `chore/<short-topic>`

---

## 2. Commit & Attribution Standards

- **Conventional Commits (`commitlint`):** All commits use `<type>(<scope>): <summary>` (for example, `docs(portal): add dual-lens feature specs` or `feat(auth): enforce PKCE verifier`).
- **Standard Attribution:** All author and committer metadata across all repositories uses `Yuva DevLab <yuva.devlab@gmail.com>`.
- **Strict Explicit-Consent Policy:** Automated AI agents may write, format, and test code locally, but must **never** commit, push, or open PRs without explicit user instruction.

---

## 3. Changesets (`devlab-shared`)

- Any PR modifying files under `devlab-shared/packages/*` triggers the `🏷️ Changesets` CI validation (`pnpm changeset status --since=origin/dev`).
- **Code/API changes:** Run `pnpm changeset` to declare `patch`, `minor`, or `major`.
- **Docs-only changes inside `packages/*`:** Run `pnpm changeset --empty` (adds a frontmatter-only `.changeset/*.md` file) so CI passes without bumping npm package versions.
