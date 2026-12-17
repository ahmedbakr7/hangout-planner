---
id: T-002-13
title: "Home: signed-out page explains the app; signed-in list with people counts and cancelled rows"
type: frontend
status: ready
risk: low
depends_on: [T-001-45, T-001-52, T-001-99, T-002-06, T-002-09, T-002-12]
files:
  - "src/app/page.tsx"
  - "src/components/home-list.tsx"
  - "src/app/loading.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans"
requirements:
  - F-002-5
  - F-002-6
  - F-002-12
  - F-002-23
  - N-002-2
acceptance_criteria:
  - "AC-1: signed out, / shows the product name, the one-line description, the three numbered steps, Create a plan, Sign in and the invite-link sentence from design/pages/home.md, all inside the first 390×844 viewport and the first 1280×800 viewport"
  - "AC-2: Sign in on the signed-out home opens /account in sign-in mode, and a successful sign-in returns to the signed-in home"
  - "AC-3: signed in with no plans, / shows 'No plans yet. Create one and share the link with friends.' in the muted style"
  - "AC-4: each plan row shows '{answered} of {people} people answered' from answered_count and people_count, and the state label from the page file"
  - "AC-5: a cancelled plan's row shows 'Cancelled' in the muted style"
  - "AC-6: while the list loads, src/app/loading.tsx renders row-shaped placeholders and no empty or error copy"
  - "AC-7: browser/screens-home.spec.ts visits every ## state section of design/pages/home.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

First `loading.tsx` in the repo (Next app-directory convention); later tickets copy it.

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-home.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
