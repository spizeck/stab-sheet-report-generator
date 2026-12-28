---
name: engineering-standards
description: Organizational engineering doctrine for our Next.js/React/TypeScript applications — architecture layering, server-side authorization, environment isolation, context discovery, bug verification, check failure recovery, observability, deployment validation, and scope discipline. Use when making architectural decisions, adding features that touch auth/data/env layers, fixing bugs, recovering from failed checks, changing CI/CD or deployment config, or preparing a release. For narrow fixes, use only the relevant guidance.
---

# Engineering standards

Shared engineering doctrine for the applications in this ecosystem.
**The repository's own AGENTS.md, architecture docs, ADRs, and existing
implementation always take precedence.** Where this skill and the repo
disagree, follow the repo and report the discrepancy.

## Understand before changing

- **Code beats documentation.** When docs and implementation disagree,
  trust the code and report the discrepancy rather than propagating it.
- Before a meaningful change, establish: what business requirement is
  being addressed; what functionality already exists; which service or
  module owns the relevant logic; which existing rules and tests must
  be preserved; whether another worker is modifying the same area; and
  what the smallest reliable change is. The repository's entry point
  (AGENTS.md) and capability map are the starting points — read them
  before exploring code broadly.
- Before adding a utility, abstraction, or dependency, search the
  relevant part of the repo and, when applicable, App Foundations
  modules for an existing owner or helper. Prefer reuse or a small
  extension over a parallel implementation.
- Scale the investigation to the risk: a styling fix does not need an
  architecture review; a payment, pricing, authorization, or payroll
  change requires understanding the authoritative business subsystem
  first.
- Do not invent business or product content; it comes from the owner
  or the existing implementation. Do not treat inferred behavior as an
  approved business rule.

## Stack baseline

- **Next.js (App Router) + React + TypeScript strict mode.** Prefer
  Server Components and static rendering; client components only where
  interactivity requires them.
- **Node.js 24 LTS, npm, one lockfile, `.nvmrc`.** `npm ci` for
  reproducible installs. Preserve legitimate separate lockfiles for
  independently deployable units (e.g. Firebase Functions).
- **No new frameworks, state libraries, or parallel abstractions** —
  reuse the repo's existing auth, validation, logging, data-access,
  and email boundaries.

## Layering

- **UI (components/routes) → domain logic (`lib/` or equivalent) →
  persistence (Prisma/Firestore).** Routes and components orchestrate;
  they do not carry business rules.
- One canonical data-access path per store. Do not create a second
  Prisma client, a second Firebase app, or ad-hoc fetchers beside the
  established abstraction.
- Shared logic used by both client and server must not transitively
  import server-only or client-only SDKs (e.g. no `firebase-admin` in a
  module a client component can reach).

## AuthN/AuthZ

- **Authorization is enforced server-side, always.** Hiding a control
  in the UI is not authorization. Every privileged API action
  re-verifies the actor — whatever the repo's enforcement module
  already does.
- Custom claims, role boundaries, invitation/bootstrap lifecycle, and
  rules files (`firestore.rules`, `storage.rules`) are
  security-sensitive: changes require tests that fail if the control
  is removed.
- Tenant or entity scoping is a server-enforced filter on every query
  — never a client-supplied parameter trusted as-is.

## Data

- Do not add a second database/ORM to a repo that already has one.
- Model invariants that must survive bugs, concurrency, and future
  code paths as **database constraints**, not application checks.
- Expand/contract migrations only (see the `database-safety` skill).

## Environment configuration and secrets

- Local → preview → production are **separate resources**: separate
  databases/branches, separate credentials, separate provider accounts
  where they exist. Preview must never hold production credentials or
  production data.
- **Validated, lazy, per-concern env parsing** — nothing reads
  `process.env` at module load; `next build` evaluates no service
  clients (CI runs with zero secrets and must keep working that way).
- `NEXT_PUBLIC_*` is public by design; everything without the prefix
  is a secret. Never commit secrets; never add dummy or real values to
  make CI pass. A leak means rotation — report it immediately.
- Test-mode-only deployments reject live-mode keys at startup where
  the boundary exists (e.g. `sk_live_*` refused).

## CI gates and verification

- The core pipeline on every PR and push to main: **`npm ci` →
  lint → typecheck → tests → production build**. Browser smoke tests
  run against the built output (`next start`), never `next dev`.
- Workflow hygiene: least-privilege permissions, checkouts with
  `persist-credentials: false`, actions pinned to full commit SHAs,
  concurrency cancellation on superseded runs.
- Separately deployable units are separate jobs with their own
  lockfiles.
- Tests proportional to risk: unit tests for logic, integration tests
  against real-but-disposable infrastructure (Docker Postgres,
  Firebase emulators), thin browser smoke tests. Never weaken, skip,
  or delete a failing test to make a change pass — a red test is
  information.
- For bug fixes, where practical, reproduce the bug and observe the
  regression test or check fail before fixing it. Run the same check
  afterward and verify it passes.
- If a build, typecheck, or test fails, capture the first actionable
  error and baseline before editing. Isolate the cause, make the
  smallest fix that addresses it, and rerun the failing check. Stop
  and escalate if repair requires a design decision.
- Run the repo's own check gate before reporting completion — the same
  commands CI enforces — and report exact results, not expectations.

## Observability

- Structured single-line logs with explicit `level` and `outcome`.
  Expected authorization denials are not failures.
- **Safe-by-construction logging**: forbidden-field lists plus
  value-level redaction; errors summarized to name/code — raw messages
  and stacks routinely carry sensitive data.
- One funnel for unexpected failures (e.g. `onRequestError` → Sentry);
  nothing in the funnel may throw. Sentry optional and off without a
  DSN, lazy init, restrictive data collection.
- Durable **audit logs are domain code**, separate from operational
  logs.

## Deployment validation

- Pre-deploy: the full check gate is green on the exact commit being
  shipped; migrations planned per `database-safety`; env changes
  staged before code depends on them.
- Post-deploy validation is part of "done": dependency-free liveness,
  deployment-time database readiness where applicable, a real render of
  the changed surface, Sentry quiet. Do not turn validation into recurring
  database monitoring or keep-alive traffic.
- Rollback is a documented path, not improvisation — state it for
  risky changes before shipping.
- **Never deploy, modify production infrastructure, rotate
  credentials, run migrations, or change production configuration
  autonomously** — these require explicit human authorization.

## Scope discipline

- **Use the simplest supported implementation that meets the actual
  requirement.** Prefer native provider capabilities over custom
  infrastructure; new custom infrastructure must justify — in the PR —
  why the platform capability is insufficient. "It already exists" is
  not justification.
- One issue per branch/PR; minimal diffs; no drive-by refactors,
  unrelated dependency upgrades, formatting churn, or `npm audit fix`
  sweeps.
- Prefer extraction from proven production implementations over
  invented boilerplate.
- Document discovered technical debt as issues or in the PR report —
  do not silently expand scope to fix it.
- Escalate decisions that constrain future work (vendor commitments,
  architecture, scope) instead of guessing — present options, then
  continue unblocked work.
