---
id: T-002-06
title: "POST /api/v1/plans/{planId}/cancel and the shared cancelled guard"
type: backend
status: ready
risk: high
accepted_by: ahmedbakr7
depends_on: [T-001-68, T-002-05]
files:
  - "src/server/plans/cancelled.ts"
  - "src/server/plans/cancel.ts"
  - "src/app/api/v1/plans/[planId]/cancel/route.ts"
  - "src/server/plans/edit-rules.ts"
  - "src/server/plans/http.ts"
  - "src/server/http/errors.ts"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/cancel"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}"
  - "arch/CONTRACTS.md#PATCH /api/v1/plans/{planId}"
requirements:
  - F-002-22
  - F-002-23
  - F-002-25
acceptance_criteria:
  - "AC-1: the organizer's POST /api/v1/plans/{planId}/cancel on a plan in collecting, blocked, proposed or locked answers 200 with the organizer plan document whose state is cancelled and cancelled_at is set, and the stored plan has state cancelled"
  - "AC-2: a second cancel answers 409 plan_cancelled and changes nothing"
  - "AC-3: a participant, an invited account or a link reader gets 403 organizer_only, a stranger 404, and a request without X-HP-Request 403 csrf; none changes the plan"
  - "AC-4: while a proposal attempt holds the attempt lock, cancel answers 409 attempt_in_progress and the plan keeps its state"
  - "AC-5: GET /api/v1/plans/{planId} on a cancelled plan answers 200 to the organizer with state cancelled and every editable key false or frozen"
  - "AC-6: PATCH /api/v1/plans/{planId} on a cancelled plan answers 409 plan_cancelled for any body, including one that would also be field_frozen, and writes nothing"
  - "AC-7: GET /api/v1/plans lists a cancelled plan with state cancelled"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0001-stack.md"
  - "decisions/ADR-0004-attempt-lock-fail-fast.md"
  - "decisions/ADR-0021-cancelled-is-a-final-plan-state.md"
---

ADR-0021. Owns `src/server/plans/cancelled.ts` (plan-002 Shared modules): `isCancelled`, `planCancelledError`, `cancelledBody`. Later tickets import it and do not re-check the state. Add `plan_cancelled` and `already_joined` to the error tables in `src/server/http/errors.ts`. Risk high: a new write on every plan state.

**Strict lane** (risk high or a strict path). Lead sign-off: `accepted_by: ahmedbakr7`, recorded 2026-12-17 under Ahmed's blanket go-ahead in chat.
