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
