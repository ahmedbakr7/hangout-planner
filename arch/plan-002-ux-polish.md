---
id: plan-002
title: UX polish
status: accepted
accepted_by: ahmedbakr7
source_spec: design/spec-002-ux-polish.md
---

# Plan 002 — UX polish

Source: `design/spec-002-ux-polish.md` (accepted), `design/pages/*.md`, `design/DESIGN.md`, `arch/CONTRACTS.md` (slice 002 lines), ADR-0001, ADR-0002, ADR-0019, ADR-0020, ADR-0021.

Accepted 2026-12-17 by Ahmed Bakr (ahmedbakr7) through a blanket go-ahead in chat ("My subscription is about to run out so I want you to work to utilize it all, work without my approval go"); the lead's agent recorded it.

`/ticketize` writes one ticket per cut below (ids T-002-NN, same order). It does not merge cuts or invent a route. Paired unit tests sit beside the source file. Every UI ticket (ADR-0019 rule 1) also owes `browser/screens-<page>.spec.ts` for each page it touches, written by its test play, and a `## Screens` table in its review.

## Ticket cuts

| Cut | Ticket | Type | Risk | Depends | Lane |
|---|---|---|---|---|---|
| C01 place-search errors | T-002-01 | backend | low | — | standard |
| C02 sign-in in a real browser | T-002-02 | test | low | — | standard |
| C03 place-search UI states | T-002-03 | frontend | low | C01 | standard |
| C04 first-run walkthrough | T-002-04 | test | low | C03 | standard |
| C05 schema 0002 | T-002-05 | backend | medium | — | strict (`drizzle/**`) |
| C06 cancel route and guard | T-002-06 | backend | high | C05 | strict |
| C07 cancelled: opening, joins, invites | T-002-07 | backend | high | C06 | strict |
| C08 cancelled: response, search, proposal, confirmed | T-002-08 | backend | high | C06 | strict |
| C09 organizer counts and invite status | T-002-09 | backend | medium | C06 | standard |
| C10 decline and inbox | T-002-10 | backend | medium | C09 | standard |
| C11 join preview options | T-002-11 | backend | low | C07 | standard |
| C12 header, sign-out, account, shared UI pieces | T-002-12 | frontend | low | C03 | standard |
| C13 home | T-002-13 | frontend | low | C12, C09 | standard |
| C14 create form | T-002-14 | frontend | low | C13 | standard |
| C15 organizer plan page | T-002-15 | frontend | medium | C14, C06, C09 | standard |
| C16 invite and invitations | T-002-16 | frontend | low | C15, C10 | standard |
| C17 join page | T-002-17 | frontend | low | C16, C07, C11 | standard |
| C18 response page | T-002-18 | frontend | low | C17, C08 | standard |
| C19 proposal and confirmed | T-002-19 | frontend | low | C18, C08 | standard |
| C20 site icon | T-002-20 | frontend | low | — | standard |

C01 ships first and alone (intent-002 constraint). C02 is independent. Frontend cuts form one chain because each edits `messages/en.json` and `messages/ar.json`.

## Contracts

| Requirement | Contract (`arch/CONTRACTS.md`) | Cut |
|---|---|---|
| F-002-1 | `GET /api/v1/plans/{planId}/place-searches` | C03 |
| F-002-2 | `GET /api/v1/plans/{planId}/place-searches` (503), External Google | C01, C03 |
| F-002-3, F-002-4 | UI-only | C03 |
| F-002-5, F-002-6 | UI-only (`/account?next=`) | C13 |
| F-002-7, F-002-8, F-002-9 | `DELETE /api/v1/sessions`, UI-only | C12 |
| F-002-10, F-002-11, F-002-12 | UI-only | C12 (pieces), C13–C19 (each page) |
| F-002-13, F-002-14, F-002-15 | UI-only | C14 |
| F-002-16, F-002-17 | `GET /api/v1/plans/{planId}`, `GET /api/v1/plans/{planId}/invite` | C15 |
| F-002-18, F-002-19, F-002-20 | `GET /api/v1/plans/{planId}`, `GET /api/v1/plans`, `GET /api/v1/plans/{planId}/invite` | C09, C15, C16 |
| F-002-21 | `POST /api/v1/plans/{planId}/decline`, `GET /api/v1/invitations` | C10, C16 |
| F-002-22, F-002-25 | `POST /api/v1/plans/{planId}/cancel` | C06, C15, C19 |
| F-002-23 | `GET /api/v1/plans/{planId}`, `GET /api/v1/plans` | C06, C13, C15 |
| F-002-24 | CONTRACTS § Cancelled plans, opening, join token | C07, C08, C16–C19 |
| F-002-26 | `GET /api/v1/join/{token}` preview `steps` | C11, C17 |
| F-002-27, F-002-28 | UI-only | C18 |
| N-002-1, N-002-2 | UI-only | C12–C19 |
| N-002-3 | UI-only (site icon) | C20 |
| N-002-4 | UI-only | C04 |
| N-002-5 | External Google | C01 |

