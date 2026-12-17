---
id: T-001-101
title: "Tests: seeded live sessions expire relative to now, not on fixed 2026/2027 dates"
type: test
status: in_review
risk: low
depends_on: [T-001-92, T-001-94, T-001-95]
files:
  - "src/app/api/v1/plans/[planId]/route.test.ts"
  - "src/app/api/v1/join/[token]/route.test.ts"
  - "src/app/api/v1/plans/[planId]/join/route.test.ts"
  - "e2e/shipped-coverage-shell-gate-plans.e2e.ts"
  - "e2e/shipped-coverage-join-invites.e2e.ts"
skills:
  - test
contracts: []
requirements:
  - N-001-15
acceptance_criteria:
  - "AC-1: in src/app/api/v1/plans/[planId]/route.test.ts, the test that seeds a member, an invited account, a link session and a guest participant gets 403 organizer_only for the link reader and for the guest when run on 2026-12-17 or any later date, because every link_sessions and guest_sessions row it seeds as live has expires_at a fixed span after the current time"
  - "AC-2: in src/app/api/v1/plans/[planId]/route.test.ts, the organizer-document test lists all four seeded guest participants in created_at then id order when run on 2026-12-17 or any later date, because the guest_sessions rows it seeds expire a fixed span after the current time"
  - "AC-3: in src/app/api/v1/join/[token]/route.test.ts and src/app/api/v1/plans/[planId]/join/route.test.ts, the participant-cap tests seed guest_sessions rows whose expires_at is a fixed span after the current time, so the cap tests give the same result on 2027-01-02 as on 2026-12-17"
source_intent: intent/intent-001-core-plan-loop.md
source_spec: design/spec-001-core-plan-loop.md
source_plan: arch/plan-001-core-plan-loop.md
source_adr:
  - decisions/ADR-0017-test-ticket-builds-write-real-stack-tests.md
---

Gate is red on `main` (`ed37e0e`) and on every PR since 2026-12-01. This ticket is test-only. It changes no product code.

Cause (measured on `main` `ed37e0e`, CI run 50014534885): `src/app/api/v1/plans/[planId]/route.test.ts` seeds `link_sessions` and `guest_sessions` rows with `expires_at = 2026-12-01T00:00:00Z` (7 places). Since 2026-12-01 those sessions are expired, so the link reader gets 404 instead of 403 and `T-001-36/AC-1` fails ("expected 404 to be 403"). The e2e `T-001-92/AC-4 T-001-10/AC-8` runs that file in a child Vitest, so it fails too. `ac-coverage` then reports three new failures (T-001-10/AC-8, T-001-36/AC-1, T-001-92/AC-4) and trace flags every done ticket.

The two participant-cap tests seed guest sessions with `expires_at = 2027-01-01T00:00:00Z`. They will break the same way on 2027-01-01.

Changes:

- Replace each fixed future `expires_at` for a session the test means to be live with the current time plus a fixed span (for example 30 days). Copy the closest existing pattern in these files. Keep the deliberately expired `2020-01-01` fixtures as they are.
- Add the ticket's AC tag to each existing test name the AC names (for example `T-001-36/AC-1 T-001-101/AC-1 ...`), as `e2e/shipped-coverage-shell-gate-plans.e2e.ts` does with double tags. Change no assertion.
- Real-stack proof: the e2e files that run these unit files in a child Vitest (`e2e/shipped-coverage-shell-gate-plans.e2e.ts`, `e2e/shipped-coverage-join-invites.e2e.ts`) carry the same AC tags on the child-run test that covers each file. Change no other e2e line.
- Do not touch `sdlc-baseline.json`.

**Agent:** build with `builder`. Run `npx --no-install vitest run "src/app/api/v1/plans/[planId]/route.test.ts" "src/app/api/v1/join/[token]/route.test.ts" "src/app/api/v1/plans/[planId]/join/route.test.ts"` and the integration suite before the gate.
