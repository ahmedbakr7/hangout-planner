---
id: T-002-17
title: "Join: options in the preview, name hint, pending join, cancelled state"
type: frontend
status: ready
risk: low
depends_on: [T-001-42, T-001-44, T-001-50, T-001-52, T-001-56, T-001-99, T-001-100, T-002-11, T-002-16]
files:
  - "src/components/join-panel.tsx"
  - "src/app/join/[token]/page.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/join/{token}"
  - "arch/CONTRACTS.md#POST /api/v1/join/{token}"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/opening"
requirements:
  - F-002-10
  - F-002-11
  - F-002-24
  - F-002-26
  - N-002-2
acceptance_criteria:
  - "AC-1: the join preview shows each step's name followed by its option labels in order"
  - "AC-2: the display-name field shows 'Your name', its placeholder and the hint 'People in this plan see this name.'"
  - "AC-3: while a join request is pending the pressed action reads 'Joining…' and is disabled"
  - "AC-4: a join link for a cancelled plan shows the title and 'This plan was cancelled by {organizer}.' and no join action"
  - "AC-5: an unknown link shows 'This link does not open a plan. Ask the organizer for a new one.'"
  - "AC-6: browser/screens-join.spec.ts visits every ## state section of design/pages/join.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
  - "decisions/ADR-0008-join-token-page-loads-on-the-client.md"
---

The join page loads on the client (ADR-0008); its Loading state is the client placeholder, not `loading.tsx`.

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-join.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
