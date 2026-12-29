---
name: pr-workflow
description: Our pull-request workflow — issue to branch to implementation to tests to PR to automated review (CI + CodeRabbit) to remediation to approval to merge — including mandatory git remote synchronization and parallel-worker resource ownership. Use when starting issue work, preparing a PR, addressing review findings, working concurrently with other agents, or reporting completion. Repository-specific branching, routing, and merge policies always take precedence.
---

# PR workflow

The standard lifecycle for code changes in this ecosystem.
**Repo-specific rules win**: the repository's CONTRIBUTING.md,
AGENTS.md, PR template, branch protection, and merge policy override
anything here.

## Lifecycle

issue → branch → implement → verify → PR → automated review →
remediate → human approval → merge (by the authorized person, not the
agent).

## Before branching

- Read the issue and its acceptance criteria. If scope is ambiguous or
  the issue constrains future work, surface options rather than
  guessing.
- **Synchronize remote state before branching or making claims about
  it.** Inspect `pwd` and `git rev-parse --show-toplevel`; run
  `git status --short --branch`; verify the remote identity without printing
  credentials, for example
  `git remote get-url origin | sed -E 's#(https?://)[^/@]+@#\1<redacted>@#'`;
  run `git fetch origin --prune`; inspect `git branch -vv`; resolve the
  repository's actual default branch with `git remote show origin`
  (sed-redact it as above — it queries the remote live; do not trust the
  local `origin/HEAD` symref, which survives default-branch renames and can
  silently name the old branch; repositories in this organization use both
  `main` and `master`); then compare
  `git rev-parse HEAD` with `git rev-parse origin/<default-branch>`. First confirm
  `origin` is the assignment's target repository/PR target; if it is a
  fork, mirror, or ambiguous remote, do not use it as the base — use an
  explicitly designated target remote or stop. Record a sanitized
  repository identity (never a credential-bearing URL), branch/upstream,
  `HEAD`, fetched target default branch, and exact base SHA.
- **Branch from the exact freshly fetched default-branch SHA**, not local
  `main`/`master`, an old checkout, or a second resolution of a moving ref. If an
  unmerged PR is a necessary base, document the dependency, its head SHA,
  and the explicit approval for a stacked branch.
- When someone claims a fix exists elsewhere, fetch first and verify
  ancestry plus GitHub PR state. `git branch -a --contains` only covers
  refs already fetched locally; it is not proof about unfetched remote
  branches. Exact-commit ancestry is a reachability check, not a universal
  merge test — after a squash/rebase merge, use the PR's merged state and
  inspect the resulting commit or landed diff. Report verified facts
  separately from assumptions.
- One issue per branch and PR. If the work reveals a second problem,
  document it as a follow-up issue; do not fold it in.

## While implementing

- Minimal, reviewable diffs. No broad rewrites, drive-by refactors,
  unrelated dependency upgrades, formatting churn, or `audit fix`
  sweeps.
- Reuse the repo's existing boundaries (auth, validation, logging,
  data access, email) — never build a parallel mechanism.
- Tests proportional to risk — required for security-sensitive changes
  (auth, rules, claims, payment logic, migration guards), failing if
  the control were removed.
- Update docs when behavior, configuration, operations, or
  architecture changes.

## Parallel worker ownership

When multiple workers may be active, apply the
`parallel-workspace-management` skill **before branching or touching
infrastructure**: verify repository identity, branch ownership,
disposable resources, and environment targets. A Production target or
ambiguous resource is a stop condition, not a test target.

## Before opening the PR

- Run the repo's own check gate — the same commands CI enforces —
  locally and keep the exact output. Never claim a check passed
  without having run or observed it.
- **Review your own complete diff as a reviewer would**: unintended
  files, formatting churn, leaked placeholders, stray artifacts,
  accidental secrets (`git grep` for credential patterns before every
  PR).
- Fill in the PR template. Include: what changed and why, the base
  SHA, exact verification results, remaining concerns, and explicit
  "not done" items (deploys, migrations, production steps deferred).

## Automated review and remediation

CI and automated reviewers (CodeRabbit, Sourcery, Devin Review, Codex)
are gates, not noise — but they are advisory tools without business
context, and their volume is not a quality signal. Evidence across
this organization's PRs: reviewers are most valuable on risky machinery
(authorization, database lifecycle, deployment ordering), produce
overlapping findings with each other, and sometimes propose
infrastructure the business does not need.

How to triage every finding:

1. **Fix verified correctness, security, privacy, and data-integrity
   defects.** These are the point of automated review. A finding you
   can reproduce or reason through concretely is a fix, not a debate.
2. **Recognize overlap.** Multiple reviewers often report the same
   defect in different words — fix once, reference the fix in each
   thread, do not litigate them independently.
3. **Evaluate maintainability and performance suggestions against
   actual business requirements.** Decline speculative scalability
   concerns without demonstrated need, compatibility layers for
   consumers that do not exist, and infrastructure proposed solely to
   satisfy the reviewer — say why in one sentence.
4. **Do not expand scope.** Unrelated recommendations become follow-up
   issues or are declined — they do not join the PR.
5. **Never silently ignore.** Every thread ends resolved because it
   was fixed or rebutted with a technically precise reason — not
   reworded away, not closed as inconvenient.
6. **Be brief.** A one-line "fixed in <sha>" or a two-line technical
   rebuttal is the whole response. Do not write essays for stylistic
   suggestions.

Remediate in focused commits on the same branch; do not rewrite
history on a PR under review unless the repo's policy says to.
Dependabot PRs go through the same CI and review; do not batch them
into feature work.

## Reporting completion

- At major phase transitions or when handing off a PR or review, leave
  a brief checkpoint in the existing session, issue, or PR: current
  state, checks run and their results, and open items or next steps.
- Report **verified facts, not expectations**: "I ran X and observed
  Y" is different from "X should pass".
- Report residual risk explicitly: untested paths, assumptions made,
  environment-specific behavior, and anything deferred.
- Report owned resources: branch/worktree and base SHA, disposable
  databases/Docker projects created, what was deleted, what was retained
  and why, plus unresolved resource contention.
- Do not merge your own PR unless explicitly instructed. Do not
  deploy, run migrations, rotate credentials, or touch production as
  part of PR work without authorization.

## Anti-patterns (reject these in your own work)

- "Tests pass" without a command and output.
- Scope creep presented as the fix.
- Force-pushing over review comments.
- Claiming review findings are addressed when they were reworded away.
- Committing a follow-up's work into the current PR because it was
  convenient.
