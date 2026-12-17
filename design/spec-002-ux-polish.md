---
id: spec-002
title: UX polish — a first-time user can finish the loop and the app looks finished
status: accepted
accepted_by: ahmedbakr7
source_intent: intent/intent-002-ux-polish.md
---

# Spec 002 — UX polish

Accepted source: `intent/intent-002-ux-polish.md`. Accepted 2026-12-17 by Ahmed Bakr (ahmedbakr7) through a blanket go-ahead in chat ("My subscription is about to run out so I want you to work to utilize it all, work without my approval go"). The lead's agent recorded it.

This slice fixes and polishes the spec-001 loop. It adds no new product capability except the three intent-002 named: cancel a plan, per-option pick counts, and invite status. Every other requirement of `design/spec-001-core-plan-loop.md` stands unless a requirement below names it as replaced.

This spec defines no endpoint, payload, table or screen address. Those are `/architect`'s (`arch/CONTRACTS.md`).

## Terms

- **Cancelled** — a fifth plan state, after `collecting`, `blocked`, `proposed` and `locked` (intent-002 decision 1). A cancelled plan stays readable as cancelled. It never leaves that state.
- **People in the plan** — joined participants plus in-app invitees whose invitation is pending. Declined invitees are not counted.
- **Invite status** — for each in-app invitation: `pending` (invited, not joined, not declined), `accepted` (the invited account joined the plan), `declined` (the invited account declined).
- **Pick count** — for one option of one step, the number of answered participants whose complete response chose that option.
- **Pending action** — an action that waits for the server. While it waits, its control shows a pending label and cannot be pressed again.

## Surfaces

Same surfaces as spec-001 (`design/pages/*.md`). Every page file now lists its states as `##` sections, with a "Screens (ADR-0019)" list at the top, so each UI ticket's `browser/screens-<page>.spec.ts` can visit every state in `en` and `ar` at 390px and 1280px. The header is shared chrome, specified in `design/DESIGN.md` § Header, and appears in every page's states.

## Requirements

### Place search (ships first, on its own)

- **F-002-1** On the response surface, a participant types at least 2 characters and presses Search. Up to 5 results appear, each with the place name and its address line. Choosing one and pressing "Confirm this place" shows "Starting place: {name}". A complete save then counts the participant as answered.
- **F-002-2** When place search fails, the response surface shows "Place search is not working right now. Try again in a minute. Your other answers are kept." in `danger`, with a "Try again" action. Every entered value stays. The text "A data source is unavailable" never appears on this surface.
- **F-002-3** When place search returns no results, the surface shows "No places match “{query}”. Try a nearby area or landmark." in `text-muted`. It is not an error.
- **F-002-4** While a place search runs, the Search button reads "Searching…" and cannot be pressed.

### Home and sign-in

- **F-002-5** The signed-out home shows, in the first screen at 390×844 and at 1280×800: the product name; the line "Plan a night out with friends. Everyone answers once; the app finds a time and places that fit the budget and are fair on travel."; three numbered steps ("Create a plan with times, a budget and stops." / "Share the link. Friends answer in a minute, no account needed." / "Get one time and one place per stop, then lock it."); a primary "Create a plan" action; a secondary "Sign in" action; and "Got an invite link? Open it to join."
- **F-002-6** "Sign in" on the signed-out home opens the account gate in sign-in mode. After success it opens the signed-in home. "Create a plan" keeps the spec-001 behaviour (F-001-9).
- **F-002-7** Every surface has the header in `design/DESIGN.md` § Header. Signed in, it shows the account display name and "Sign out". Signed out, it shows "Sign in", except on the account gate itself.
- **F-002-8** "Sign out" ends the session and opens the signed-out home with the notice "You are signed out." in `text-muted`. While it waits, the control reads "Signing out…". If sign-out fails, the person stays signed in and sees "Sign-out failed. Try again." in `danger`.
- **F-002-9** The account surface, signed in, shows "Signed in as {name}", "Sign out" and "Go home". It offers no profile, name or password editing (intent-002 decision 2).

### Fields, progress and empty states

- **F-002-10** Every input on the account gate, create, organizer plan edit, invite, join and response surfaces has a visible label and a hint or placeholder. The exact copy is in each page file's "Field copy" table.
- **F-002-11** Every pending action named in a page file's "Pending actions" table shows its pending label and is disabled until the server answers. On failure the control returns to its normal label and the page's error state shows.
- **F-002-12** Every empty state names the next action, with the copy in its page file. Empty copy uses `text-muted`, never `danger`.

### Create

- **F-002-13** The create form's timezone is Africa/Cairo when it opens, whatever the browser's zone, and stays editable. This replaces the "fills the timezone from the organizer's environment" clause of F-001-13.
- **F-002-14** Under the threshold field the form shows "We suggest a time and places once this many friends have answered. Pick a number you expect to reach." Under the timezone it shows "All plan times use this zone."
- **F-002-15** A new step shows exactly 2 option fields and an "Add option" action. "Add option" adds one field, up to 4; at 4 it is absent. Each field beyond the second has "Remove option". No empty slot is shown beyond the fields the organizer added. Validation stays F-001-12 (2 to 4 non-blank labels).

### Organizer plan

