# Project
Yarn workspaces monorepo: `apps/webapp` (React + Vite), `apps/backend` (Node: the business logic, with HTTP as one delivery layer), `packages/shared` (the API contract, types and Zod schemas used by both).
Each bounded context has a glossary in `docs/domain/<context>.md`. Use its terms exactly in code, tests, and UI copy.
Setup, stack, and how to run everything: `README.md`.

# Commands
- Install: `yarn install` (root only, never inside an app)
- Start locally: `yarn workspace backend dev` and `yarn workspace webapp dev` (Postgres from `docker-compose.integration.yml`; `yarn workspace backend migrate`, then `seed:dev` for sample data)
- Databases: local development uses `app_dev`, the tests use `app_test`. Never point a test, a seed, or a migration run by a test at `app_dev`.
- Tests for one app: `yarn workspace webapp test` / `yarn workspace backend test`
- Single test file: `yarn workspace <app> vitest run <path>`
- Integration tests (need Docker): `yarn workspace backend test:integration`
- Browser tests: `yarn workspace webapp test:ui` (stubbed) and `test:e2e` (full stack; needs Docker and both apps)
- Typecheck: `yarn workspace <app> typecheck`
- The Stop hook runs only `typecheck` and `test`. Run the integration and browser suites yourself after changing infrastructure, the contract, or a journey.
- Linting runs automatically after every edit, and over every changed file before a turn ends (hooks). Fix what it reports; never add eslint-disable comments.

# Workflow
- IMPORTANT: Test-driven. No production code without a failing test first. Follow the `test-driven-development` skill.
- Never weaken or delete an existing test to get green. If a requirement changed, say so explicitly first.
- In unit tests, replace only what crosses a boundary: repositories, other contexts, external services, the network, and the clock and ID generator. Domain objects and the code under test are always real. Details: the `test-driven-development` skill.
- New feature, domain concept, or frontend capability: before any code, ask the user to run `/grill-me <the requirement>`, then `/implement <brief>`; only the user can start these two. `/grill-me` gathers the requirements, with no design, into a brief in `docs/requirements/`. Then `/implement <brief>` designs it (context map, domain document, contract, test list, through the `domain-driven-design` and `frontend-domain-modeling` skills), stops once for your review, then builds and commits it.
- Check library and framework APIs against current docs with the Context7 MCP tools (`resolve-library-id`, then `query-docs`) instead of relying on memory; versions change APIs and defaults.

# Definition of done
- A turn is done when lint, typecheck, and unit tests pass. The Stop hook enforces that much and nothing more.
- A task is done when every test-list item for it passes, plus the suite that matches what changed:
  - backend `infrastructure/` (repositories, adapters): `yarn workspace backend test:integration`
  - a frontend journey or the app shell: `yarn workspace webapp test:ui`
  - the contract, or anything spanning both apps: `yarn workspace webapp test:e2e`, the full-stack journey. A full-stack change is not done until it passes.
  - anything else (a domain rule, a use case, a component or `model/` function inside an existing journey): the app's unit tests (`yarn workspace <app> test`) are enough, provided the contract and the journey are unchanged.
- Say which suites you ran and which you didn't. Never describe a suite you skipped as passing.
- The `requirements-verifier` has traced every rule, example, edge case, and journey step in the brief to a passing test, and anything out of scope is not built.
- The `code-reviewer` has run after it, and every finding is fixed or declined with a reason.
- `docs/domain/<context>.md`, `docs/domain/context-map.md`, and the contract match the code, and nothing is left TODO, skipped, or `.only`.

# Architecture
- The backend owns the business rules and is the source of truth; HTTP is one delivery layer. The frontend never re-implements a domain invariant.
- Every endpoint is declared once in `packages/shared` as a contract (method, path, request/response/error schemas, and each error's HTTP status); both apps bind to it, and neither declares a URL or shape of its own.
- A contract change updates both apps in the same change.
- `packages/shared` must not use Node-only or browser-only APIs.
- Every tsconfig extends `tsconfig.base.json`. Never loosen its strict flags in a workspace; fix the code instead.
