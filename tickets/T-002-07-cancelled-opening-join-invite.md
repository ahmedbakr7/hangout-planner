---
id: T-002-07
title: "Cancelled plans: opening, both joins, invite read and send"
type: backend
status: ready
risk: high
accepted_by: ahmedbakr7
depends_on: [T-001-41, T-001-42, T-001-69, T-001-71, T-002-06]
files:
  - "src/server/join/open.ts"
  - "src/app/api/v1/plans/[planId]/opening/route.ts"
  - "src/app/api/v1/join/[token]/route.ts"
  - "src/app/api/v1/plans/[planId]/join/route.ts"
  - "src/server/invites/send.ts"
  - "src/app/api/v1/plans/[planId]/invite/route.ts"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/opening"
  - "arch/CONTRACTS.md#GET /api/v1/join/{token}"
  - "arch/CONTRACTS.md#POST /api/v1/join/{token}"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/join"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/invite"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/invitations"
requirements:
  - F-002-24
acceptance_criteria:
  - "AC-1: on a cancelled plan, GET /api/v1/plans/{planId}/opening answers next cancelled, preview null and cancelled { title, organizer_display_name } to a participant and to an invited account, and next organizer to the organizer"
  - "AC-2: on a cancelled plan, GET /api/v1/join/{token} answers next cancelled with the cancelled object to a token holder who is not the organizer, and creates no participant"
  - "AC-3: POST /api/v1/join/{token} with kind anonymous or account, and POST /api/v1/plans/{planId}/join, answer 409 plan_cancelled on a cancelled plan and create no participant, including when the plan was locked before it was cancelled"
  - "AC-4: GET /api/v1/plans/{planId}/invite and POST /api/v1/plans/{planId}/invitations answer 409 plan_cancelled to the organizer of a cancelled plan, and the POST adds no invitation"
  - "AC-5: a stranger with no token who asks opening for a cancelled plan still gets 404 with the envelope only"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0008-join-token-page-loads-on-the-client.md"
  - "decisions/ADR-0021-cancelled-is-a-final-plan-state.md"
---

ADR-0021 rules 2 and 3 for the opening, join and invite routes. Use `src/server/plans/cancelled.ts` from T-002-06; do not re-check the state.

**Strict lane** (risk high or a strict path). Lead sign-off: `accepted_by: ahmedbakr7`, recorded 2026-12-17 under Ahmed's blanket go-ahead in chat.
