---
id: T-002-16
title: "Invite and invitations: statuses, decline, cancelled rows, hints and pending"
type: frontend
status: ready
risk: low
depends_on: [T-001-41, T-001-47, T-001-51, T-001-52, T-001-99, T-001-100, T-002-07, T-002-10, T-002-15]
files:
  - "src/components/invite-panel.tsx"
  - "src/app/invitations/page.tsx"
  - "src/app/plans/[planId]/invite/loading.tsx"
  - "src/app/invitations/loading.tsx"
  - "messages/en.json"
  - "messages/ar.json"
skills:
  - build
  - frontend-patterns
contracts:
  - "arch/CONTRACTS.md#GET /api/v1/plans/{planId}/invite"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/invitations"
  - "arch/CONTRACTS.md#GET /api/v1/invitations"
  - "arch/CONTRACTS.md#POST /api/v1/plans/{planId}/decline"
requirements:
  - F-002-10
  - F-002-11
  - F-002-12
  - F-002-20
  - F-002-21
  - F-002-24
  - N-002-2
acceptance_criteria:
  - "AC-1: the invite surface lists each invitation with Pending, Accepted or Declined, and its empty state reads 'No in-app invitations yet. Send one by email, or share the link.'"
  - "AC-2: the identifier field shows its label, placeholder and hint from design/pages/invite.md, and Send reads 'Sending…' and is disabled while pending"
  - "AC-3: on the invitations surface a row the account has not joined, for a plan that is not locked or cancelled, offers Decline; pressing it shows 'Declining…' then 'Declined' on that row"
  - "AC-4: a cancelled plan's invitations row shows 'Cancelled' and no Decline, and the invite surface for a cancelled plan shows 'You cancelled this plan.'"
  - "AC-5: the invitations empty state reads 'No invitations yet. When a friend invites your account, the plan shows here.'"
  - "AC-6: browser/screens-invite.spec.ts and browser/screens-invitations.spec.ts visit every ## state section of design/pages/invite.md and design/pages/invitations.md in en and ar at 390px and 1280px, assert each state's copy from messages/*.json, save each screenshot under .sdlc-run/screens/<ticket>/, and find no horizontal scroll"
source_intent: intent/intent-002-ux-polish.md
source_spec: design/spec-002-ux-polish.md
source_plan: arch/plan-002-ux-polish.md
source_adr:
  - "decisions/ADR-0002-shadcn-ui.md"
  - "decisions/ADR-0007-pages-load-on-the-server.md"
  - "decisions/ADR-0019-ui-tickets-prove-page-states-with-reviewed-screenshots.md"
---

Where the invitations list renders today, copy that file's pattern (`src/app/invitations/page.tsx`).

**ADR-0019.** This is a UI ticket. The test play writes `browser/screens-invite.spec.ts`, `browser/screens-invitations.spec.ts` (rule 2), using `browser/google-stub.mjs` or a request that fails on purpose for error states, never production. The reviewer runs them on the reviewed head, opens every PNG and fills a `## Screens` table (rule 4); any "no" blocks approval. Copy comes from the page file; add every new string to both `messages/en.json` and `messages/ar.json`.
