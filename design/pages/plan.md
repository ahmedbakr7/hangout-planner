# Surface: Organizer plan

Who: the organizing account.
Spec: F-001-15, F-001-16, F-001-21, F-001-24, F-001-27, F-001-37, F-001-38, N-001-5, N-001-13, N-001-15, F-002-10, F-002-11, F-002-12, F-002-16 through F-002-25, N-002-1, N-002-2.
`[DECISION: progress-organizer-only]`, `[DECISION: freeze-structure]`, `[DECISION: title-until-lock]`, `[DECISION: invite-until-lock]`, `[DECISION: cancel-not-delete]`, `[DECISION: cancel-is-final]`, `[DECISION: people-count]`. `[DECISION: collecting-hides-picks]` is replaced for counts only (F-002-19): who picked what stays hidden.

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening the plan while the page is held.
2. Collecting, no answers — reached by: a new plan.
3. Collecting, with answers — reached by: one answered guest, one in-progress guest, and three in-app invitations (one pending, one accepted, one declined).
4. Edit plan open — reached by: pressing Edit plan.
5. Link copied — reached by: pressing Copy join link.
6. Copy failed — reached by: denying clipboard permission, then Copy join link.
7. Blocked — reached by: threshold met with no budget fit (Google stub).
8. Proposed — reached by: threshold met with a proposal (Google stub).
9. Cancel dialog — reached by: pressing Cancel plan.
10. Cancel pending — reached by: confirming the dialog while the request is held.
11. Cancel failed — reached by: the cancel request failing on purpose.
12. Cancelled — reached by: a cancelled plan.
13. Error — reached by: the plan request failing on purpose.

### Field copy

Edit plan uses the create-plan field copy for the fields F-001-15 allows. A frozen field shows "This can no longer be changed." / "مينفعش يتغير دلوقتي." under it (N-001-13).

### Pending actions

| Action | Pending label |
|---|---|
| Save changes | "Saving…" / "جاري الحفظ…" |
| Raise budget | "Raising budget…" / "جاري رفع الميزانية…" |
| Retry | "Trying again…" / "بنحاول تاني…" |
| Cancel plan (dialog) | "Cancelling…" / "جاري الإلغاء…" |

## Loading

Header, title placeholder, status-card placeholder. No counts.

## Collecting, no answers

**Status** card: title, "Collecting answers" / "بنجمع الإجابات", timezone name, "0 of {people} people answered" / "0 من {people} جاوبوا", "A proposal starts when {threshold} have answered." / "الاقتراح هيبدأ لما {threshold} يجاوبوا.", "Copy join link" / "انسخ رابط الدعوة", "Invite" / "ادعُ", and the empty copy "No one has joined yet. Copy the join link and send it to friends." / "لسه محدش انضم. انسخ رابط الدعوة وابعته لأصحابك." in `text-muted`. Each step lists its options with "0 picked" / "0 اختاروه". "Cancel plan" / "الغِ الخطة" as a secondary `danger` text action at the end of the card.

**Edit plan**: a closed section below the card with "Edit plan" / "عدّل الخطة" (F-002-16).

## Collecting, with answers

As above, with "{answered} of {people} people answered", per-option "{count} picked", and:

- People: display name (with distinguisher when shared, N-001-5) and "Answered" / "جاوب" (`success`) or "In progress" / "لسه بيجاوب" (`warning`). No starting points, no individual picks.
- Invitations: each in-app invitation once, display name and "Pending" / "مستني" (`text-muted`), "Accepted" / "قبل" (`success`) or "Declined" / "اعتذر" (`warning`) (F-002-20).

## Edit plan open

The Edit plan section is open below the status card, with the fields F-001-15 allows for the current state and "Save changes" / "احفظ التعديلات". The status card is unchanged above it.

## Link copied

"Copy join link" reads "Link copied" / "اتنسخ الرابط" for 2 s (F-002-17).

## Copy failed

The link text is shown, selectable, with "Copy failed. Select the link and copy it." / "النسخ فشل. حدّد الرابط وانسخه." in `danger`.

## Blocked

Status card: "Needs attention" / "محتاجة تدخّل" (`danger`), the same counts, and a primary "Open proposal" / "افتح الاقتراح". Raise budget is available (F-001-38).

## Proposed

Status card: "Proposal ready" / "الاقتراح جاهز", the same counts, and a primary "Open proposal". Itinerary is not duplicated here.

## Cancel dialog

"Cancel this plan?" / "تلغي الخطة دي؟" and "Everyone in it will see that it is cancelled. This cannot be undone." / "كل اللي في الخطة هيشوفوا إنها اتلغت. مينفعش ترجع فيها." with "Cancel plan" / "الغِ الخطة" (`danger`) and "Keep plan" / "سيب الخطة" (F-002-22).

## Cancel pending

The dialog's "Cancel plan" shows "Cancelling…" and both buttons are disabled.

## Cancel failed

Dialog closed, plan unchanged, "The plan could not be cancelled. Try again." / "مقدرناش نلغي الخطة. حاول تاني." in `danger` (F-002-25).

## Cancelled

Title and "You cancelled this plan." / "إنت لغيت الخطة دي." in `text-muted`. No counts, copy link, invite, edit, retry or cancel (F-002-23). "Go home" / "الصفحة الرئيسية".

## Error

"This plan could not be loaded." / "مقدرناش نحمّل الخطة." in `danger` with "Retry" / "حاول تاني". No other plan's title, people or places (N-001-15).
