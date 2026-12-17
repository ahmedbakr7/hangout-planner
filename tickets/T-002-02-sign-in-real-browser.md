---
id: T-002-02
title: "Tests: a person with an account signs in through a real browser"
type: test
status: ready
risk: low
depends_on: []
files:
  - "browser/sign-in.spec.ts"
skills:
  - test
contracts: []
requirements:
  - F-001-9
  - F-001-10
acceptance_criteria:
  - "AC-1: against next start in Chromium, a person whose account was created through POST /api/v1/accounts opens /account, enters that email and password, presses Sign in, and the page then shows 'Signed in as' with the account's display name"
  - "AC-2: after AC-1 the browser holds an hp_session cookie that is httpOnly, SameSite=Lax and Path=/, and opening / shows the signed-in home (the create action and the invitations link, not the signed-out sentence)"
  - "AC-3: a signed-out person who presses Create a plan on / reaches the account gate, signs in there with a valid account, and lands on /plans/new with the create form visible"
  - "AC-4: a sign-in with the right email and a wrong password leaves the person on /account, signed out, with the sign-in error copy visible and no hp_session cookie"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0010-browser-tests-with-playwright.md"
  - "decisions/ADR-0012-browser-test-ports-from-env.md"
  - "decisions/ADR-0017-test-ticket-builds-write-real-stack-tests.md"
---

Test-only; no product code. Nothing today proves a successful sign-in in a real browser; the 2026-11-18 walkthrough only created accounts. Copy the setup of `browser/create-and-invite.spec.ts`. Assert copy through `messages/en.json` keys, not hard-coded strings, so later copy changes (T-002-12) only need the catalog.