- **F-002-16** The organizer plan surface has two separate sections: **Status** first (state, counts, pick counts, people, copy join link, actions) and **Edit plan** second, closed by default and opened with "Edit plan". Edit controls never sit inside the status block.
- **F-002-17** The status section has "Copy join link". After a successful copy it reads "Link copied" within 1 s. If copying fails it shows the link text and "Copy failed. Select the link and copy it." in `danger`. Not shown while `cancelled`.
- **F-002-18** The status section shows "{answered} of {people} people answered" (Terms: people in the plan) and, while `collecting`, "A proposal starts when {threshold} have answered." It replaces "{answered} answered of {threshold}".
- **F-002-19** For each step, in step order, the status section lists each option label with its pick count ("{count} picked"). Who picked what stays hidden. This replaces `[DECISION: collecting-hides-picks]` for counts only.
- **F-002-20** The status section lists each in-app invitation once with the invitee display name and one status: "Pending" (`text-muted`), "Accepted" (`success`) or "Declined" (`warning`). Participants who joined by link appear in the people list only.
- **F-002-21** On the invitations surface, a row whose plan is not locked or cancelled and that the account has not joined offers "Decline". After a decline the row shows "Declined" and the organizer's invite status for that account is `declined`. Joining the plan later makes it `accepted`.

### Cancel

- **F-002-22** The organizer can cancel a plan in `collecting`, `blocked`, `proposed` or `locked`, from the organizer plan surface (or the confirmed surface when `locked`), with "Cancel plan". A dialog asks "Cancel this plan? Everyone in it will see that it is cancelled. This cannot be undone." with "Cancel plan" (`danger`) and "Keep plan". Only "Cancel plan" in the dialog cancels.
- **F-002-23** A cancelled plan shows the organizer its title and "You cancelled this plan." Every edit, invite, retry, swap, lock, signal and copy-link control is absent. Its home row shows the state "cancelled" in `text-muted`.
- **F-002-24** Anyone else who opens a cancelled plan, by link, invitation row, response, proposal or confirmed surface, sees its title and "This plan was cancelled by {organizer}." Nothing else of the plan is shown, and no join or answer action is offered. An invitations row for it shows "Cancelled" with no Decline.
- **F-002-25** If cancelling fails, the dialog closes, the plan is unchanged and the surface shows "The plan could not be cancelled. Try again." in `danger`.

### Join and guest

- **F-002-26** The join preview shows each step's name followed by its option labels, in order. This replaces the option-label clause of N-001-18 for the join surface only; answered count, threshold, other people's statuses and starting points stay absent.
- **F-002-27** After a complete save, the response surface shows "What happens next": "Your answers are saved. When enough friends have answered, this page shows the suggested plan." and "To come back, open the same invite link in this browser." A participant who joined with an account also sees "Or sign in on any device and open Invitations." Every save keeps the fields editable (F-001-23 stands).
- **F-002-28** After an incomplete save, the surface shows "Saved, but not complete yet. Still missing: {fields}." listing each missing part by its label.

### Non-functional

- **N-002-1** Each pending label appears within 100 ms of the press, measured in the browser test.
- **N-002-2** Every new string exists in `en` and `ar`. Arabic renders RTL. At 390px and 1280px widths no surface scrolls horizontally and no text is clipped.
- **N-002-3** The browser tab shows the product icon on every surface. The site icon request answers 200 with an image, never 404.
- **N-002-4** A first-run walkthrough (ADR-0019 rule 5) passes on main: signed-out home → create account → create plan → open the join link as a guest → search and confirm a start → save → the organizer sees "1 of 1 people answered".
- **N-002-5** Place-search failures are logged on the server with Google's HTTP status and error reason, never the key (intent-002 decision 5).

## Decisions

- **[DECISION: intent-002]** Scope, constraints and out-of-scope list.
- **[DECISION: ADR-0019]** Each page file lists its states as `##` sections; each UI ticket screenshots them in `en` and `ar` at 390px and 1280px and the reviewer fills a `## Screens` table.
- **[DECISION: cancel-not-delete]** Intent-002 asks for "delete or cancel" and decision 1 adds a plan state. This slice ships one action, cancel, which adds `cancelled`. No hard delete. Lead judgement recorded 2026-12-17 under the blanket go-ahead; a later intent can add delete.
- **[DECISION: cancel-is-final]** A cancelled plan cannot be reopened.
- **[DECISION: people-count]** "People in the plan" counts joined participants plus pending in-app invitees (Terms).
- **[DECISION: decline-on-invitations]** Declined invite status needs a decline action; it lives on the invitations row (F-002-21). Link joiners have no invite status.
- **[DECISION: cairo-default]** Africa/Cairo default timezone (intent-002 outcome).
- Spec-001 decisions stand unless replaced above: `collecting-hides-picks` (counts now shown, picks still hidden), N-001-18 (join shows options), F-001-13 (timezone default).

## Open

None.

## Out of scope

From intent-002, unchanged: editing display name or password; chat or comments; notifications; map images or pickers; plan description or location fields; new proposal logic; native apps, a marketing site, analytics; a kit-level visual check.

## Hand-off

Next: `/architect` for the cancelled state, pick counts, invite status and decline (CONTRACTS changes, strict lane). The place-search fix needs no contract change and is ticketed first.
