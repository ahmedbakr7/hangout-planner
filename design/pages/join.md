# Surface: Join

Who: a person opening a share link or an invitation who has not joined, while the plan is not locked.
Spec: F-001-10, F-001-11, F-001-39, N-001-3, N-001-17, N-001-18, N-001-20, F-002-10, F-002-11, F-002-24, F-002-26, N-002-1, N-002-2.
`[DECISION: join-to-see-itinerary]`, `[DECISION: anonymous-this-session]`. N-001-18 is replaced for option labels only (F-002-26). While `locked`, open shows the confirmed surface.

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening the link while the request is held (ADR-0008, client load).
2. Preview — reached by: a valid link to a collecting plan with two steps of two and three options.
3. Without an account — reached by: pressing Join without an account.
4. Pending — reached by: submitting a name while the request is held.
5. Error, name required — reached by: submitting a blank name.
6. Error, join failed — reached by: the join request failing on purpose.
7. Error, unknown link — reached by: a link that resolves to no plan.
8. Cancelled — reached by: the link of a cancelled plan.

### Field copy

| Field | Label | Hint or placeholder |
|---|---|---|
| Display name | "Your name" / "اسمك" | placeholder "Nour"/"نور"; hint "People in this plan see this name." / "اللي في الخطة هيشوفوا الاسم ده." |

### Pending actions

| Action | Pending label |
|---|---|
| Join without an account | "Joining…" / "جاري الانضمام…" |
| Join with an account | "Joining…" / "جاري الانضمام…" |

## Loading

Header and a preview-card placeholder.

## Preview

Title, "Organized by {name}", timezone name, day windows, per-person budget with currency, and each step's name followed by its option labels in order (F-002-26). Answered count, threshold, other people and starting points are absent. Actions: "Join with an account" and "Join without an account".

## Without an account

The name field with its copy and "Join" (primary). No password field.

## Pending

The pressed action shows "Joining…" and is disabled.

## Error, name required

"Enter a display name." / "اكتب اسم." under the field. No participant is created.

## Error, join failed

"Join did not succeed. Try again." / "الانضمام منجحش. حاول تاني." in `danger`. Still not a participant (N-001-3). Both actions remain.

## Error, unknown link

"This link does not open a plan. Ask the organizer for a new one." / "الرابط ده مش بيفتح خطة. اطلب رابط جديد من المنظّم." in `danger`. No title, form or list.

## Cancelled

Title and "This plan was cancelled by {organizer}." / "{organizer} لغى الخطة دي." No preview details and no join action (F-002-24).
