---
id: T-002-05
title: "Schema 0002: cancelled plan state, plans.cancelled_at, invitations.declined_at"
type: backend
status: ready
risk: medium
accepted_by: ahmedbakr7
depends_on: [T-001-57, T-001-58]
files:
  - "drizzle/0002_cancel_and_decline.sql"
  - "src/server/db/schema.ts"
  - "src/server/db/test-schema.ts"
  - "arch/CONTRACTS.md"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#Tables"
requirements:
  - F-002-21
  - F-002-22
acceptance_criteria:
  - "AC-1: applying every drizzle/*.sql file in name order to an empty schema succeeds, and applying them all a second time also succeeds with no error"
  - "AC-2: after AC-1, plan_state accepts 'cancelled', plans has a nullable cancelled_at timestamptz and invitations has a nullable declined_at timestamptz"
  - "AC-3: a plan row written with only the slice-001 columns reads back with cancelled_at null, and an invitation row with only slice-001 columns reads back with declined_at null"
  - "AC-4: the test schema helper applies 0001 and 0002 to a fresh per-run database before the first handler test runs"
  - "AC-5: after this ticket, the Tables block of arch/CONTRACTS.md lists cancelled_at null on plans and declined_at null on invitations, and e2e/shipped-foundations-auth.e2e.ts T-001-02/AC-1 finds every column the Tables block lists in the migrated schema"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0001-stack.md"
  - "decisions/ADR-0014-per-run-database-and-ports.md"
  - "decisions/ADR-0020-numbered-forward-only-migrations.md"
---

ADR-0020: first schema change after init. `drizzle/**` is a strict path, so this runs in the strict lane. Statements: `ALTER TYPE plan_state ADD VALUE IF NOT EXISTS 'cancelled'`, `ALTER TABLE plans ADD COLUMN IF NOT EXISTS cancelled_at timestamptz`, `ALTER TABLE invitations ADD COLUMN IF NOT EXISTS declined_at timestamptz`. Update `schema.ts` to match. `test-schema.ts` applies all `drizzle/*.sql` in order under its existing advisory lock.

**Before deploy:** the lead runs `drizzle/0002_cancel_and_decline.sql` on the production database (ADR-0020 rule 6). Say so in the PR.

**Strict lane** (risk high or a strict path). Lead sign-off: `accepted_by: ahmedbakr7`, recorded 2026-12-17 under Ahmed's blanket go-ahead in chat.

## Amendments

- strengthen AC-5: the Tables block lists `plans.cancelled_at` and `invitations.declined_at` only together with the 0002 migration, because the schema test reads the Tables block against the database (lead, 2026-12-17). The build adds them to the Tables block in the same PR as `drizzle/0002_cancel_and_decline.sql`.