## Shared modules

| Module | Owner | Exposes |
|---|---|---|
| `src/server/plans/cancelled.ts` | T-002-06 | `isCancelled(state)`, `planCancelledError()` (409 `plan_cancelled`), `cancelledBody(plan)` (`{ title, organizer_display_name }`) |
| `src/server/invites/status.ts` | T-002-09 | `inviteStatus({ isParticipant, declinedAt })` → `pending` / `accepted` / `declined`, `peopleCount(...)` |
| `src/server/google/places.ts` (extended) | T-002-01 | `GoogleUpstreamError` with `call`, `httpStatus`, `googleStatus`, `reasons`; one `logGoogleFailure` |
| `src/components/pending-button.tsx` | T-002-12 | `PendingButton` (label, pendingLabel, pending): spinner, `disabled`, `aria-busy` |
| `src/components/field-block.tsx` (extended) | T-002-12 | a `hint` prop rendered under the label in `text-muted`, linked by `aria-describedby` |
| `src/components/site-header.tsx` | T-002-12 | the header in `design/DESIGN.md` § Header |
| `src/components/cancelled-notice.tsx` | T-002-12 | "This plan was cancelled by {organizer}." / "You cancelled this plan." |
| `src/components/cancel-plan-dialog.tsx` | T-002-15 | the cancel dialog: native `<dialog>` with `showModal()`, composed from `Card` and `Button`; no new package |
| `src/server/plans/edit-rules.ts` (extended) | T-002-06 | `PLAN_STATES` gains `cancelled`; `editableFor` freezes everything when cancelled |

## File map

