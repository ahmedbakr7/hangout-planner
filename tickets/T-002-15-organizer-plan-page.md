---
id: T-002-15
title: "Organizer plan: status apart from editing, copy link, counts, picks, invite status, cancel"
type: frontend
status: ready
risk: medium
depends_on: [T-001-33, T-001-34, T-001-36, T-001-77, T-001-99, T-001-100, T-002-06, T-002-09, T-002-14]
files:
  - "src/components/organizer-plan.tsx"
  - "src/components/cancel-plan-dialog.tsx"
  - "src/app/plans/[planId]/loading.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/invite"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/cancel"
requirements:
  - F-002-12
  - F-002-16
  - F-002-17
  - F-002-18
  - F-002-19
  - F-002-20
  - F-002-22
  - F-002-23
  - F-002-25
  - N-002-2
acceptance_criteria:
  - "AC-1: the page shows a Status section first and a separate Edit plan section second, closed until 'Edit plan' is pressed, and no edit control is inside the Status section"
  - "AC-2: 'Copy join link' copies the join_path as a full URL and reads 'Link copied' within 1 s; when the clipboard write fails the link text and 'Copy failed. Select the link and copy it.' are visible"
  - "AC-3: the Status section shows '{answered} of {people} people answered' and, while collecting, 'A proposal starts when {threshold} have answered.'"
  - "AC-4: each step lists each option label with '{count} picked' from pick_count"
  - "AC-5: each invitation shows its display name and Pending, Accepted or Declined in the roles from design/DESIGN.md § Status roles"
  - "AC-6: 'Cancel plan' opens the dialog; 'Keep plan' closes it with no request; confirming sends the cancel request, shows 'Cancelling…' disabled, and on 200 shows 'You cancelled this plan.' with no counts, copy, invite or edit controls"
  - "AC-7: when cancel fails the dialog closes, the plan is unchanged and 'The plan could not be cancelled. Try again.' shows"
  - "AC-8: browser/screens-plan.spec.ts visits every ## state section of design/pages/plan.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

Owns `src/components/cancel-plan-dialog.tsx`: native `<dialog>` with `showModal()`, built from `Card` and `Button`, safe action focused, Escape closes (plan-002 Shared modules, DESIGN.md § Feedback). No new package. Uses `PendingButton`, `FieldBlock` hints and `CancelledNotice` from T-002-12.

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-plan.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
