---
name: owner-testing
description: Prepare and guide owner verification for business-visible changes — what the owner should test, how to present it, and what evidence to capture. Use when finishing a feature or fix that affects business-visible behavior, when the owner must validate business rules, or when a walkthrough or acceptance test is needed before merge or release.
---

# Owner testing

Agents cannot validate business intent. For changes that affect
business-visible behavior, the owner's verification is part of "done"
— the agent's job is to make that verification fast and unambiguous.

## When this applies

- New or changed business-visible behavior (booking flows, payroll
  rules, customer correspondence, pricing, permissions).
- Bug fixes whose correct behavior is a business judgment.
- Not for internal refactors, invisible infrastructure, or changes
  fully covered by automated acceptance tests the owner has already
  approved.

## What to prepare

In the PR or completion report, a concise verification walkthrough:

1. **What changed in business terms** — one or two sentences, no
   implementation jargon.
2. **Exactly what to try** — numbered steps: which page, which
   account/role, what data to enter, what to click.
3. **What should happen** — the expected outcome per step, including
   edge cases the change deliberately alters.
4. **What is intentionally different** — behavior changes the owner
   should expect, so they are not reported as bugs.
5. **Environment** — preview URL or local setup needed, and any
   test data prepared.

Keep it short enough to actually be followed — five steps that get run
beat twenty that don't.

## Rules

- Never claim business validation yourself. "I tested it" means
  automated tests and mechanical verification; business correctness is
  the owner's call.
- Distinguish verified facts from assumptions in the walkthrough —
  if a step depends on configuration you could not verify, say so.
- If the owner reports unexpected behavior, treat it as evidence about
  the change, not user error — reproduce it before explaining it.
- Capture the owner's decision when testing reveals a business-rule
  question: record the answer in the PR or an issue so the next worker
  does not have to guess.
