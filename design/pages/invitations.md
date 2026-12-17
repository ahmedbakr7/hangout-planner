# Surface: Invitations

Who: a signed-in account that may have been invited in-app.
Spec: F-001-18, F-001-36, N-001-15, F-002-12, F-002-21, F-002-24, N-002-1, N-002-2.
A signed-out open is the account gate, then this surface. `[DECISION: decline-on-invitations]`.

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening invitations while the page is held.
2. Empty — reached by: an account with no invitations.
3. Loaded — reached by: invitations to a collecting plan (not joined), a joined plan, a locked plan and a cancelled plan.
4. Decline pending — reached by: pressing Decline while the request is held.
5. Declined — reached by: declining an invitation.
6. Error — reached by: the list request failing on purpose.

### Pending actions

| Action | Pending label |
|---|---|
| Decline | "Declining…" / "جاري الاعتذار…" |

## Loading

Header and row placeholders.

## Empty

"No invitations yet. When a friend invites your account, the plan shows here." / "لسه مفيش دعوات. لما صاحبك يدعي حسابك، الخطة هتظهر هنا." in `text-muted`. A way home when the account organizes plans.

## Loaded

One row per plan: title and "From {organizer}" / "من {organizer}". Opening a row follows spec-001 landing rules. A row the account has not joined, for a plan that is not locked or cancelled, also offers "Decline" / "اعتذر". A cancelled plan's row shows "Cancelled" / "اتلغت" in `text-muted` and opens the cancelled view (F-002-24).

## Decline pending

"Decline" shows "Declining…" and is disabled.

## Declined

The row shows "Declined" / "اعتذرت" in `text-muted`. Opening it still opens join; joining makes the organizer see "Accepted" (F-002-21).

## Error

"Your invitations could not be loaded." / "مقدرناش نحمّل دعواتك." in `danger` with "Retry". No rows from another account (N-001-15).
