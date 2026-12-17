---
id: T-002-03
title: "Response: place search shows searching, no-results and failure states"
type: frontend
status: ready
risk: low
depends_on: [T-001-33, T-001-34, T-001-40, T-001-79, T-001-99, T-001-100, T-002-01]
files:
  - "src/components/response-form.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/place-searches"
requirements:
  - F-002-1
  - F-002-2
  - F-002-3
  - F-002-4
  - N-002-2
acceptance_criteria:
  - "AC-1: while a place search request is pending, the Search button reads 'Searching…' (ar 'جاري البحث…') and is disabled, and pressing it again sends no second request"
  - "AC-2: a 200 answer with 3 results lists 3 rows, each with the place name, and choosing one then 'Confirm this place' shows 'Starting place: {name}'"
  - "AC-3: a 200 answer with no results shows 'No places match “{query}”. Try a nearby area or landmark.' in the muted style, not the danger style"
  - "AC-4: a 503 answer shows 'Place search is not working right now. Try again in a minute. Your other answers are kept.' with a 'Try again' action that repeats the search, every entered window and pick stays as entered, and the text 'A data source is unavailable' does not appear"
  - "AC-5: a 429 answer shows the rate-limit copy the response form already uses, and entered values stay"
  - "AC-6: browser/screens-respond.spec.ts visits every ## state section of design/pages/respond.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll (this ticket's states: Empty, Searching, Search results, No results, Search failed, Start confirmed)"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

The response-surface half of the place-search fix. Only the search part of `design/pages/respond.md` changes here; the other respond states come in T-002-18.

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-respond.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
