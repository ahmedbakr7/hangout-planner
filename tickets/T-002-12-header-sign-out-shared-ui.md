---
id: T-002-12
title: "Header with sign-out, account page, and the shared pending, hint and cancelled pieces"
type: frontend
status: ready
risk: low
depends_on: [T-001-48, T-001-52, T-001-74, T-001-99, T-001-100, T-002-03]
files:
  - "src/components/site-header.tsx"
  - "src/components/pending-button.tsx"
  - "src/components/cancelled-notice.tsx"
  - "src/components/field-block.tsx"
  - "src/app/layout.tsx"
  - "src/components/account-gate.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#DELETE /api/v1/sessions"
  - "arch/CONTRACTS.md#GET /api/v1/me"
requirements:
  - F-002-7
  - F-002-8
  - F-002-9
  - F-002-10
  - F-002-11
  - N-002-1
  - N-002-2
acceptance_criteria:
  - "AC-1: signed in, every page's header shows the account display name and 'Sign out'; signed out, it shows 'Sign in' except on /account"
  - "AC-2: pressing Sign out sends DELETE /api/v1/sessions, shows 'Signing out…' disabled within 100 ms, then opens / signed out with 'You are signed out.' visible"
  - "AC-3: when DELETE /api/v1/sessions fails, the person stays signed in and sees 'Sign-out failed. Try again.' with Sign out enabled again"
  - "AC-4: /account signed in shows 'Signed in as {name}', Sign out and Go home, and no input field"
  - "AC-5: on the account gate, Email, Password and Display name each show the label and the hint or placeholder from design/pages/account.md, linked to the input by aria-describedby"
  - "AC-6: Sign in and Create account show 'Signing in…' / 'Creating account…' and are disabled while their request is pending"
  - "AC-7: browser/screens-account.spec.ts visits every ## state section of design/pages/account.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

Owns `site-header`, `pending-button` and `cancelled-notice`, and adds a `hint` prop to `field-block` (plan-002 Shared modules). Later UI tickets import them. The header sits in `src/app/layout.tsx` (DESIGN.md § Header).

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-account.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
