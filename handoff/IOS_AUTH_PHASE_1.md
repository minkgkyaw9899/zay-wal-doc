# Handoff: iOS auth phase 1, for the Android build

Written 2026-12-11. Audience: whoever (human or Claude) builds the Android auth feature. This is a status report plus everything learned on iOS, so Android reaches the same result without repeating the discovery.

Read order for Android: this file, then `features/auth/intent.md`, `features/auth/spec.md`, `design/DESIGN_SYSTEM.md`, `design/tokens.json`, `BUSINESS_LOGIC.md` (sections 1 to 4, 11 to 14), `SDLC.md`.

## 1. Status snapshot

| Item | State |
|---|---|
| iOS auth flow (welcome, register, forgot password, login, session restore, logout) | Built and checked by hand in the simulator on a fake repository |
| Server | Does not exist yet. iOS runs on mock data only |
| Android | Compose starter only, nothing built |
| Languages | English and Burmese. Vietnamese is deferred |
| Automated tests | None on iOS (decided). None on Android (decided, 2026-12-11) |
| iOS commits | Nothing committed yet in `ZayWalIOS` |
| `zaywal-docs` commits | First commit `b50a584` has BUSINESS_LOGIC 0.5, SDLC, auth intent and spec. `design/` and `handoff/` are added after it and may be uncommitted. Check `git -C ../zaywal-docs status` and ask the user to commit before you cite a SHA in your plan |

## 2. Where things are

iOS repo `../ZayWalIOS` (read for reference only, never copy its CONSTITUTION or CLAUDE.md into Android):
- Plan: `docs/plans/auth.md`. Constitution: `CONSTITUTION.md`.
- Design system code: `ZayWalIOS/Core/Design/` (`Tokens`, `Metrics` (Space, Radius, Typeface), `Motion`, `BrandMark`, `AuthBackdrop`, `AuthHeader`, `StepIndicator`, `FieldSurface`, `TextFieldRow`, `SecureFieldRow`, `OTPField`, `PrimaryButton`, `StatusBanner`).
- Plumbing: `Core/Networking/APIClient.swift`, `Core/Storage/KeychainStore.swift`, `Core/Session/SessionStore.swift`, `Core/Localization/LanguageStore.swift`.
- Feature: `Features/Auth/{Model,Data,ViewModel,View}`, `Features/Home/HomePlaceholderView.swift`, `MyApp.swift`.
- Strings: `ZayWalIOS/Localizable.xcstrings`. This file is the source of the English text (the keys) and the Burmese text for Android. Convert placeholders (`%@` to `%s`, `%lld` to `%d`, and use positional `%1$d`, `%2$d` where there are two).

Colour assets use the names `BrandPrimary` and `Divider` on iOS only to avoid an Apple symbol clash. In shared docs they are `primary` and `divider`.

## 3. Decisions already made (do not re-ask)

Product and flow:
1. Login is email + password. OTP by email verifies the email at register and at forgot password only. No OTP at login.
2. OTP is 6 digits and expires after **2 minutes**, owned by server config. Clients count down from the server's `expiresIn` and never hardcode 120.
3. Resend cooldown is **60 seconds** (server `resendAfter`). 5 wrong attempts lock the code until a new one is sent. Verification tokens last 10 minutes.
4. Password minimum is 8 characters. Email is the only identifier.
5. No Apple or Google sign-in in this phase. No account deletion. No biometric unlock.
6. The server does not exist, so the app is built mock-first. The fake repository exists only in debug builds. A release build with no server URL must fail fast, so mock data can never ship.

Language:
7. English and Burmese only. The language dropdown appears **only on the Welcome screen**. It switches the whole app at once and is remembered. First launch follows the phone if it is Burmese, otherwise English. The chosen language is sent to the profile at register. There is no language field on the register form.

Design:
8. Same look as iOS: calm, minimal, big rounded titles, soft brand glow, step indicator, labelled fields with a focus ring. Colours and sizes come from `design/tokens.json`.
9. Android uses Material 3 components, not Liquid Glass. Turn **dynamic colour (Material You) off** so the brand blue stays.
10. Welcome screen: **Create account** is the primary button, **Log in** is the secondary one.

