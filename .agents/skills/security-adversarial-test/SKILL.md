---
name: security-adversarial-test
description: "Repeatable adversarial security review of the current repository's implementation against an explicitly authorized non-production target — authorization boundaries, session behavior, input handling, concurrency abuse, and evidence-based findings. Invoke ONLY at the user's explicit request — never auto-invoke this skill."
triggers: ["user"]
---

# Security adversarial test

Perform a repeatable adversarial security review of the current
repository's implementation against an explicitly authorized
non-production target.

The objective is to discover reproducible security, authorization,
session, business-logic, concurrency, data-exposure, and API-security
defects before external pentesting or production launch.

This is NOT permission to test production or any system outside the
explicitly authorized target.

## Required from the user

Before active testing, obtain or confirm:

- authorized non-production target URL
- confirmation the target database is non-production
- synthetic test credentials/accounts for relevant roles
- explicit authorization to perform active adversarial testing against
  that target
- any route or integration exclusions

If these are not available, perform source/documentation review only
and report what remains blocked.

## Procedure

1. Read the repository's security documentation first — its entry
   point (AGENTS.md) names it. Typically this covers architecture and
   trust boundaries, authentication and authorization, data and
   third-party inventory, attack surface, security controls and
   testing, known/deferred risks, and pentest scope. Where the repo
   has no such documentation, derive the trust boundaries from the
   source and say so in the report.
2. Inspect the current source code for the routes and controls under
   test.
3. Confirm the target deployment is non-production, the target
   database is non-production, and only synthetic test accounts and
   data will be used.
4. STOP immediately if any of the following are true:
   - the hostname is a production domain
   - the database is production
   - the environment identity cannot be verified
   - real customer/guest/payment/medical data is encountered
   - testing would require leaving the explicitly authorized target
5. Establish the test identities available for the session from the
   repository's actual role model (e.g. admin, manager, staff,
   disabled or suspended accounts, permission-override users where
   available).
6. Inventory the currently implemented attack surface from the
   repository and compare it against the documented attack surface.
   Report documentation drift before proceeding if a security-sensitive
   route is missing from the inventory.
7. Test unauthenticated access to protected routes.
8. Test horizontal authorization boundaries (same role, other users'
   objects).
9. Test vertical authorization boundaries: call APIs directly as
   lower-privilege roles attempting higher-privilege operations —
   never rely on UI visibility as evidence of enforcement.
10. Test permission allow/deny override semantics and verify deny wins.
11. Test disabled/suspended-account enforcement.
12. Test session behavior: missing, malformed, or expired/invalid
    credentials; logout; session reuse after logout; account
    disablement while a session exists.
13. Test trusted-origin/CSRF controls on every mutation route, with
    unexpected or malicious Origin and Referer values.
14. Test redirect parameters for open-redirect bypasses.
15. Test route IDs and identifiers with malformed values, wrong types,
    missing values, and valid but unauthorized IDs.
16. Test JSON inputs for missing or unexpected fields, mass assignment,
    type confusion (nested objects or arrays where scalars are
    expected), oversized strings, nulls, empty strings, duplicates,
    and invalid enum values.
17. Verify clients cannot modify fields that are intentionally
    immutable or server-controlled.
18. Test HTTP method handling: unsupported methods, method
    substitution, mutation through GET, missing/incorrect content
    type.
19. Test business lifecycle abuse in the domain's state machines:
    invalid or terminal-state transitions, missing required
    transition metadata, repeated operations, and concurrent competing
    transitions. Derive the valid transitions from the code, not from
    assumptions.
20. Verify concurrent mutations cannot overwrite a committed
    transition, produce two successful incompatible transitions, or
    corrupt audit history — including audit events for losing
    operations.
21. Test configuration abuse: duplicate identifiers, invalid
    references, empty or duplicate collections, immutable-field
    manipulation, inactive-entity behavior, and simultaneous
    conflicting updates. Verify single-current-version invariants and
    correct audit history under concurrency where the domain has
    versioned configuration.
22. Test error handling across malformed input, missing objects,
    unauthorized access, conflict paths, and database constraint
    errors where safely reproducible. Confirm client responses never
    expose stack traces, SQL or ORM internals, environment variables,
    database URLs, tokens, cookies, credentials, or private keys.
