---
id: T-002-19
title: "Proposal and confirmed: pending actions, cancel after lock, cancelled state"
type: frontend
status: ready
risk: low
depends_on: [T-001-33, T-001-38, T-001-39, T-001-50, T-001-78, T-001-99, T-002-08, T-002-15, T-002-18]
files:
  - "src/components/proposal-view.tsx"
  - "src/components/confirmed-view.tsx"
  - "src/app/plans/[planId]/proposal/loading.tsx"
  - "src/app/plans/[planId]/confirmed/loading.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/proposal"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/confirmed"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/cancel"
requirements:
  - F-002-11
  - F-002-22
  - F-002-24
  - F-002-25
  - N-002-2
acceptance_criteria:
  - "AC-1: Swap, Lock, Retry and Raise budget each show their pending label from design/pages/proposal.md and are disabled while pending; like and dislike are disabled while pending"
  - "AC-2: the organizer on the confirmed surface sees 'Cancel plan', opens the same dialog as the organizer plan surface, and a confirmed cancel shows 'You cancelled this plan.'"
  - "AC-3: a failed cancel from the confirmed surface keeps the outing visible and shows 'The plan could not be cancelled. Try again.'"
  - "AC-4: a participant opening the proposal or confirmed surface of a cancelled plan sees the title and 'This plan was cancelled by {organizer}.' and no itinerary or controls"
  - "AC-5: browser/screens-proposal.spec.ts and browser/screens-confirmed.spec.ts visit every ## state section of design/pages/proposal.md and design/pages/confirmed.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

Reuses `cancel-plan-dialog` (T-002-15) and `cancelled-notice` (T-002-12).

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-proposal.spec.ts`, `browser/screens-confirmed.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