Android engineering (answered by the user on 2026-12-11):
11. No automated tests. Say so plainly in Android `CLAUDE.md`. Verify by hand in the emulator.
12. Approved dependencies, nothing else without asking: androidx navigation-compose, lifecycle-viewmodel-compose, lifecycle-runtime-compose, appcompat (per-app language on Android 12 and below), kotlinx.serialization (and its compiler plugin), OkHttp. Manual dependency injection, no Hilt. Tokens encrypted with an Android Keystore key, no extra library.
13. Rename the application id and namespace from `asia.invisigate.zaywaltrcker` to `asia.invisigate.zaywal` in the first change (nothing is published yet). Move the source folders to match.
14. Bundle the Nunito font (open licence, include its licence file) for display, title and headline styles. Burmese falls back to the system Myanmar font. Body text uses the system font.

## 4. Behaviour checklist Android must match

Each line was verified on iOS in the simulator. Numbers refer to `features/auth/spec.md` scenarios where they exist.

1. Register: email, code, then name and password. Success signs the user in. (A1)
2. Wrong code shows "Tries left: N". The 5th wrong code shows the locked message, and a correct code entered while locked is still rejected. (A3)
3. Resend is disabled during the cooldown and shows the remaining time. A new code resets the countdown and clears the lock. (A4)
4. After the code expires the countdown becomes "Code expired" in the error colour, and **Send a new code** becomes the primary button. A correct code typed after expiry is rejected with the expired message. (A2)
5. **After expiry, hide any older wrong-code error.** Only the expired message should show. (iOS bug found by the verifier agent.)
6. Login with a wrong password shows one generic message that does not say which field was wrong. (A7)
7. Forgot password: email, code, new password, then back to Login with a success banner. The password field on Login is cleared and the email is empty on the fresh Login screen.
8. **Success banner disappears once a login attempt fails**, so a success and an error never show together. (iOS bug found by the verifier agent.)
9. Editing the email or password clears the current login error.
10. Return or the Send key on the email field sends the code. Scrolling dismisses the keyboard.
11. Session: signed in survives a relaunch. Logging out then relaunching lands on Welcome. On launch the saved refresh token is refreshed. If the server cannot be reached, keep the saved session (offline start). If the server says the session is invalid, clear it.
12. The countdown and the resend wait use the chosen app language's digits (for example Burmese digits), not the phone's language.
13. Error banners are read out by the screen reader when they appear, prefixed with "Error" or "Success". The countdown does not re-announce itself every second.
14. The code field is a single real input with a label ("Verification code") so autofill, paste and screen readers work. The six boxes are decoration. At large font sizes the boxes wrap to two rows of three.
15. The Welcome screen scrolls and keeps its two buttons pinned at the bottom, so text is never clipped at the largest font size in Burmese.
16. Never log emails, passwords, codes, names or tokens.

Copy rule: the English text is the key. Use the exact strings and Burmese translations in the iOS catalog. Burmese was written by the assistant and **needs a native speaker's review before release**.

## 5. Fake repository contract (mirror it in Android debug builds)

- Code is always `123456`. Expiry 120 s. Resend after 60 s. Max 5 attempts, then locked.
- About 400 ms artificial delay on every call.
- Accounts and sessions live in memory only, so they vanish when the process dies. After a relaunch the saved refresh token is unknown to the fake, so `refresh` returns the network error and the app keeps the saved session.
- Forgot password returns the same reply for unknown emails.
- Use only fake emails such as `demo@example.com`.
- Put it in the `debug` source set so it is not compiled into release. Release with no `API_BASE_URL` must throw at startup.

## 6. iOS to Android mapping