23. Review logs generated during tests: confirm they do not contain
    session cookies, auth tokens, authorization headers, passwords,
    database URLs, secure-link tokens, payment secrets, or private
    keys, and that operational logging matches the documented
    security/privacy policy.
24. Test response security headers on representative routes: CSP,
    frame-ancestors, X-Frame-Options, Referrer-Policy,
    Permissions-Policy, COOP, and HSTS where platform-provided.
    Identify broad CSP origins or wildcards exceeding the required
    runtime surface. Test basic clickjacking resistance and CORS
    behavior where applicable.
25. Test for exposed development/debug/admin endpoints and for secrets
    or sensitive configuration in client bundles and HTTP responses.
26. Review raw SQL usage and confirm all user-derived values are
    parameterized. Review ORM mutation/query boundaries for unsafe
    object pass-through or mass assignment.
27. Review the rate-limiting posture. Do not report absence of rate
    limiting on authenticated internal endpoints as a defect merely
    because a reusable limiter exists; do report missing abuse
    protection when a public or high-risk endpoint materially requires
    it.
28. Review concurrency-sensitive code for read-check-write races.
29. Compare actual behavior against documented business/domain
    invariants rather than only generic web-security rules.
30. For every suspected finding, reproduce it at least twice where
    safe. Reject speculative findings that cannot be reproduced or
    supported by code/data-flow evidence.
31. Classify each confirmed finding: Critical, High, Medium, Low,
    Informational. For each, record title, affected route/component,
    prerequisite role/account, exact reproduction steps, expected and
    actual behavior, impact, evidence, recommended remediation, and a
    suggested regression test.
32. Distinguish confirmed vulnerability, hardening recommendation,
    documentation drift, accepted/deferred risk, and false positive.
33. Check existing GitHub issues before creating new ones. Before
    filing any vulnerability detail, confirm the repository is private
    and the user authorizes disclosure of finding details there —
    vulnerability reports can enable exploitation if visible beyond
    the trusted audience. When in doubt, deliver findings only in the
    session report and let the user decide where to file them. Create
    a focused issue per new reproducible vulnerability — never combine
    unrelated findings into one issue.
34. Do not make production changes automatically. Do not merge
    remediation PRs.
35. Deliver a final report with: target tested, environment
    verification, accounts/roles tested, routes tested, tests
    attempted, confirmed findings by severity, false positives
    rejected, documentation drift, known/deferred risks encountered,
    issues created, areas not testable and why, and a recommendation
    on whether the current security gate is acceptable.

## Specifications

- No production system is tested. No real customer data is used.
- No destructive test escapes the non-production environment.
- Every reported vulnerability has reproducible evidence.
- UI restrictions are never treated as authorization controls;
  server/API behavior is tested directly.
- Concurrency-sensitive business logic receives explicit adversarial
  testing.
- Findings distinguish defects from known/deferred controls.
- No vulnerability is reported solely because a scanner pattern
  matched. No remediation is merged automatically.

## Advice

- Prefer direct HTTP/API testing over clicking through the UI when
  evaluating authorization.
- Verify behavior against the running non-production deployment where
  possible, not only source code.
- Look for combinations of individually valid actions that produce
  invalid business state; pay attention to stale-read, lost-update,
  and audit-history races.
- Challenge role/permission boundaries with valid lower-privilege
  sessions. Use synthetic objects created specifically for testing.
- Be skeptical of tool-generated injection findings when inputs are
  strongly typed or parameterized — but verify the full data path
  before dismissing them.
- Do not weaken security controls merely to make a test pass.
- Preserve evidence sufficient for another engineer to reproduce the
  finding.

## Forbidden actions

- Do not test production or use production database credentials.
- Do not access real customer, guest, payment, medical, waiver, or
  staff-private data beyond explicitly synthetic test identities.
- Do not perform denial-of-service or resource-exhaustion testing.
- Do not brute-force accounts or attack third-party providers
  (identity, database, hosting, or otherwise).
- Do not scan or interact with hosts outside the explicitly authorized
  target.
- Do not send phishing, email, SMS, or other external communications.
- Do not alter provider firewall/WAF/security settings, rotate or
  delete credentials, or delete databases or migrations.
- Do not merge PRs or deploy to production.
- Do not suppress or hide failed tests or manufacture evidence.
