---
name: implement-issue
description: "Implement a GitHub issue end-to-end following the organization workflow — workspace isolation, branch ownership, verification, PR creation, review remediation, and completion reporting. Invoke ONLY at the user's explicit request — never auto-invoke this skill."
triggers: ["user"]
metadata:
  devin.from_playbook: "true"
  devin.playbook_id: "playbook-c48d253c10a643be868f3f172a78637d"
  devin.playbook_macro: "!implement-issue"
  devin.playbook_author: "user-51b848b97cde4008933fbc35daa9d47e"
  devin.playbook_created_at: "2026-09-10T16:30:56.683496+00:00"
---

## Overview

Implement a GitHub issue in the current repository using the existing project architecture, documentation, security model, testing standards, and development workflow.

This playbook is for production-quality feature work. The goal is not merely to make the requested feature work, but to implement it without introducing unnecessary technical debt, duplicate abstractions, security regressions, or undocumented architectural decisions.

The GitHub issue and repository documentation are authoritative. Do not guess business rules when the repository already defines them.

## Procedure

1. **Start from the current default branch**
   - Confirm the repository and target GitHub issue.
   - Identify the repository's actual default branch (`main` or `master`)
     on the verified target remote; fetch it and branch from its exact
     freshly fetched SHA.
   - Do not begin implementation from a stale feature branch.
   - Create a dedicated feature branch using a clear name based on the issue.

2. **Read the issue before coding**
   - Read the full GitHub issue, including acceptance criteria, comments, linked issues, and milestone context.
   - Identify explicit scope, non-goals, security implications, data-model implications, and required tests.
   - Do not silently expand the issue into adjacent roadmap work.

3. **Read the authoritative repository documentation**
   Review the documentation relevant to the issue before designing the solution.

   At minimum consider:
   - README.md
   - docs/ROADMAP.md
   - docs/ARCHITECTURE.md
   - docs/DATA_MODEL.md
   - docs/SECURITY_PRIVACY_PERMISSIONS.md
   - docs/TESTING_AND_RELEASES.md
   - docs/AI_DEVELOPMENT_RULES.md
   - docs/OBSERVABILITY_AND_LOGGING.md
   - docs/WEB_AND_EDGE_SECURITY.md
   - docs/BACKUP_AND_RECOVERY.md or equivalent recovery documentation
   - any issue-specific architecture documents

   Repository documentation overrides assumptions based on generic framework conventions.

4. **Inspect existing implementation patterns**
   Before creating new abstractions, inspect the existing code for:
   - authentication/session handling
   - authorization and permission resolution
   - audit infrastructure
   - logging and redaction
   - error normalization
   - Prisma/database access
   - transaction patterns
   - validation
   - API route conventions
   - UI patterns
   - test organization
   - environment handling

   Reuse existing architectural paths whenever appropriate.

5. **Plan the smallest coherent implementation**
   Before coding, determine:
   - domain changes
   - database/schema changes
   - service/domain boundaries
   - API or Server Action boundaries
   - authorization requirements
   - audit requirements
   - logging/privacy implications
   - tests needed
   - documentation changes

   Prefer the smallest design that satisfies the issue completely.

6. **Protect architectural invariants**
   If the issue changes data, permissions, money, inventory, security-sensitive state, or business-critical records:
   - identify relevant invariants explicitly
   - enforce them server-side
   - use database constraints where appropriate
   - consider concurrency and race conditions
   - use transactions when multiple writes must succeed or fail together

   UI validation is never the authoritative security or integrity boundary.

7. **Implement using existing foundations**
   Prefer:
   - one canonical validation/normalization path
   - one canonical permission resolver
   - one authentication architecture
   - one audit path
   - one logging/redaction path
   - one domain service boundary per concept where practical

   Avoid creating parallel implementations of behavior that already exists.

8. **Handle database changes safely**
   If Prisma/PostgreSQL changes are required:
   - create an additive, reviewable migration
   - do not use destructive shortcuts
   - verify indexes and constraints are intentional
   - avoid redundant indexes
   - test against a clean database
   - test against an already-migrated development database where practical
   - consider rollback/recovery implications
   - never apply migrations to Production unless explicitly authorized

9. **Handle sensitive data conservatively**
   Do not log or expose:
   - passwords
   - tokens
   - cookies
   - session values
   - private keys
   - database credentials
   - payment credentials
   - medical data
   - waiver/document contents
   - unnecessary customer PII

   Use synthetic data for development and tests.

10. **Add meaningful automated tests**
    Tests should cover the issue's actual failure modes, not just happy paths.

    Consider:
    - unit tests
    - database tests
    - integration tests
    - concurrency tests
    - security/authorization tests
    - UI/component tests
    - Playwright E2E tests

    For security-sensitive work, explicitly test direct API misuse and privilege escalation attempts.

11. **Perform an adversarial self-review**
    Before declaring the implementation complete, review the diff as if you were trying to break it.

    Ask:
    - Can authorization be bypassed?
    - Can client input alter privileged state unexpectedly?
    - Can concurrent requests violate an invariant?
    - Can a failed secondary write leave inconsistent state?
    - Can secrets or PII enter logs/audit/error responses?
    - Are HTTP methods and client/server contracts aligned?
    - Are there duplicate implementations?
    - Are indexes/constraints correct?
    - Are error paths tested?
    - Did scope creep enter the PR?

