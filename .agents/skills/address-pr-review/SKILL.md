---
name: address-pr-review
description: "Triage and address automated PR review findings systematically — classify correctness/security/maintainability findings, fix real defects, decline speculative ones with reasons, and avoid scope expansion. Invoke ONLY at the user's explicit request (e.g. via !address-pr-review) — never auto-invoke this skill."
triggers: ["user"]
metadata:
  devin.from_playbook: "true"
  devin.playbook_id: "playbook-912250452dc54b74be998cb5a71f8260"
  devin.playbook_macro: "!address-pr-review"
  devin.playbook_author: "user-51b848b97cde4008933fbc35daa9d47e"
  devin.playbook_created_at: "2026-09-10T16:32:13.556605+00:00"
---

## Overview

Address review findings on an existing pull request without introducing regressions, unnecessary redesign, or technical debt.

This playbook is for responding to automated and human code-review feedback after a feature implementation already exists.

The goal is not to make reviewers quiet. The goal is to determine which findings are valid, fix the underlying problem correctly, add regression coverage, preserve existing architecture, and leave the PR genuinely safer and more maintainable.

## Procedure

1. **Identify the pull request and current head**
   - Confirm repository, PR number, branch, and latest commit.
   - Fetch the latest branch state.
   - Do not work from stale review comments or an outdated local branch.

2. **Read all current review feedback**
   Review:
   - inline PR review threads
   - Sourcery findings
   - Aikido PR findings if present
   - human comments
   - CI failures
   - prior review resolutions
   - issue acceptance criteria

   Distinguish current findings from outdated/resolved comments.

3. **Classify each finding**
   For every finding, classify it as:

   - valid blocker
   - valid improvement
   - documentation drift
   - test gap
   - architectural concern
   - false positive
   - already resolved/outdated

   Do not modify code before understanding the actual failure mode.

4. **Verify the claim in code**
   For valid-looking findings:
   - inspect the relevant implementation
   - trace related callers and state changes
   - check existing tests
   - confirm whether the finding is actually reachable
   - identify the underlying invariant or architectural principle involved

   Do not blindly apply reviewer-provided suggested patches.

5. **Prefer root-cause fixes**
   Fix the actual problem rather than the exact symptom described by the reviewer.

   Examples:
   - unify duplicated invariants rather than adding another partial check
   - correct a canonical helper rather than patching multiple callers
   - fix a client/server contract mismatch explicitly
   - preserve transaction atomicity rather than compensating afterward
   - tighten policy documentation rather than changing correct code to match stale docs

6. **Preserve architecture**
   Reuse existing:
   - authentication
   - authorization
   - permission resolution
   - transactions
   - audit infrastructure
   - logging/redaction
   - error handling
   - validation
   - domain services
   - test structure

   Do not create a second implementation path to satisfy a reviewer.

7. **Do not weaken security to silence a tool**
   Automated reviewers may misunderstand runtime/platform behavior.

   Before weakening:
   - CSP
   - authorization
   - clickjacking protection
   - origin validation
   - session checks
   - database constraints
   - concurrency controls
   - redaction
   - rate limits

   confirm there is a real functional failure.

   Prefer evidence from:
   - tests
   - platform documentation
   - Preview smoke testing
   - browser/network behavior
   - database concurrency tests

8. **Add regression tests**
   Every meaningful bug fix should add or strengthen a test that would have caught the issue.

   Test the actual failure mode, not merely the helper in isolation.

   Examples:
   - client sends correct HTTP method
   - concurrent mutations preserve invariant
   - malformed cookie format still authenticates correctly
   - failed audit write rolls back business mutation
   - secret does not reach logs
   - denied permission cannot be bypassed through direct API call

9. **Review neighboring code**
   When fixing one issue, inspect closely related paths for the same defect pattern.

   Avoid narrow fixes that leave equivalent bugs elsewhere.

10. **Avoid scope creep**
    Do not use review cleanup as an excuse to redesign unrelated systems.

    If a reviewer exposes a larger architectural issue that should be handled separately:
    - document it
    - create/follow up with an issue if appropriate
    - fix only what is necessary for the current PR unless correctness requires broader work

11. **Perform a technical-debt check**
    After fixes, verify:
    - no duplicate helper was introduced
    - no parallel validation path was created
    - no dead code remains
    - no unnecessary dependency was added
    - no temporary debugging code remains
    - no redundant indexes/constraints were added
    - docs remain aligned with code
    - public API surface did not grow unnecessarily

12. **Run focused tests first**
    Run tests directly related to the changed finding before the full suite.

    This makes failures easier to diagnose.

13. **Run the full validation suite**
    Unless repository scripts have changed, run:

    - `npm run format:check`
    - `npm run lint`
    - `npm run typecheck`
    - `npm run test`
    - `npm run test:db`
    - `npm run test:e2e`
    - `npm run db:validate`
    - `npm run build`
    - `npm audit --audit-level=high`

14. **Handle CI failures honestly**
    If CI fails:
    - identify whether this branch caused it
    - fix branch-caused failures
    - do not hide or skip failures
    - do not describe the PR as green until the current head is green

15. **Push to the existing PR branch**
    - do not create a new feature branch unless explicitly instructed
    - do not open a duplicate PR
    - commit with a concise review-fix message
    - push the existing branch

16. **Respond to review threads**
    If GitHub tooling is available:
    - reply briefly to each valid finding
    - explain the root-cause fix
    - mention regression coverage
    - resolve the thread when appropriate

    For false positives:
    - explain why the current behavior is intentional
    - cite tests/runtime evidence where useful
    - do not change correct code solely to satisfy the reviewer

17. **Do not repeatedly trigger automated re-review**
    Batch related review fixes first.

    Request a fresh automated review when the PR is believed to be close to merge-ready, unless a critical security fix warrants another immediate pass.

18. **Report completion**
    Provide:
    - PR number
    - branch
    - latest commit
    - each finding and its resolution
    - tests added
    - full validation results
    - remaining unresolved threads
    - any finding deliberately rejected and why
    - technical-debt impact
    - whether Preview re-testing is required
    - confirmation that the PR was not merged

## Advice & Pointers

- Reviewer suggestions are examples, not mandatory implementations.
- Correctness matters more than satisfying automated scoring.
- Prefer one coherent fix over several local exceptions.
- Treat authorization, permissions, money, inventory, audit, and persistence findings as high risk.
- Consider concurrency whenever multiple users can change shared state.
- If a finding reveals a reusable architectural weakness, fix the canonical layer where practical.
- If actual Preview behavior contradicts a reviewer assumption, preserve the secure working behavior and document the evidence.

## Forbidden actions

Do not:

- merge the PR
- push directly to `main`
- dismiss valid security findings without investigation
- blindly copy reviewer-suggested code
- weaken security controls without demonstrated need
- remove or weaken tests merely to make CI pass
- create duplicate abstractions
- introduce unrelated refactors
- access Production data or databases unless explicitly authorized
- commit secrets, `.env` files, credentials, temporary files, or debug output
- claim Sourcery, Aikido, CI, or Preview re-review succeeded unless it actually ran
- resolve a review thread before the underlying issue is fixed or deliberately documented as rejected