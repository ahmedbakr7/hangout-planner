# Surface: Confirmed

Who: anyone who opens the plan while `locked` — joined participants, the organizer, a share link, or an invitations row.
Spec: F-002-22, F-002-24, F-002-25, N-002-2, F-001-35, F-001-36, N-001-11, N-001-12, N-001-15, N-001-16.
`[DECISION: confirmed-is-outing]`, `[DECISION: start-private]`.

Direction follows the UI language (`design/DESIGN.md`). Every state shows the header (`design/DESIGN.md` § Header). Copy is English / Arabic, carried by `messages/*.json`.

### Screens (ADR-0019)

`browser/screens-confirmed.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening a locked plan while the page is held.
2. Empty — reached by: opening a plan before lock (shows that person's current surface).
3. Error — reached by: the load failing on purpose; a response write while locked.
4. Loaded — reached by: a locked plan as the organizer and as a participant.
5. Cancel dialog — reached by: the organizer pressing Cancel plan.
6. Cancel failed — reached by: the cancel request failing on purpose.
7. Cancelled — reached by: a plan cancelled after lock, opened by a participant.

### Pending actions

| Action | Pending label |
|---|---|
| Cancel plan (dialog) | "Cancelling…" / "جاري الإلغاء…" |

## Loading

Header, a title placeholder and one placeholder row per step.

## Empty

Before lock, this surface is absent. Opening it shows the current surface for that person and state: organizer plan, response, or proposal. No confirmed module, no lock badge, no empty itinerary.

## Error

The locked plan failed to load. `danger` and retry. Another plan's title and places are absent (N-001-15).

A response write, swap, signal change, or structural edit while locked reports failure and the outing stays as locked (N-001-12).

## Loaded

State `locked`, role `success`. Authored title. The locked time with the timezone name. Steps in order: place name, per-person amount with the plan currency. Travel duration between consecutive places. Cohort display names, with distinguishers when names collide.

Omitted: starting points, option labels, like and dislike counts, swap, response fields, budget editing, threshold, invite send, and unlock.

The share link and an invitations row for this plan open this surface directly. No native install step.

Organizer only: "Cancel plan" / "الغِ الخطة" as a secondary `danger` text action at the end (F-002-22).

## Cancel dialog

Same dialog and copy as the organizer plan surface's Cancel dialog. While it waits, its "Cancel plan" shows "Cancelling…".

## Cancel failed

Dialog closed, outing unchanged, "The plan could not be cancelled. Try again." / "مقدرناش نلغي الخطة. حاول تاني." in `danger`.

## Cancelled

Title and "This plan was cancelled by {organizer}." / "{organizer} لغى الخطة دي."; the organizer sees "You cancelled this plan." / "إنت لغيت الخطة دي.". No time, places or cohort (F-002-23, F-002-24).
