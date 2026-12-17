# Surface: Account gate and account

Who: a signed-out person creating a plan, joining with an account, signing in from home, or opening invitations; a signed-in person opening the account surface.
Spec: F-001-1, F-001-2, F-001-4, F-001-9, F-001-10, N-001-1, N-001-3, F-002-6, F-002-7, F-002-8, F-002-9, F-002-10, F-002-11, N-002-1, N-002-2.
Account fields and the secret are `[DECISION: ADR-0001]`. Sign-out only; no profile or password editing (intent-002 decision 2).

Direction follows the UI language (`design/DESIGN.md`). Every state below shows the header (`design/DESIGN.md` § Header). Copy is given as English / Arabic; `messages/en.json` and `messages/ar.json` carry it.

### Screens (ADR-0019)

`browser/screens-<page>.spec.ts` visits each `##` state section below (every `##` heading in this file is a state), in this order, in `en` and `ar`, at 390px and 1280px.

1. Sign in — reached by: Sign in on the signed-out home.
2. Create account — reached by: switching the gate to create account.
3. Pending — reached by: submitting sign-in while the request is held.
4. Error — reached by: signing in with a wrong password.
5. Signed in — reached by: opening the account surface with a session.
6. Sign-out pending — reached by: pressing Sign out while the request is held.
7. Sign-out failed — reached by: the sign-out request failing on purpose.

### Field copy

| Field | Label | Hint or placeholder |
|---|---|---|
| Email | "Email" / "البريد الإلكتروني" | placeholder "you@example.com" (both languages) |
| Password (sign in) | "Password" / "كلمة السر" | hint "The password for this account." / "كلمة السر بتاعة الحساب ده." |
| Password (create) | "Password" / "كلمة السر" | hint "Choose a password you do not use elsewhere." / "اختار كلمة سر مش مستخدمها في حتة تانية." |
| Display name | "Display name" / "الاسم الظاهر" | hint "Friends see this name on plans." / "أصحابك هيشوفوا الاسم ده في الخطط." |

### Pending actions

| Action | Pending label |
|---|---|
| Sign in | "Signing in…" / "جاري تسجيل الدخول…" |
| Create account | "Creating account…" / "جاري إنشاء الحساب…" |
| Sign out | "Signing out…" / "جاري تسجيل الخروج…" |

## Sign in

Signed out, sign-in mode: "Sign in to your account" / "ادخل على حسابك", Email and Password with the copy above, "Sign in" (primary), and "New here? Create an account" / "جديد هنا؟ اعمل حساب". When the person came from create: "An account is required to organize a plan." / "لازم حساب علشان تنظّم خطة." When they came from join: also "Join without an account" / "انضم من غير حساب".

## Create account

Same surface in create mode: Email, Display name, Password (create hint), "Create account" (primary), and "Have an account? Sign in" / "عندك حساب؟ سجّل دخول".

## Pending

The submit control shows its pending label and is disabled (N-002-1). Fields stay filled.

## Error

"Sign-in failed. Check your email and password." / "تسجيل الدخول فشل. راجع البريد وكلمة السر." (or "Account creation failed. You are still signed out." / "إنشاء الحساب فشل. لسه مش مسجّل دخول.") in `danger`. Non-secret values stay. No plan is created, no participant added.

## Signed in

"Signed in as {name}" / "مسجّل دخول باسم {name}", "Sign out" / "تسجيل الخروج" and "Go home" / "الصفحة الرئيسية". Nothing else is editable.

## Sign-out pending

"Sign out" shows "Signing out…" and is disabled.

## Sign-out failed

Still signed in. "Sign-out failed. Try again." / "تسجيل الخروج فشل. حاول تاني." in `danger`; "Sign out" is enabled again.
