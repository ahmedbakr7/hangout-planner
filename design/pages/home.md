# Surface: Home

Who: anyone. Signed out: a first-time visitor or a returning user. Signed in: the account, for the plans it organizes.
Spec: F-001-1, F-001-2, F-001-4, F-001-37, N-001-1, N-001-14, N-001-16, F-002-5, F-002-6, F-002-7, F-002-8, F-002-12, F-002-23, N-002-2, N-002-3.
`[DECISION: home-organizer-plans]`. Plans the account only joined are reopened from an invitation or a link, not from this list.

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening home while the list request is held.
2. Signed out — reached by: opening home with no session cookie.
3. Signed out after sign-out — reached by: pressing Sign out in the header while signed in.
4. Signed in, no plans — reached by: a new account with no plans.
5. Signed in, plans — reached by: an account that organizes one plan in each of collecting, blocked, proposed and locked.
6. Signed in, cancelled plan row — reached by: an account with one cancelled plan.
7. Error — reached by: the plan list request failing on purpose.

## Loading

Header, then three row-shaped placeholders (`bg-muted`) where the list will be. No empty copy, no error copy.

## Signed out

One screen, no scrolling needed at 390×844 or 1280×800 (F-002-5):

- Product name as the page heading.
- "Plan a night out with friends. Everyone answers once; the app finds a time and places that fit the budget and are fair on travel." / "خطّط لخروجة مع أصحابك. كل واحد يجاوب مرة واحدة، والتطبيق يلاقي وقتاً وأماكن تناسب الميزانية وعادلة في المشوار."
- Three numbered steps:
  1. "Create a plan with times, a budget and stops." / "اعمل خطة فيها المواعيد والميزانية والمحطات."
  2. "Share the link. Friends answer in a minute, no account needed." / "شارك الرابط. أصحابك يجاوبوا في دقيقة، من غير حساب."
  3. "Get one time and one place per stop, then lock it." / "خد وقتاً واحداً ومكاناً لكل محطة، وبعدين ثبّت الخطة."
- Primary: "Create a plan" / "اعمل خطة" (opens the account gate, then create; F-001-9).
- Secondary: "Sign in" / "تسجيل الدخول" (opens the account gate in sign-in mode; F-002-6).
- `text-muted`: "Got an invite link? Open it to join." / "معاك رابط دعوة؟ افتحه علشان تنضم."

No plan rows.

## Signed out after sign-out

The Signed out state plus a notice above the heading: "You are signed out." / "تم تسجيل خروجك." in `text-muted` (F-002-8).

## Signed in, no plans

"Create a plan" (primary), a way to Invitations, and the empty copy "No plans yet. Create one and share the link with friends." / "لسه مفيش خطط. اعمل واحدة وشارك الرابط مع أصحابك." in `text-muted`.

## Signed in, plans

One row per organized plan: the title as authored, "{answered} of {people} people answered" / "{answered} من {people} جاوبوا", and one state label. `collecting`, `blocked` and `proposed` open the organizer plan surface; `locked` opens the confirmed surface and uses `success`; `blocked` uses `danger`. No row shows another account's plan.

State labels: collecting "Collecting answers" / "بنجمع الإجابات"; blocked "Needs attention" / "محتاجة تدخّل"; proposed "Proposal ready" / "الاقتراح جاهز"; locked "Locked" / "متثبتة".

## Signed in, cancelled plan row

As Signed in, plans, plus a row whose state is "Cancelled" / "اتلغت" in `text-muted`. It opens the organizer plan surface in its Cancelled state (F-002-23).

## Error

"Your plans could not be loaded." / "مقدرناش نحمّل خططك." in `danger` with "Retry" / "حاول تاني". Create stays available. The empty copy is absent, so a failure differs from zero plans (N-001-14).