| Concern | iOS | Android |
|---|---|---|
| Colour tokens | Asset catalog colour sets, `Token` enum | Custom colour holder in the theme (`LocalZayColors`) plus a Material 3 `ColorScheme` filled from the same values |
| Spacing, radius, type, motion | `Space`, `Radius`, `Typeface`, `Motion` | Objects with the same names |
| Primary button | `glassProminent` | Material 3 filled `Button`, large, min height 48 dp |
| Secondary button | `glass` | `FilledTonalButton` or `OutlinedButton` |
| Language chip | `Menu` with glass button | `FilledTonalButton` or assist chip opening a `DropdownMenu` |
| Step slide | `transition(.move)` | `AnimatedContent` with slide and fade |
| Reduce Motion | `accessibilityReduceMotion` | Animation scale setting or `Settings.Global.ANIMATOR_DURATION_SCALE`, fall back to fade |
| Tokens at rest | Keychain | Keystore AES-GCM key encrypting values kept in `SharedPreferences` |
| Language | `LanguageStore` plus environment locale | `AppCompatDelegate.setApplicationLocales` (base the activity on `AppCompatActivity`) |
| Min touch target | 44 pt | **48 dp** (Material guideline, also satisfies the 44 rule) |
| Haptic on code verified | `sensoryFeedback(.success)` | `HapticFeedback.performHapticFeedback(HapticFeedbackType.Confirm)` |
| Navigation | `NavigationStack` with typed route enum | Navigation Compose with a typed route (sealed interface) |
| Observable state | `@Observable` classes | `ViewModel` plus `StateFlow` |
| Release without server URL | `preconditionFailure` | Throw at startup when `BuildConfig.API_BASE_URL` is blank |

## 7. Known gaps and open items

- **Server does not exist.** The live repository path was never exercised on iOS. Build `LiveAuthRepository` against `spec.md` and keep it unverified until staging exists.
- Base URL: iOS reads `ZAYWAL_API_BASE_URL` from Info.plist (not wired yet, protected change). Android should read it from a Gradle property or `local.properties` that is kept out of git, never hardcoded.
- Burmese strings need native review.
- Not tested on iOS: Reduce Transparency, Increase Contrast, Reduce Motion, landscape at the largest text size. Android equivalents (font scale 200 percent, display size, landscape, TalkBack, reduce animations) should be tested.
- Disabled primary buttons give no reason why they are disabled. Open design question.
- Input fields currently use `surface` with a hairline border. Contrast against white is low without the border. Keep the border.
- Log out has no confirmation (placeholder screen). Add one when the real home exists.
- The "6-digit" in "We sent a 6-digit code" is hardcoded in the string. Fine while the length stays 6.
- Dormant decisions from `BUSINESS_LOGIC.md`: Vietnamese, amber warning, Apple sign-in.

## 8. Lessons learned (save Android some time)

1. The first launch in a fresh emulator or simulator can show a blank frame for several seconds. Wait before judging.
2. Stale view state: when you replace the navigation back stack so Login is shown again, the old Login screen and its state can survive. Clear errors, passwords and notices explicitly when a new notice arrives.
3. Keep the OTP error out of the time-driven part of the UI, or recheck it every tick, otherwise an old error survives expiry.
4. Locale-aware formatting must use the **in-app language**, not the system locale.
5. Put the fake repository behind a build-type guard from day one, so it cannot reach release.
6. Automated tapping on iOS needed an extra tool and was flaky after simulator reboots. On Android use `adb shell input tap`, `adb shell input text`, `adb exec-out screencap -p` and `adb shell uiautomator dump` (all built in, no install). Use the dump to find element bounds before tapping.
7. The simulator or emulator can shut down by itself during long sessions. Check it is booted before every test step.
8. Ask for approval before any dependency, manifest permission, signing or Gradle plugin change. Only `INTERNET` permission is needed. No cleartext traffic, no network-security exceptions, no disabled certificate checks, not even for testing.

## 9. Evidence from iOS (so Android can compare)

- Build: succeeded with zero warnings from our code.
- Manually passed in the simulator on the fake repository: register happy path, wrong code and attempts, lock after 5, resend cooldown, real 2-minute expiry, late code rejected, login wrong password, forgot password happy path, banner and stale-error fixes, relaunch keeps session, logout then relaunch lands on Welcome, Light and Dark, Burmese at the largest text size, language switch.
- A separate reviewer agent checked glass rules, tokens, accessibility and localization. A separate verifier agent re-ran the flows and the log check (no personal data in logs).

## 10. What comes after auth

Spaces (create, invite, join), then expenses and attendance, per `BUSINESS_LOGIC.md` sections 5 to 8 and the acceptance scenarios in section 17. Money is whole-number integers only, the server is authoritative, and clients may only preview. Those rules are not exercised in the auth phase.
