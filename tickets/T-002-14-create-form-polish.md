---
id: T-002-14
title: "Create form: Cairo default, hints, explained threshold, add and remove options"
type: frontend
status: ready
risk: low
depends_on: [T-001-46, T-001-99, T-001-100, T-002-13]
files:
  - "src/components/create-form.tsx"
  - "src/app/plans/new/loading.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#POST /api/v1/plans"
requirements:
  - F-002-10
  - F-002-11
  - F-002-13
  - F-002-14
  - F-002-15
  - N-002-2
acceptance_criteria:
  - "AC-1: the create form opens with timezone Africa/Cairo even when the browser's zone is UTC, and the organizer can change it"
  - "AC-2: every field shows the label and hint or placeholder from design/pages/create-plan.md, including the threshold hint 'We suggest a time and places once this many friends have answered. Pick a number you expect to reach.'"
  - "AC-3: a new step shows exactly 2 option fields and 'Add option'; pressing it twice gives 4 fields and hides 'Add option'; 'Remove option' on field 3 leaves 3 fields"
  - "AC-4: while create is pending the submit reads 'Creating…' and is disabled"
  - "AC-5: an empty submit shows 'Fix the highlighted fields.' and each invalid field's message from the page file, and creates no plan"
  - "AC-6: browser/screens-create-plan.spec.ts visits every ## state section of design/pages/create-plan.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

F-002-13 replaces the environment-timezone default of F-001-13.

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-create-plan.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
