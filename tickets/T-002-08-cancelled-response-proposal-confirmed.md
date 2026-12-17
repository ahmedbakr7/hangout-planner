---
id: T-002-08
title: "Cancelled plans: response, place search, proposal, swap, signal, lock, confirmed"
type: backend
status: ready
risk: high
accepted_by: ahmedbakr7
depends_on: [T-001-38, T-001-39, T-001-40, T-001-57, T-002-01, T-002-06]
files:
  - "src/app/api/v1/plans/[planId]/response/route.ts"
  - "src/app/api/v1/plans/[planId]/place-searches/route.ts"
  - "src/app/api/v1/plans/[planId]/proposal/route.ts"
  - "src/app/api/v1/plans/[planId]/proposal-attempts/route.ts"
  - "src/app/api/v1/plans/[planId]/steps/[stepId]/swap/route.ts"
  - "src/app/api/v1/plans/[planId]/steps/[stepId]/signal/route.ts"
  - "src/app/api/v1/plans/[planId]/lock/route.ts"
  - "src/app/api/v1/plans/[planId]/confirmed/route.ts"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/response"
  - "arch/CONTRACTS.md#PUT /api/v1/plans/{planId}/response"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/place-searches"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/proposal"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/proposal-attempts"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/steps/{stepId}/swap"
  - "arch/CONTRACTS.md#PUT /api/v1/plans/{planId}/steps/{stepId}/signal"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/lock"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/confirmed"
requirements:
  - F-002-24
acceptance_criteria:
  - "AC-1: on a cancelled plan, GET and PUT /api/v1/plans/{planId}/response answer 409 plan_cancelled to a participant, and the PUT changes neither the stored response nor answered_count"
  - "AC-2: on a cancelled plan, GET /api/v1/plans/{planId}/place-searches answers 409 plan_cancelled, calls no Google client and counts no search"
  - "AC-3: on a plan cancelled while proposed, GET proposal answers 409 plan_cancelled, and proposal-attempts, swap, signal and lock answer 409 plan_cancelled and write nothing"
  - "AC-4: on a plan cancelled after lock, GET /api/v1/plans/{planId}/confirmed answers 409 plan_cancelled to the organizer, a participant, an invited account and a link reader"
  - "AC-5: a stranger gets 404 from each of these routes on a cancelled plan"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0021-cancelled-is-a-final-plan-state.md"
---

ADR-0021 rule 2 for the participant and proposal routes. Use `src/server/plans/cancelled.ts`; `plan_cancelled` comes before `plan_locked`, `responses_closed` and every other 409.

**Strict lane** (risk high or a strict path). Lead sign-off: `accepted_by: ahmedbakr7`, recorded 2026-12-17 under Ahmed's blanket go-ahead in chat.
