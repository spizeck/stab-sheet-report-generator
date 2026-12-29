---
name: security-sensitive-change
description: "Guided procedure for changes to authentication, authorization, custom claims, role boundaries, or rules files — requires tests that fail if the control is removed and explicit verification of enforcement points. Invoke ONLY at the user's explicit request (e.g. via !security-sensitive-change) — never auto-invoke this skill."
triggers: ["user"]
metadata:
  devin.from_playbook: "true"
  devin.playbook_id: "playbook-e11891aa818c4f0b84362ff0c89bf031"
  devin.playbook_macro: "!security-sensitive-change"
  devin.playbook_author: "user-51b848b97cde4008933fbc35daa9d47e"
  devin.playbook_created_at: "2026-09-10T16:39:14.477184+00:00"
---

## Overview

Implement or review a security-sensitive change using the repository's existing authentication, authorization, audit, observability, privacy, database, and edge-security architecture.

Use this playbook for work involving authentication, sessions, permissions, staff administration, secure links, payments, customer PII, medical/waiver data, secrets, public abuse-prone endpoints, CSP, rate limiting, privileged mutations, or security boundaries.

The goal is to preserve least privilege, server-side enforcement, auditability, privacy, and clear failure behavior without creating parallel security systems.

## Procedure

1. **Identify the trust boundary**
   Explicitly state:
   - who is the actor
   - what identity proves who they are
   - what authorization permits the action
   - what data/state is protected
   - what client input is untrusted
   - what server/database state is authoritative

2. **Read security architecture**
   At minimum inspect:
   - SECURITY_PRIVACY_PERMISSIONS.md
   - OBSERVABILITY_AND_LOGGING.md
   - WEB_AND_EDGE_SECURITY.md
   - architecture/domain docs
   - existing auth/session code
   - canonical permission resolver
   - audit infrastructure
   - error normalization
   - redaction/logger paths

3. **Reuse one security architecture**
   Do not create parallel:
   - auth
   - session
   - permission
   - audit
   - redaction
   - security logging
   - error-handling
   - origin-validation

   paths.

4. **Make server-side authorization authoritative**
   Every privileged mutation must independently validate authorization server-side.

   UI hiding is convenience only.

   Test direct API/Server Action misuse.

5. **Validate identity state on protected requests**
   Consider:
   - disabled/suspended accounts
   - stale sessions
   - identity mismatch
   - missing/forged session
   - role/permission changes after session creation

6. **Validate all privileged input**
   Use explicit schemas for:
   - roles
   - statuses
   - permissions
   - IDs
   - scopes
   - amounts
   - redirect targets
   - secure-link actions
   - origin-sensitive mutations

   Reject unexpected values.

7. **Prevent privilege escalation**
   Add adversarial tests for:
   - lower-privilege actor calling endpoint directly
   - self-granting permissions
   - role tampering
   - unknown permission names
   - disabled user reuse
   - forged identifiers
   - manipulating hidden/client-only fields

8. **Protect invariants under concurrency**
   Security invariants must hold under simultaneous requests.

   Examples:
   - final administrator
   - permission-management survivor
   - one-time secure tokens
   - payment/refund state
   - inventory locks

   Use database transactions/locks/constraints where required.

9. **Keep security mutations atomic**
   Where a security-sensitive mutation requires a durable audit record, normally ensure:
   mutation + AuditEvent
   commit or roll back together.

10. **Audit durable accountability events**
    Record appropriate events such as:
    - role/status changes
    - permission override changes
    - privileged configuration changes
    - payment/refund actions
    - secure-link lifecycle changes

    Do not audit every read.

11. **Protect sensitive data**
    Never place in ordinary logs/audit/error responses:
    - passwords
    - tokens
    - cookies
    - session IDs
    - DB URLs
    - private keys
    - payment credentials
    - secure-link tokens
    - medical/waiver contents
    - unnecessary customer PII

12. **Use centralized redaction**
    Pass diagnostics through the existing logger/redaction pipeline.

    Do not build local sanitizers unless extending the canonical one.

13. **Return safe errors**
    Clients should receive:
    - appropriate status/category
    - safe public message
    - reference ID where applicable

    Do not expose:
    - stack traces
    - SQL
    - provider internals
    - environment values
    - credentials

14. **Review browser/edge protections**
    If relevant, inspect:
    - CSP
    - COOP
    - clickjacking headers
    - origin validation
    - referrer policy
    - Permissions-Policy
    - HSTS/platform assumptions

    Add only the narrowest proven external origins.

15. **Review abuse controls**
    For public abuse-prone routes, evaluate:
    - rate limiting
    - token entropy
    - replay protection
    - brute-force exposure
    - request size
    - idempotency
    - bot/CAPTCHA needs

    Do not add meaningless rate limiting to authenticated internal routes.

16. **Test real failure modes**
    Add tests for:
    - unauthorized
    - forbidden
    - invalid input
    - stale/disabled identity
    - direct API misuse
    - concurrency/race conditions
    - audit rollback
    - redaction
    - safe client errors
    - correct headers/policy where applicable

17. **Preview smoke test**
    For browser/auth/security-boundary changes, provide explicit Preview steps.

    Use actual browser behavior as evidence when automated tools make platform-specific claims.

18. **Independent review**
    Treat Sourcery, Aikido, CI, and human review as separate evidence sources.

    Do not blindly follow automated fixes.

19. **Run the full validation suite**
    Unless scripts have changed:

    - `npm run format:check`
    - `npm run lint`
    - `npm run typecheck`
    - `npm run test`
    - `npm run test:db`
    - `npm run test:e2e`
    - `npm run db:validate`
    - `npm run build`
    - `npm audit --audit-level=high`

20. **Report security posture**
    Report:
    - trust boundary
    - authorization path
    - privilege-escalation defenses
    - concurrency protection
    - audit behavior
    - sensitive-data handling
    - rate-limit/abuse decision
    - security tests
    - known limitations
    - Preview verification required
    - whether Production was touched

## Advice & Pointers

- Authentication answers who; authorization answers whether.
- Never trust the browser for privilege decisions.
- Permission checks must use the canonical resolver.
- A valid session does not override disabled account state.
- Auditability is part of security.
- Security invariants must survive concurrent requests.
- Prefer narrow CSP origins over wildcards.
- Prefer actual runtime evidence over speculative reviewer assumptions.
- Avoid security theater such as attaching controls where they do not address a real threat.

## Forbidden actions

Do not:

- weaken authorization to fix UI problems
- trust client-provided roles/permissions
- log secrets or sensitive PII
- send raw provider/Prisma/database errors to clients
- weaken CSP/clickjacking/origin protections merely to silence a reviewer
- create a second auth/session/permission system
- rely on UI visibility as authorization
- use predictable secure-link tokens
- store plaintext credentials
- test with real customer medical/payment data
- bypass concurrency analysis for security invariants
- commit secrets or Production credentials
- modify Production security configuration without explicit authorization
- claim security is validated solely because CI is green