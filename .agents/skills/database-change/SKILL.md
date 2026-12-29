---
name: database-change
description: "Guided procedure for planning and executing a database schema or data change — invariants, expand/contract migration design, verification against clean and migrated databases, and rollback planning. Invoke ONLY at the user's explicit request (e.g. via !database-change) — never auto-invoke this skill. See also the database-safety skill for doctrine."
triggers: ["user"]
metadata:
  devin.from_playbook: "true"
  devin.playbook_id: "playbook-f3f8da0add704991af8db6b5d5ab60a0"
  devin.playbook_macro: "!database-change"
  devin.playbook_author: "user-51b848b97cde4008933fbc35daa9d47e"
  devin.playbook_created_at: "2026-09-10T16:38:47.643399+00:00"
---

## Overview

Implement or review a PostgreSQL/Prisma database change safely using the repository's existing environment-isolation, migration, testing, backup, and recovery practices.

This playbook applies to schema changes, migrations, indexes, constraints, data migrations, database invariants, concurrency-sensitive persistence, and recovery-sensitive operations.

The goal is not merely to make Prisma generate successfully. The goal is to produce a reviewable database change that preserves correctness across development, CI, Preview, and eventual Production deployment.

## Procedure

1. **Confirm environment and scope**
   - Identify repository, GitHub issue/PR, target branch, and intended environments.
   - Determine whether the task changes schema, data, indexes, constraints, migration tooling, or database behavior.
   - Do not touch Production unless explicitly authorized.

2. **Read database architecture documentation**
   At minimum inspect:
   - Prisma schema
   - existing migrations
   - database/environment documentation
   - backup/recovery documentation
   - testing/release documentation
   - relevant domain-model documentation

3. **Inspect existing patterns**
   Review:
   - database client abstraction
   - transaction usage
   - migration scripts
   - Preview initialization
   - Docker PostgreSQL setup
   - database test setup
   - advisory locks/concurrency patterns
   - backup/restore scripts

4. **Define the invariant**
   State what must remain true after the change.

   Examples:
   - uniqueness
   - referential integrity
   - one active administrator
   - no double allocation
   - ledger balance integrity
   - lifecycle/status constraints

   Prefer database enforcement for genuine relational invariants where practical.

5. **Design the migration**
   Prefer:
   - additive migrations
   - explicit constraints
   - deliberate indexes
   - reversible operational strategy where practical
   - small reviewable SQL

   Avoid unnecessary destructive changes.

6. **Review indexes**
   For every new index, explain:
   - lookup/query it supports
   - whether another unique/index constraint already covers it
   - write/storage cost

   Remove redundant indexes.

7. **Review constraints**
   Use database constraints for invariants that must survive:
   - application bugs
   - multiple processes
   - concurrent requests
   - future code paths

   Do not encode fuzzy business matching as hard constraints.

8. **Consider concurrency**
   If correctness depends on reading state and then writing:
   - identify race conditions
   - choose appropriate transaction isolation, row locks, advisory locks, unique constraints, or atomic SQL
   - add concurrent database tests where meaningful

9. **Keep transaction boundaries coherent**
   Writes that must succeed or fail together must use the same database transaction/client.

   Audit writes required for a mutation should normally be atomic with that mutation.

10. **Test migrations**
    Verify:
    - clean database migration
    - migration on an already-migrated development database
    - Prisma client generation
    - schema validation
    - representative CRUD/domain behavior after migration

11. **Use local Docker PostgreSQL**
    Prefer the repository's Docker Compose database for local destructive/testing operations.

    Do not substitute Production or Preview databases for local migration experiments.

12. **Review Preview implications**
    Determine whether:
    - Preview branch migration is required
    - `.env.preview.local` changes are needed
    - Preview initialization must run
    - a fresh Neon Preview branch is preferable

13. **Review recovery implications**
    For risky changes:
    - consider backup/snapshot requirements
    - identify rollback/recovery strategy
    - avoid operations that destroy the only good copy

14. **Run database tests**
    Run relevant:
    - unit tests
    - database tests
    - concurrency tests
    - migration validation
    - restore drill when the change materially affects recovery behavior

15. **Run the full validation suite**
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

16. **Review generated diff**
    Ensure:
    - migration SQL matches intent
    - no unintended schema changes
    - no duplicate indexes
    - no generated junk
    - no environment/secrets files
    - migration lock changes are expected

17. **Push and report**
    Push to the dedicated branch/PR.

    Report:
    - schema changes
    - migration SQL summary
    - indexes
    - constraints
    - transaction/concurrency design
    - clean DB migration result
    - existing DB migration result
    - database tests
    - recovery implications
    - Preview actions required
    - Production actions explicitly deferred

## Advice & Pointers

- Prisma schema validity does not prove database correctness.
- Prefer PostgreSQL constraints for true invariants.
- Prefer one deliberate migration over repeated generated churn.
- Treat unique constraints as business rules, not convenience.
- Be suspicious of read-then-write logic under concurrency.
- Indexes are not free.
- Preserve one canonical database-access architecture.
- Use transactions for atomic domain + audit changes.
- Test the generated SQL, not only Prisma types.

## Forbidden actions

Do not:

- run destructive Production database commands
- run `prisma db push` as a shortcut for reviewed migrations
- reset Production or Preview databases without explicit authorization
- copy Production customer data into local/Preview
- commit database credentials
- add redundant indexes without justification
- rely only on application checks for race-sensitive invariants
- modify old already-applied migrations unless explicitly required and understood
- claim a migration was tested when only Prisma generation was run
- bypass backup/recovery requirements for risky Production changes