| Cut | Creates or edits |
|---|---|
| C01 | `src/server/google/places.ts`, `src/server/response/place-search.ts`, `src/server/response/google.ts`, `src/app/api/v1/plans/[planId]/place-searches/route.ts` |
| C02 | `browser/sign-in.spec.ts` |
| C03 | `src/components/response-form.tsx`, `messages/en.json`, `messages/ar.json` |
| C04 | `browser/first-run.spec.ts` |
| C05 | `drizzle/0002_cancel_and_decline.sql`, `src/server/db/schema.ts`, `src/server/db/test-schema.ts` |
| C06 | `src/server/plans/cancelled.ts`, `src/server/plans/cancel.ts`, `src/app/api/v1/plans/[planId]/cancel/route.ts`, `src/server/plans/edit-rules.ts`, `src/server/plans/http.ts`, `src/server/http/errors.ts` |
| C07 | `src/server/join/open.ts`, `src/app/api/v1/plans/[planId]/opening/route.ts`, `src/app/api/v1/join/[token]/route.ts`, `src/app/api/v1/plans/[planId]/join/route.ts`, `src/server/invites/send.ts`, `src/app/api/v1/plans/[planId]/invite/route.ts` |
| C08 | `src/app/api/v1/plans/[planId]/response/route.ts`, `src/app/api/v1/plans/[planId]/place-searches/route.ts`, `src/app/api/v1/plans/[planId]/proposal/route.ts`, `src/app/api/v1/plans/[planId]/proposal-attempts/route.ts`, `src/app/api/v1/plans/[planId]/steps/[stepId]/swap/route.ts`, `src/app/api/v1/plans/[planId]/steps/[stepId]/signal/route.ts`, `src/app/api/v1/plans/[planId]/lock/route.ts`, `src/app/api/v1/plans/[planId]/confirmed/route.ts` |
| C09 | `src/server/invites/status.ts`, `src/server/invites/sent.ts`, `src/server/plans/views.ts`, `src/server/plans/http.ts`, `src/app/api/v1/plans/route.ts` |
| C10 | `src/server/invites/decline.ts`, `src/app/api/v1/plans/[planId]/decline/route.ts`, `src/server/invites/inbox.ts`, `src/app/api/v1/invitations/route.ts` |
| C11 | `src/server/join/open.ts` |
| C12 | `src/components/site-header.tsx`, `src/components/pending-button.tsx`, `src/components/cancelled-notice.tsx`, `src/components/field-block.tsx`, `src/app/layout.tsx`, `src/components/account-gate.tsx`, `messages/en.json`, `messages/ar.json` |
| C13 | `src/app/page.tsx`, `src/components/home-list.tsx`, `src/app/loading.tsx`, `messages/en.json`, `messages/ar.json` |
| C14 | `src/components/create-form.tsx`, `src/app/plans/new/loading.tsx`, `messages/en.json`, `messages/ar.json` |
| C15 | `src/components/organizer-plan.tsx`, `src/components/cancel-plan-dialog.tsx`, `src/app/plans/[planId]/loading.tsx`, `messages/en.json`, `messages/ar.json` |
| C16 | `src/components/invite-panel.tsx`, `src/app/invitations/page.tsx`, `src/app/plans/[planId]/invite/loading.tsx`, `src/app/invitations/loading.tsx`, `messages/en.json`, `messages/ar.json` |
| C17 | `src/components/join-panel.tsx`, `src/app/join/[token]/page.tsx`, `messages/en.json`, `messages/ar.json` |
| C18 | `src/components/response-form.tsx`, `src/app/plans/[planId]/respond/loading.tsx`, `messages/en.json`, `messages/ar.json` |
| C19 | `src/components/proposal-view.tsx`, `src/components/confirmed-view.tsx`, `src/app/plans/[planId]/proposal/loading.tsx`, `src/app/plans/[planId]/confirmed/loading.tsx`, `messages/en.json`, `messages/ar.json` |
| C20 | `src/app/favicon.ico` |

`loading.tsx` files follow Next's app-directory convention and render the page file's Loading state; no example exists in the repo yet, so C13 creates the first and later cuts copy it.

## Test strategy

- Unit and handler tests beside each file, as in plan-001. Every backend cut adds a cancelled case to each route it touches (409 `plan_cancelled`; stranger still 404).
- C01: handler tests feed the fake Google client a 403 body with `error.status: "PERMISSION_DENIED"` and a `API_KEY_HTTP_REFERRER_BLOCKED` reason, and a network failure; they assert the 503 envelope's `message` and the one log line, and that neither contains the key.
- C05: a test applies every `drizzle/*.sql` file twice to a fresh schema with no error (ADR-0020 rule 2).
- UI cuts: test play writes `browser/screens-<page>.spec.ts` (ADR-0019 rule 2) against `next start` with `browser/google-stub.mjs`; reviewer fills `## Screens`.
- C02 and C04 are `type: test`: their build writes the browser specs (ADR-0017).
- No test calls Google.

## Rollback

- C01–C04 and C12–C20 change no schema: revert the merge.
- C05: `0002` only adds an enum value and two nullable columns, so older code runs on the new schema (ADR-0020 rule 3). Do not drop them on rollback.
- C06–C11: revert the merge. A plan already `cancelled` stays cancelled in the database; older code does not know the value, so before reverting C06 the lead lists cancelled plans and decides with Ahmed.
- Production: run `drizzle/0002_cancel_and_decline.sql` on Neon before deploying C05 (ADR-0020 rule 6).

## Skills future tickets load

| Tickets | Load |
|---|---|
| C01, C05–C11 | `build`, `skills/backend-patterns`, the ticket, `arch/CONTRACTS.md`, ADR-0001, ADR-0020/ADR-0021 where named |
| C03, C12–C20 | `build`, `skills/frontend-patterns`, the ticket, `arch/CONTRACTS.md`, `design/DESIGN.md`, the page files, ADR-0002, ADR-0019 |
| C02, C04 | `test`, the ticket, ADR-0010, ADR-0017, ADR-0019 |
