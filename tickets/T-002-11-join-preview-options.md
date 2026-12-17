---
id: T-002-11
title: "Join preview lists each step's option labels"
type: backend
status: ready
risk: low
depends_on: [T-002-07]
files:
  - "src/server/join/open.ts"
skills:
  - build
  - backend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/join/{token}"
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/opening"
requirements:
  - F-002-26
acceptance_criteria:
  - "AC-1: GET /api/v1/join/{token} for a collecting plan with steps Dinner (Koshary, Grill) and Coffee (Cafe, Juice bar, Tea) returns preview.steps with those names and labels in step and option order"
  - "AC-2: the same preview still returns step_names in step order, and still omits counts, threshold, statuses and starting points"
  - "AC-3: GET /api/v1/plans/{planId}/opening for an invited account that has not joined returns the same preview.steps"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0008-join-token-page-loads-on-the-client.md"
---

F-002-26 replaces N-001-18 for option labels on join only.
