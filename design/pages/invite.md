# Surface: Invite

Who: the organizing account, while the plan is `collecting`, `blocked` or `proposed`.
Spec: F-001-16, F-001-17, F-001-18, F-001-19, N-001-19, F-002-10, F-002-11, F-002-12, F-002-17, F-002-20, F-002-24.
`[DECISION: stable-link]`, `[DECISION: invite-until-lock]`, `[DECISION: invite-by-email]`. At `locked` the link opens the confirmed surface; at `cancelled` this surface shows the Cancelled state.

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening invite while the page is held.
2. Empty — reached by: a plan with no in-app invitations.
3. Pending — reached by: sending while the request is held.
4. Loaded — reached by: three invitations, one pending, one accepted, one declined.
5. Error, send failed — reached by: an email with no account.
6. Error, copy failed — reached by: denying clipboard permission.
7. Cancelled — reached by: a cancelled plan.
8. Error — reached by: the plan request failing on purpose.

### Field copy

| Field | Label | Hint or placeholder |
|---|---|---|
| Identifier | "Friend's account email" / "إيميل حساب صاحبك" | placeholder "friend@example.com"; hint "They need an account already. Anyone else can use the link." / "لازم يكون عنده حساب. أي حد تاني يقدر يستخدم الرابط." |

### Pending actions

| Action | Pending label |
|---|---|
| Send invitation | "Sending…" / "جاري الإرسال…" |

## Loading

Header, link-row placeholder, field placeholder.

## Empty

Link text with "Copy join link"; the identifier field; "No in-app invitations yet. Send one by email, or share the link." / "لسه مفيش دعوات. ابعت واحدة بالإيميل، أو شارك الرابط." in `text-muted`.

## Pending

"Send" shows "Sending…" and is disabled; the field keeps its value.

## Loaded

The link and its copy control. Each invitation once with display name and "Pending", "Accepted" or "Declined", same copy and roles as the organizer plan surface (F-002-20). Sending again to an invited account keeps one row (F-001-18).

## Error, send failed

"No account uses that email. Share the link instead." / "مفيش حساب بالإيميل ده. شارك الرابط بدل كده." or "The invitation could not be sent. Try again." / "مقدرناش نبعت الدعوة. حاول تاني." inline in `danger`. No new row. The link stays usable.

## Error, copy failed

"Copy failed. Select the link and copy it." in `danger`; the link text stays visible (N-001-19).

## Cancelled

Title and "You cancelled this plan." No link, field or list.

## Error

"This plan could not be loaded." in `danger` with "Retry". No other plan's link.
