---
id: T-002-20
title: "Site icon: /favicon.ico serves the product icon"
type: frontend
status: ready
risk: low
depends_on: []
files:
  - "src/app/favicon.ico"
skills:
  - build
  - frontend-patterns
contracts: []
requirements:
  - N-002-3
acceptance_criteria:
  - "AC-1: against next start, GET /favicon.ico answers 200 with an image content type and a non-empty body"
  - "AC-2: the HTML of / and of /account each link an icon that resolves to that image"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
---

DESIGN.md § Site icon: `accent` rounded square with a light `surface` mark. Next's app-directory icon convention (`src/app/favicon.ico`); no page change, so not a UI ticket under ADR-0019 rule 1.
