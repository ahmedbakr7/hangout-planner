---
id: ADR-0021
title: Cancelled is a fifth, final plan state checked before every other conflict
status: accepted
accepted_by: ahmedbakr7
---

# ADR-0021: Cancelled is a fifth, final plan state checked before every other conflict

- Status: accepted. Accepted 2026-12-17 by Ahmed Bakr (ahmedbakr7) through a blanket go-ahead in chat ("My subscription is about to run out so I want you to work to utilize it all, work without my approval go"); the lead's agent recorded it.
- Date: 2026-12-17
- Source: lead, `/architect` for slice 002. intent-002 decision 1 ("It adds a plan state"); spec-002 `[DECISION: cancel-not-delete]` and `[DECISION: cancel-is-final]`.
- Supersedes: none
- Amends: spec-001 `[DECISION: four-plan-states]` (a fifth state); CONTRACTS § Tables "No delete route" stays true.

## Context

intent-002 asks that an organizer can delete or cancel a plan and that the people in it can tell it is cancelled. spec-002 chose one action, cancel. Every route today branches on four states, and `plan_locked` is the usual write conflict.

## Decision

1. `cancelled` is a fifth value of `plan_state`. `POST /api/v1/plans/{planId}/cancel` moves `collecting`, `blocked`, `proposed` or `locked` to it. No route leaves it. No row is deleted.
2. After authz, every route checks `cancelled` first and answers 409 `plan_cancelled` (writes and the participant reads listed in CONTRACTS § Cancelled plans). Strangers still get 404, so cancel reveals nothing new.
3. The organizer plan read answers 200 with `state: "cancelled"` and nothing editable. Opening and join-token reads answer `next: "cancelled"` with only the title and organizer name.
4. Cancel takes the same attempt lock as a proposal attempt (ADR-0004): while an attempt runs, cancel answers 409 `attempt_in_progress`, so an attempt never writes a proposal onto a cancelled plan.
5. One shared guard owns rule 2 (`src/server/plans/cancelled.ts`, plan-002 Shared modules). Handlers call it; they do not re-check the state themselves.

## Consequences

- Every existing route gains one 409. Their tests need a cancelled case.
- A plan cannot be reopened. If that is needed later, it is a new ADR and a new route.
- Hard delete stays out of scope; a later intent can add it.
