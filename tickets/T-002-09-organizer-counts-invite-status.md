---
id: T-002-09
title: "Organizer plan: pick counts, people count and invite status"
type: backend
status: ready
risk: medium
depends_on: [T-001-45, T-001-68, T-001-69, T-002-06]
files:
  - "src/server/invites/status.ts"
  - "src/server/invites/sent.ts"
  - "src/server/plans/views.ts"
  - "src/server/plans/http.ts"
  - "src/app/api/v1/plans/route.ts"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}"
  - "arch/CONTRACTS.md#GET /api/v1/plans"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/invite"
requirements:
  - F-002-18
  - F-002-19
  - F-002-20
acceptance_criteria:
  - "AC-1: with two complete responses that picked option A of step 1 and one incomplete response that picked option B, GET /api/v1/plans/{planId} returns pick_count 2 for A and 0 for B, and no field names who picked"
  - "AC-2: GET /api/v1/plans/{planId}/invite returns status pending for an invited account that has not joined or declined, accepted for one that joined, and declined for one whose invitation has declined_at and that has not joined"
  - "AC-3: an invited account that declined and later joined has status accepted"
  - "AC-4: GET /api/v1/plans/{planId} returns invitations with the same rows, order and statuses as the invite route"
  - "AC-5: with 2 participants, 1 pending, 1 declined and 1 accepted invitation, people_count is 3 on GET /api/v1/plans/{planId} and on that plan's row of GET /api/v1/plans"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0001-stack.md"
---

Owns `src/server/invites/status.ts` (`inviteStatus`, `peopleCount`). The invite route's old statuses (`invited`, `joined`, `answered`) are replaced, per CONTRACTS; update their existing tests. `[DECISION: collecting-hides-picks]` is replaced for counts only: never return individual picks.
