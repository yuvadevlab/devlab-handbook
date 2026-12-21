# TypeScript, Package Isolation & API Standards

> **Back to Hub:** [Engineering Handbook](../README.md)

These invariants apply across all TypeScript/Node.js/NestJS/Next.js repositories in the Yuva DevLab ecosystem.

---

## 1. Modularity & File Size Limits

- **Strict 250-Line Ceiling:** In `devlab-shared` (and strongly enforced across feature modules), every source file (`.ts`, `.tsx`, `.js`, `.css`) must stay **under 250 lines**. Decompose early at ~200 lines into focused helpers, hooks, and subcomponents.
- **100% JSDoc Coverage on Exports:** Every exported function, class, interface, enum, and constant in shared packages must include concise JSDoc documentation.
- **Acyclic Dependency Graph:** Workspace packages must form a strict DAG—zero circular imports.

---

## 2. Enums Over Raw String Literal Unions

- **Rule:** Never declare domain/state types as raw string literal unions (e.g., `type Status = "ACTIVE" | "INACTIVE"`).
- **Pattern:** Declare TypeScript `enum`s or `as const` dictionaries with mapped types so refactoring an underlying wire value requires updating a single definition.

---

## 3. Query Params, Route Paths & URL Keys Centralization

- **Rule:** Raw query parameter strings (`"?redirect="`, `searchParams.get("token")`), hardcoded route paths, HTTP header names, and storage keys are prohibited in feature logic.
- **Pattern:** Centralize all keys in dedicated constants/enums (e.g., `AuthQueryParamKey.REDIRECT`, `StudioApiRoute.PROFILES`) and construct URLs using `URLSearchParams` or typed builders.

---

## 4. Shared Package Environment Isolation

- **Rule:** Published `@yuva-devlab/*` packages in `devlab-shared` must **never** read `process.env` directly.
- **Pattern:** Consumer apps pass URLs, `appId`, credentials, and endpoints explicitly via props or configuration objects; package-level defaults live in dedicated `*.constants.ts` files.

---

## 5. Dual Health-Check Pattern (Shallow vs. Deep)

- **Routes:** Expose both `/health` and `/api/v1/health` (excluded from global API prefix and kill-switch middleware).
- **Shallow (Default):** Perform zero database or downstream network calls (`checks.*: "skipped"`) to keep idle and container costs minimal.
- **Deep (`?deep=true`):** Actively probe downstream dependencies (database, internal compute services) and return `status: "degraded"` when any dependency is unreachable.

---

## 6. Clean, Non-Obvious Comments

- **Explain *Why*, Not *What*:** Write comments only for non-obvious invariants, edge cases, or external constraints. Avoid narrating architecture rules, folder roles, or self-evident code.
- **Concise Contracts:** Rely on clear naming and concise JSDoc on public exports where it adds contract value.
