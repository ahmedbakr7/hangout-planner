---
id: T-002-04
title: "Tests: first-run walkthrough from signed-out home to a counted answer"
type: test
status: ready
risk: low
depends_on: [T-002-03]
files:
  - "browser/first-run.spec.ts"
skills:
  - test
contracts: []
requirements:
  - N-002-4
acceptance_criteria:
  - "AC-1: against next start with browser/google-stub.mjs, one Chromium run opens / signed out, creates an account, creates a plan with one window, one step of two options and threshold 1, and reaches the organizer plan page"
  - "AC-2: in the same run a second browser context opens the plan's join link, joins without an account, searches a starting place, confirms a result, answers every window and step, saves, and sees the saved-complete copy"
  - "AC-3: back in the organizer context, reloading the plan page shows an answered count of 1"
  - "AC-4: the run saves one full-page screenshot per step under .sdlc-run/screens/T-002-04/ named first-run--<step>--en--1280.png"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0010-browser-tests-with-playwright.md"
  - "decisions/ADR-0017-test-ticket-builds-write-real-stack-tests.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

Test-only. ADR-0019 rule 5: this walkthrough must stay green on main. Find elements by role and `messages/en.json` keys so later copy tickets keep it green; assert the count as a number, not a sentence.
