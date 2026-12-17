---
id: T-002-10
title: "POST /api/v1/plans/{planId}/decline and inbox state and status"
type: backend
status: ready
risk: medium
depends_on: [T-001-47, T-001-68, T-002-09]
files:
  - "src/server/invites/decline.ts"
  - "src/app/api/v1/plans/[planId]/decline/route.ts"
  - "src/server/invites/inbox.ts"
  - "src/app/api/v1/invitations/route.ts"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/decline"
  - "arch/CONTRACTS.md#GET /api/v1/invitations"
requirements:
  - F-002-21
acceptance_criteria:
  - "AC-1: an invited account that is not a participant POSTs decline and gets 200 { plan_id, status: declined }, and the invitation's declined_at is set"
  - "AC-2: a second decline answers the same 200 and keeps the first declined_at"
  - "AC-3: an invited account that already joined gets 409 already_joined; the organizer and an account with no invitation get 404; a request without X-HP-Request gets 403 csrf"
  - "AC-4: decline answers 409 plan_cancelled on a cancelled plan and 409 plan_locked on a locked plan, and sets nothing"
  - "AC-5: GET /api/v1/invitations rows carry the plan state and the invite status, with declined after a decline and accepted after a join"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0001-stack.md"
  - "decisions/ADR-0021-cancelled-is-a-final-plan-state.md"
---

Uses `inviteStatus` from T-002-09 and the cancelled guard from T-002-06.
