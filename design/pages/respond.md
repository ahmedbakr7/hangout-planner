# Surface: Response

Who: a joined participant while the plan is `collecting` or `blocked`.
Spec: F-001-3, F-001-8, F-001-20, F-001-21, F-001-22, F-001-23, N-001-6, N-001-7, N-001-17, N-001-18, F-002-1, F-002-2, F-002-3, F-002-4, F-002-10, F-002-11, F-002-24, F-002-27, F-002-28, N-002-1, N-002-2, N-002-5.
`[DECISION: free-subrange]`, `[DECISION: single-preference]`, `[DECISION: start-by-search]`, `[DECISION: start-private]`, `[DECISION: answers-editable-until-proposed]`, `[DECISION: organizer-not-in-cohort]`. While `proposed` the proposal surface opens; while `locked` the confirmed surface.

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening the response while the page is held.
2. Empty — reached by: a guest who just joined.
3. Searching — reached by: Search while the Google stub holds the request.
4. Search results — reached by: a query the Google stub answers with 3 places.
5. No results — reached by: a query the Google stub answers with none.
6. Search failed — reached by: a query the Google stub answers with an error.
7. Start confirmed — reached by: confirming a result.
8. Saving — reached by: Save while the request is held.
9. Saved, incomplete — reached by: saving with no start.
10. Saved, complete — reached by: saving every part (guest; then the account variant).
11. Error, save failed — reached by: the save request failing on purpose.
12. Cancelled — reached by: a cancelled plan.

### Field copy

| Field | Label | Hint or placeholder |
|---|---|---|
| Window busy/free | "Busy" / "مش فاضي", "Free" / "فاضي" | hint "Mark each day you can make." / "علّم كل يوم تقدر تيجي فيه." |
| Earliest | "From" / "من" | hint "Earliest you can start, plan time." / "أبكر وقت تقدر تبدأ فيه، بتوقيت الخطة." |
| Latest | "Until" / "لحد" | hint "Latest you can stay, plan time." / "آخر وقت تقدر تفضل فيه، بتوقيت الخطة." |
| Starting place | "Approximate starting place" / "مكان انطلاقك التقريبي" | placeholder "Area or landmark, e.g. Maadi" / "منطقة أو معلم، مثلاً المعادي"; hint "Only used to keep travel fair. Others do not see it." / "بنستخدمه بس علشان المشوار يبقى عادل. محدش تاني بيشوفه." |
| Step choice | step name | hint "Pick the one you prefer." / "اختار اللي تفضّله." |

### Pending actions

| Action | Pending label |
|---|---|
| Search | "Searching…" / "جاري البحث…" |
| Save | "Saving…" / "جاري الحفظ…" |

## Loading

Header and placeholders for windows, start and steps.

## Empty

Nothing saved. Each window unanswered. Start unset. Each step shows its name and labels, none selected. Budget and currency as context. Answered count, threshold, other people and starting points are absent (N-001-18).

## Searching

"Search" shows "Searching…" and is disabled (F-002-4).

## Search results

Up to 5 results, each place name and address line, and "Confirm this place" / "أكّد المكان ده" (F-002-1).

## No results

"No places match “{query}”. Try a nearby area or landmark." / "مفيش أماكن مطابقة لـ“{query}”. جرّب منطقة أو معلم قريب." in `text-muted` (F-002-3).

## Search failed

"Place search is not working right now. Try again in a minute. Your other answers are kept." / "البحث عن الأماكن مش شغال دلوقتي. حاول كمان دقيقة. باقي إجاباتك محفوظة." in `danger` with "Try again" / "حاول تاني". Entered values stay (F-002-2).

## Start confirmed

"Starting place: {name}" / "مكان الانطلاق: {name}" with "Change" / "غيّر".

## Saving

"Save" shows "Saving…" and is disabled.

## Saved, incomplete

"Saved, but not complete yet. Still missing: {fields}." / "اتحفظ، بس لسه ناقص: {fields}." with each missing part named by its label (F-002-28). Status for the organizer is in progress.

## Saved, complete

"What happens next" / "إيه اللي جاي": "Your answers are saved. When enough friends have answered, this page shows the suggested plan." / "إجاباتك اتحفظت. لما عدد كفاية من أصحابك يجاوبوا، الصفحة دي هتعرض الخطة المقترحة." and "To come back, open the same invite link in this browser." / "علشان ترجع، افتح نفس رابط الدعوة من المتصفح ده." A participant with an account also sees "Or sign in on any device and open Invitations." / "أو سجّل دخول من أي جهاز وافتح الدعوات." Fields stay editable (F-002-27).

## Error, save failed

"Answers could not be saved. Your entries are kept." / "مقدرناش نحفظ الإجابات. اللي كتبته لسه موجود." in `danger`. Count unchanged (N-001-6). Invalid fields are named as in N-001-7.

## Cancelled

Title and "This plan was cancelled by {organizer}." / "{organizer} لغى الخطة دي." No fields, no save (F-002-24).
