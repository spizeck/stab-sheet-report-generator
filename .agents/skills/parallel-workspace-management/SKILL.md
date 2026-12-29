---
name: "parallel-workspace-management"
description: "Use whenever starting or working on repository changes, especially when multiple Local or Cloud workers operate concurrently. Governs Devin Worktrees, Git branch ownership, repository synchronization, environment isolation and cleanup."
---

# Parallel Workspace Management

## Purpose

Ensure every Devin worker operates in the correct repository, branch and isolated workspace without interfering with other workers.

Our standard is:

**One assignment = one worker = one dedicated workspace = one feature branch.**

Prefer Devin's native Worktree functionality over manually copying repositories.

## 1. Choose the correct workspace

Before starting work:

- If another Local Devin session may be using the repository, select Devin's native Worktree mode.
- Never start a concurrent worker in an occupied Local checkout.
- Never manually copy a repository into another folder to create a worker workspace.
- Use one canonical repository clone with Git-managed Worktrees.
- Cloud workers may use their own isolated cloud workspaces, but must still follow branch ownership and remote synchronization rules.

Local mode is appropriate when the session is the sole worker using that checkout.

If a session was started in the wrong workspace, stop before modifying files and establish a correctly isolated workspace.

## 2. Verify workspace identity before editing

Establish:

- Repository identity, confirmed against the assignment target.
- Current working directory and Git worktree root.
- Current branch.
- Current HEAD commit.
- Upstream branch.
- Working tree status.
- The repository's actual default branch (`main` or `master`) and its
  latest remote commit.

Use:

- `git status --short --branch`
- `git remote get-url origin | sed -E 's#(https?://)[^/@]+@#\1<redacted>@#'`
  — never print unredacted remote URLs; they can carry credentials.
- `git fetch origin --prune`
- `git branch -vv`
- `git worktree list`
- `git remote show origin | sed -E 's#(https?://)[^/@]+@#\1<redacted>@#'`
  (the URL lines can carry credentials) or the repository's GitHub page
  to identify the default branch.

**Before using a Git remote as a base, confirm that it is the assignment
target.** If `origin` is wrong or ambiguous, use an explicitly designated
target remote; never modify Git configuration to work around the
ambiguity, and never branch from a remote you have not verified.

Never assume the local default branch is current. Several repositories
use `master` rather than `main` — always resolve the actual default
branch and use it consistently for the base SHA, the branch point, and
the PR target.

Never assume that the current directory belongs to the intended repository simply because its folder name looks correct.

If repository identity, branch ownership or workspace state is ambiguous, stop and investigate.

## 3. Branch ownership and synchronization

Every assignment must have its own feature branch.

- Fetch remote references before starting.
- Record the actual default-branch SHA on the verified target remote.
- Start new independent work from that freshly fetched SHA.
- Follow an explicitly documented dependency when working on stacked PRs.
- Never silently change the base of an existing assignment.
- Never switch another worker's branch.
- Never overwrite another worker's uncommitted changes.
- Never reset, rebase, force-push or clean another worker's workspace.
- Never assume a worker's changes have merged merely because the worker reports completion.

Before merging, fetch and reconcile with the latest default branch, then rerun relevant validation.

## 4. Worktree management

Use Devin's native Worktree functionality for concurrent Local sessions.

Each Worktree has its own working directory and branch while sharing the underlying Git repository.

Do not create manually copied repositories as substitutes.

Do not create unnecessary duplicate Git clones.

Do not remove an existing Worktree without verifying:

1. It belongs to your assignment.
2. Its changes are committed and pushed.
3. Its work is safely merged or otherwise preserved.
4. No active session is using it.

Never delete unidentified repository folders. Existing copies may contain unique work or configuration.

## 5. Development environment isolation

Each concurrent worker must have independent mutable development resources.

Where Docker is used:

- Give each assignment a unique Docker Compose project name.
- Use dedicated containers, networks and disposable database volumes.
- Reuse internal container ports where isolated networking permits.
- Use distinct host ports when host access is required.
- Keep environment configuration isolated.
- Never connect to another worker's disposable database.

Do not introduce Docker solely because this skill exists. Use existing repository conventions and the simplest reliable development setup.

## 6. Database and environment safety

Before database operations, identify the provider, project, branch, database and hostname.

Preserve all existing Production and protected Neon database safeguards.

Never:
- Run destructive tests against Production.
- Reset or reseed protected permanent databases.
- Assume a database named `testing` is disposable.
- Copy Production credentials into local or Preview environments.
- Modify another worker's database.

Use dedicated disposable databases for destructive tests.

## 7. Resource ownership and cleanup

Each worker owns only the resources it creates for its assignment.

At completion:

- Stop your own disposable containers.
- Remove your own disposable volumes when safe.
- Preserve explicitly persistent resources.
- Retain committed work and required evidence.
- Never run global Docker pruning.
- Never terminate another worker's processes.
- Never delete another worker's Worktree.

Report resources retained or removed.

If ownership cannot be established, leave the resource untouched.

## 8. Handle conflicts safely

If you encounter:

- Stale Git references: fetch and inspect remote state.
- A branch conflict: identify ownership before acting.
- An occupied Local checkout: use a native Worktree.
- A port conflict: use isolated networking or another host port.
- A database mismatch: stop before executing mutations.
- Unknown repository copies: inspect before modifying or deleting.
- Resource contention: report it rather than killing other workers' processes.

## 9. Required scenario responses

| Situation | Required action |
| --- | --- |
| Local default branch is stale | Fetch and branch from the freshly fetched remote SHA; record it. Do not reset or assume local state. |
| A fix exists on a remote branch but has not merged | Fetch, inspect the branch and PR state. After a squash/rebase merge an absent original SHA proves nothing — verify the landed commit or diff. Use an approved stacked base only when dependency requires it. |
| Two workers operate in the same repository | Distinct branch, worktree, assignment scope, disposable database, Compose project, ports, and temp paths each. Coordinate through GitHub, not shared mutable state. |
| One worker finishes while another uses Docker | `docker compose -p <your-project> down` with your own project name only. Never globally prune, kill, or remove unidentified resources. |
| A database URL looks like Production | Stop. Treat it as Production until positively identified otherwise; do not test, migrate, seed, reset, or delete through it. Use a proven disposable resource or escalate. |
| A test suite is already running locally | Do not kill or restart it. Run targeted tests, wait, or report the contention with evidence. |
| Uncommitted changes exist in the assigned worktree | Treat them as foreign: leave intact, create a separate clean worktree from the fetched default-branch SHA. If impossible, stop and escalate. |

## 10. Required completion report

Report:

- Repository and remote URL.
- Worktree path.
- Feature branch.
- Starting base SHA and final HEAD SHA.
- Database and Docker resources used.
- Tests and validation performed.
- Resources cleaned up or retained.
- Any workspace or isolation problems encountered.

## 11. Engineering philosophy

Prefer native Git, Devin, Docker, Neon and Vercel capabilities.

Avoid custom worker orchestration, unnecessary infrastructure and duplicated repositories.

The objective is independent, predictable workers with clear ownership and minimal maintenance.

**Never sacrifice existing work or Production safety to make workspace cleanup easier.**
