# Surface: Create plan

Who: a signed-in organizer.
Spec: F-001-1 through F-001-8, F-001-12, F-001-13, F-001-14, N-001-1, N-001-2, N-001-4, N-001-16, F-002-10, F-002-11, F-002-13, F-002-14, F-002-15, N-002-1, N-002-2.
`[DECISION: create-is-one-form]`, `[DECISION: options-are-labels]`, `[DECISION: option-count]`, `[DECISION: one-plan-timezone]`, `[DECISION: currency-is-data]`, `[DECISION: cairo-default]`. A signed-out open is the account gate (F-001-9). Section order: title, when, budget, steps, threshold.

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Loading — reached by: opening create while the page is held.
2. Empty — reached by: opening create signed in.
3. Step with four options — reached by: adding a step and pressing Add option twice.
4. Pending — reached by: submitting a valid form while the request is held.
5. Error, invalid — reached by: submitting the empty form.
6. Error, save failed — reached by: a valid submit whose request fails on purpose.

### Field copy

Every field has its label and the hint below it in `text-muted` (F-002-10).

| Field | Label | Hint or placeholder |
|---|---|---|
| Plan title | "Plan title" / "اسم الخطة" | placeholder "Thursday night in Zamalek" / "خميس في الزمالك"; hint "Friends see this title." / "أصحابك هيشوفوا الاسم ده." |
| Timezone | "Timezone" / "المنطقة الزمنية" | hint "All plan times use this zone." / "كل مواعيد الخطة بالتوقيت ده." |
| Date | "Date" / "اليوم" | hint "A day you could go out." / "يوم ممكن تخرجوا فيه." |
| Start | "From" / "من" | hint "Earliest start, in the plan timezone." / "أبكر ميعاد للبداية، بتوقيت الخطة." |
| End | "Until" / "لحد" | hint "Latest end, after the start." / "آخر ميعاد للنهاية، بعد البداية." |
| Per-person amount | "Budget per person" / "الميزانية للفرد" | hint "The most one person pays at any one place." / "أقصى مبلغ يدفعه الفرد في أي مكان." |
| Currency | "Currency" / "العملة" | hint "Prices show in this currency." / "الأسعار هتظهر بالعملة دي." |
| Step name | "Stop name" / "اسم المحطة" | placeholder "Dinner" / "عشا"; hint "One stop of the night, in order." / "محطة من الخروجة، بالترتيب." |
| Option label | "Option" / "اختيار" | placeholder "Koshari" / "كشري"; hint (first field only) "Kinds of place for this stop. Friends pick one." / "أنواع أماكن للمحطة دي. أصحابك يختاروا واحد." |
| Threshold | "Answers needed" / "عدد الإجابات المطلوبة" | hint "We suggest a time and places once this many friends have answered. Pick a number you expect to reach." / "هنقترح وقتاً وأماكن أول ما العدد ده من أصحابك يجاوب. اختار رقم متوقع توصله." (F-002-14) |

### Pending actions

| Action | Pending label |
|---|---|
| Create | "Creating…" / "جاري الإنشاء…" |

## Loading

Header and the form's section headings with field-shaped placeholders. No values.

## Empty

Form ready, nothing submitted. Title blank. Timezone set to Africa/Cairo, editable (F-002-13). One empty day window. Currency EGP. Budget blank. One step with an empty name and exactly 2 option fields, plus "Add option" / "أضف اختيار" and "Add a stop" / "أضف محطة" (F-002-15). Threshold blank. Every hint is visible. Primary: "Create plan" / "اعمل الخطة".

## Step with four options

The step shows 4 option fields; fields 3 and 4 each have "Remove option" / "شيل الاختيار"; "Add option" is absent.

## Pending

"Create plan" shows "Creating…" and is disabled. Entered values stay.

## Error, invalid

No plan is created. "Fix the highlighted fields." / "صلّح الخانات المعلّمة." at the top in `danger`, and each invalid field says why under it: "Enter a title." / "اكتب اسم للخطة."; "Add at least one day window." / "أضف يوم واحد على الأقل."; "The end must be after the start." / "النهاية لازم تكون بعد البداية."; "Enter an amount above zero." / "اكتب مبلغ أكبر من صفر."; "Enter a whole number of 1 or more." / "اكتب رقم صحيح ١ أو أكتر."; "Add at least one stop." / "أضف محطة واحدة على الأقل."; "Fill in every option." / "املا كل الاختيارات."

## Error, save failed

"The plan could not be saved. Your entries are kept." / "مقدرناش نحفظ الخطة. اللي كتبته لسه موجود." in `danger`. Values stay, including steps. No navigation.
