---
id: T-002-18
title: "Response: hints, what happens next, missing parts, cancelled state"
type: frontend
status: ready
risk: low
depends_on: [T-001-33, T-001-34, T-001-40, T-001-79, T-001-99, T-001-100, T-002-08, T-002-17]
files:
  - "src/components/response-form.tsx"
  - "src/app/plans/[planId]/respond/loading.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/response"
  - "arch/CONTRACTS.md#PUT /api/v1/plans/{planId}/response"
requirements:
  - F-002-10
  - F-002-11
  - F-002-12
  - F-002-24
  - F-002-27
  - F-002-28
  - N-002-2
acceptance_criteria:
  - "AC-1: every field on the response surface shows its label and hint or placeholder from design/pages/respond.md"
  - "AC-2: while saving, Save reads 'Saving…' and is disabled"
  - "AC-3: after a complete save a guest sees 'What happens next', 'Your answers are saved. When enough friends have answered, this page shows the suggested plan.' and 'To come back, open the same invite link in this browser.', and the fields stay editable"
  - "AC-4: a participant who joined with an account also sees 'Or sign in on any device and open Invitations.' after a complete save"
  - "AC-5: after a save with no starting place, the surface shows 'Saved, but not complete yet. Still missing:' followed by the starting-place label"
  - "AC-6: a cancelled plan's response surface shows the title and 'This plan was cancelled by {organizer}.' and no fields or Save"
  - "AC-7: browser/screens-respond.spec.ts visits every ## state section of design/pages/respond.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

Completes `design/pages/respond.md` after T-002-03's search states.

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-respond.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
