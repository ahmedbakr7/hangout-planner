---
id: ADR-0020
title: Schema changes ship as numbered, forward-only, re-runnable SQL files
status: accepted
accepted_by: ahmedbakr7
---

# ADR-0020: Schema changes ship as numbered, forward-only, re-runnable SQL files

- Status: accepted. Accepted 2026-12-17 by Ahmed Bakr (ahmedbakr7) through a blanket go-ahead in chat ("My subscription is about to run out so I want you to work to utilize it all, work without my approval go"); the lead's agent recorded it.
- Date: 2026-12-17
- Source: lead, `/architect` for slice 002 (`arch/plan-002-ux-polish.md`).
- Supersedes: none
- Amends: ADR-0001 § data store, only where it implies one init file. `arch/plan-001-core-plan-loop.md` § Rollback ("This slice is the first schema") stays true for slice 001.

## Context

Slice 001 has one schema file, `drizzle/0001_init.sql`, and no drizzle-kit journal. `src/server/db/test-schema.ts` applies that one file when the `accounts` table is missing. Production (Neon) got it applied by hand. Slice 002 is the first change to an existing schema: a fifth `plan_state` value, `plans.cancelled_at` and `invitations.declined_at`.

Options considered:

- **drizzle-kit migrate with a journal.** Lost for now: it needs a generated `meta/` journal that the repo never had, and a tracking table that is not in CONTRACTS.
- **Edit `0001_init.sql`.** Lost: production already ran it, so the edit would never reach production.
- **Numbered forward-only files, each safe to run twice.** Chosen.

## Decision

1. Each schema change is a new file `drizzle/NNNN_<slug>.sql` (next number, four digits). Slice 002 is `drizzle/0002_cancel_and_decline.sql`. A file is never edited after it merges.
2. Every statement is re-runnable: `ALTER TYPE ... ADD VALUE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`, `CREATE ... IF NOT EXISTS`. No `DROP` and no data rewrite in this slice.
3. New columns are nullable or have a default, so code from before the file keeps working after it runs.
4. `src/server/db/schema.ts` matches the result of all files in order.
5. Tests apply every `drizzle/*.sql` file in name order to a fresh schema (`src/server/db/test-schema.ts`, under its existing advisory lock).
6. Production: the lead runs the new file against the production database before the deploy that uses it, and records it in the PR. Re-running is harmless.
7. A ticket that touches `drizzle/**` runs in the strict lane (`lanes.strict_paths`).

## Consequences

- No tracking table. "Which files ran" is answered by re-running them, which is safe by rule 2.
- A change that cannot be written re-runnably (a rename, a drop, a backfill) needs a new ADR.
- Production schema stays a manual lead step; a deploy that runs before it fails on the new column. The ticket's PR description must say so.