12. **Perform a technical-debt review**
    Explicitly identify:
    - duplicate normalization or validation logic
    - duplicate permission logic
    - unnecessary repository/service abstractions
    - unnecessary dependencies
    - speculative fields
    - duplicated role/status/enum definitions
    - one-off helpers likely to drift
    - generated or temporary files accidentally included
    - dead code
    - redundant indexes
    - documentation drift

    Prefer fixing small debt now when it is clearly caused by this issue.

13. **Update documentation**
    Update existing canonical documentation when architecture, data behavior, security behavior, operational procedure, or domain rules change.

    Avoid creating unnecessary new Markdown files.

14. **Run the full validation suite**
    Run the repository's own verification gate first: its AGENTS.md,
    CONTRIBUTING, or CI workflow names the authoritative checks — those
    win. Repository-mandated checks are the floor, not the ceiling: where the repository's own gate covers only part of the validation surface (e.g. CI runs security-rules tests but no lint or build), the applicable standard checks below still run for everything the repository gate does not cover. Where the repository does not define its own gate at all, the typical
    Node/Next.js suite is:

    - `npm run format:check`
    - `npm run lint`
    - `npm run typecheck`
    - `npm run test`
    - `npm run test:db`
    - `npm run test:e2e`
    - `npm run db:validate`
    - `npm run build`
    - `npm audit --audit-level=high`

    Before running any script, confirm it exists (`npm run` lists defined
    scripts; check `package.json`) — never report a script as run when it
    does not exist. In non-Node repositories use that stack's equivalent
    checks instead. Do not skip repository-mandated checks absent from the
    list above (e.g. rules tests, smoke tests, content validation).

    Do not describe tests as passing unless they were actually run.

15. **Review failures rather than bypassing them**
    If validation fails:
    - determine whether the failure is introduced by this branch or pre-existing
    - fix branch-caused failures
    - do not weaken tests, linting, security controls, or type checking merely to obtain a green result
    - clearly report any genuinely pre-existing blocker

16. **Commit and push**
    - Ensure the working tree contains no temporary files, secrets, local `.env` files, generated junk, or unrelated changes.
    - Commit with a clear message referencing the issue where appropriate.
    - Push the dedicated feature branch.

17. **Create or update the pull request**
    - Open a PR against the repository's default branch.
    - Link the issue using the repository's own convention. Where none is
      defined: `Closes #<issue number>` only when the PR fully satisfies
      the issue's acceptance criteria; `Refs #<issue number>` or
      `Part of #<issue number>` for partial work, with a note of what
      remains — a merged PR must never silently close an unfinished issue.
    - Include a concise architecture/implementation summary.
    - Include validation results.
    - Include known limitations and intentionally deferred work.
    - Do not merge the PR.

18. **Report completion**
    Provide:
    - branch
    - commit(s)
    - PR number and URL
    - files changed
    - architecture/design decisions
    - database/migration details if applicable
    - authorization/security behavior
    - audit behavior
    - tests added
    - full validation results
    - technical-debt review
    - known limitations
    - manual actions required from Chad
    - Preview smoke-test instructions where applicable
    - confirmation that Production was not modified unless explicitly authorized

## Advice & Pointers

- Prefer existing project patterns over introducing new frameworks.
- Keep business logic out of UI components where it belongs in domain/server code.
- Keep server-side authorization authoritative.
- Use PostgreSQL constraints and transactions for genuine data invariants.
- Consider concurrent requests whenever correctness depends on counting, availability, permissions, inventory, balances, or "last remaining" records.
- Prefer configuration and small explicit abstractions over generalized frameworks.
- Treat automated reviewer feedback as input, not authority. Fix valid findings, but do not weaken architecture or security simply to silence a reviewer.
- Keep the feature branch narrowly focused on the GitHub issue.
- If the issue exposes an architectural ambiguity, document the decision rather than burying it in implementation details.
- Preserve reusable foundation quality, but do not prematurely generalize Sea Saba-specific domain code for hypothetical future products.

## Forbidden actions

Do not:

- merge the PR
- push directly to `main`
- access, modify, migrate, restore, or reset Production databases unless explicitly instructed
- use real customer or guest data for tests
- commit `.env` files, credentials, secrets, tokens, or connection strings
- disable security controls to make a test pass
- bypass failing tests without understanding the cause
- use destructive Prisma/database commands as shortcuts
- introduce Booking, Reservation, payment, medical, waiver, or other adjacent domain functionality unless the issue explicitly requires it
- duplicate existing permission, authentication, logging, audit, validation, or normalization systems
- introduce dependencies without a clear need
- create generalized frameworks, repository layers, DI systems, event buses, or plugin systems for hypothetical future use
- silently change documented business rules
- assume UI visibility provides authorization
- assume a successful build proves runtime behavior
- claim a reviewer, CI check, migration, or smoke test ran when it did not