# Android kickoff prompt

How to use: open a new Claude Code session with the working directory set to `ZayWalAndroid`, then paste everything inside the block below as your first message.

```text
You are building the Android app for ZayWal, a shared-household expense ledger (not a wallet: no money moves in the app). The Android project already exists in the current directory (Kotlin, Jetpack Compose, Material 3, minSdk 28). Sibling repos: ../zaywal-docs (shared docs), ../ZayWalIOS (finished iOS reference), ../ZayWalServer (not built yet).

GOAL
Create the Android-only agent and constitution files, then build the auth feature (welcome, register with email OTP, forgot password with email OTP, login, session restore, logout) so it behaves and looks like the iOS app, using Google Material 3 instead of Liquid Glass. Everything runs on mock data because the server does not exist.

READ FIRST, in this order
1. ../zaywal-docs/handoff/IOS_AUTH_PHASE_1.md  (status, decisions already made, behaviour checklist, mapping, lessons)
2. ../zaywal-docs/features/auth/intent.md and spec.md  (API contract and scenarios A1 to A8)
3. ../zaywal-docs/design/DESIGN_SYSTEM.md and tokens.json  (shared look, tokens)
4. ../zaywal-docs/BUSINESS_LOGIC.md (at least sections 1 to 4 and 11 to 14) and ../zaywal-docs/SDLC.md
5. For reference only: ../ZayWalIOS/docs/plans/auth.md, ../ZayWalIOS/ZayWalIOS/Features/Auth, ../ZayWalIOS/ZayWalIOS/Core, and ../ZayWalIOS/ZayWalIOS/Localizable.xcstrings (English keys and Burmese text to port into strings.xml and values-my/strings.xml).
Do NOT copy the iOS CONSTITUTION.md or CLAUDE.md. They are iOS-only. Write Android-specific ones.

DECISIONS ALREADY MADE (do not ask again)
- Login is email + password. Email OTP only at register and forgot password. OTP is 6 digits, expires after 2 minutes (taken from the server's expiresIn, never hardcoded), resend after 60 s, 5 wrong attempts lock the code.
- Languages: English and Burmese only. A language dropdown appears only on the Welcome screen and switches the whole app live (AppCompatDelegate.setApplicationLocales, activity based on AppCompatActivity). First launch follows the phone if Burmese, else English. No language field on the register form.
- Welcome screen: Create account is the primary button, Log in is secondary.
- Material 3 components, dynamic colour (Material You) OFF, colours and sizes from tokens.json for Light and Dark. Touch targets at least 48 dp. Bundle the Nunito font (include its licence file) for display, title and headline. Body uses the system font.
- No automated tests (same as iOS). State this plainly in CLAUDE.md. Do not add a test target or test code. Verify by hand in the emulator.
- Approved dependencies ONLY: androidx navigation-compose, lifecycle-viewmodel-compose, lifecycle-runtime-compose, appcompat, kotlinx.serialization (with its compiler plugin), OkHttp. Manual dependency injection, no Hilt, no Retrofit. Tokens encrypted with an Android Keystore AES-GCM key and stored in SharedPreferences, no extra library. Ask me before adding anything else, and before any manifest permission other than INTERNET, signing, or Gradle plugin changes.
- In the first change, rename applicationId and namespace from asia.invisigate.zaywaltrcker to asia.invisigate.zaywal and move the source folders to match.
- Mock first: a FakeAuthRepository lives only in the debug source set (code always 123456, expiry 120 s, resend 60 s, 5 attempts, 400 ms delay, in-memory accounts, unknown refresh token returns a network error so the saved session is kept). A release build with a blank API_BASE_URL must throw at startup so mock data can never ship. Read API_BASE_URL from a Gradle property or local.properties that is kept out of git.

SECURITY AND ORG RULES (non-negotiable)
- Secure by design. No hardcoded secrets. HTTPS only: no cleartext traffic, no network-security exceptions, no disabled certificate or hostname checks, not even for testing.
- Tokens only in encrypted storage. Never log emails, passwords, codes, names or tokens. Use fake emails like demo@example.com in all tests, screenshots and previews.
- If I ever paste a secret, warn me and tell me to rotate it. Do not repeat it.
- Money (later phases) is whole-number integers only, never Double or Float, and the server is authoritative.
- Write plainly and directly. Never use em dashes in anything you write for me (chat, docs, comments, strings). Use commas, colons or parentheses.
- Use at most 5 subagents in total across the whole job, and only when they save real effort. Never delegate a check you can run yourself.

DELIVERABLES, IN THIS ORDER
1. Check ../zaywal-docs: run git status and git log -1. If design/ and handoff/ are uncommitted, stop and ask me to commit them so your plan can cite a real SHA.
2. Create Android-only files in this repo, each short and specific to Android:
   - AGENTS.md: tool-neutral rules for any coding agent (product in one line, stack, commands, security, things the agent gets wrong, where the shared docs are).
   - CLAUDE.md: thin. Import AGENTS.md and add Claude-specific workflow (plan before code, verification steps, subagent limit, mistake log). Under one page.
   - CONSTITUTION.md: scope (Android only), product rules (ledger not wallet), stack (Kotlin, Compose, Material 3, ViewModel with StateFlow, coroutines, no Hilt), architecture (feature folders with data, ui and model, repository interfaces, manual DI, typed navigation routes), design (map tokens.json to a Material 3 ColorScheme plus custom extra colours for within, over, caution, textSecondary, divider, no dynamic colour, Nunito, spacing and radius objects, motion rules, accessibility with TalkBack, font scale, live regions), money and domain rules, security and privacy, localization (English and Burmese, strings.xml, no concatenated sentences, plurals via plurals resources), how we work, open decisions. Mark anything you are unsure of as DEFAULT and list it at the end.
   - REVIEW.md: the three review passes from SDLC (Bugs, Security, Compliance).
   - docs/plans/auth.md: the plan (files that change, order of work, risks, proof). Cite the zaywal-docs commit SHA.
   - .claude/agents/verifier.md and ui-reviewer.md, adapted for Android (adb, emulator, Compose, TalkBack). Skip ledger-reviewer until money code exists.
   - .gitignore check. There is no git repository here yet: tell me, and run git init only after I say yes.
3. Enter plan mode, present the plan for my approval, and wait. After approval, implement without stopping except for real blockers.
4. Implement the auth feature to match the iOS behaviour checklist (all 16 items in the handoff, section 4) and the screens in DESIGN_SYSTEM.md section 4. Components to build with the same names: BrandMark, AuthBackdrop, AuthHeader, StepIndicator, text and password fields with label above and focus ring, OTP field (one real input, six decorative boxes, wraps to 2 rows of 3 at large font), primary and secondary buttons, StatusBanner (icon plus words, announced to TalkBack), WelcomeFeatureRow, LanguageMenu. Keep one type per file.
5. Keep docs/plans/auth.md updated in the same change whenever the work departs from the plan.

HOW TO VERIFY (do this, do not just claim it)
- Run ./gradlew :app:assembleDebug and paste the real ending lines. Fix all warnings from our code. Also run ./gradlew :app:lintDebug and report anything important.
- Find or create an emulator (list with emulator -list-avds), install with ./gradlew :app:installDebug, and exercise the flows. Drive the emulator with adb only (no extra tools): adb shell uiautomator dump to find element bounds, adb shell input tap and input text to interact, adb exec-out screencap -p to screenshot. Check the emulator is booted before every step.
- Flows to pass: register happy path; wrong code shows tries left and locks on the 5th; resend disabled for 60 s; a REAL 2-minute wait then "Code expired" and "Send a new code" is primary and a late code is rejected; old wrong-code error hidden after expiry; login wrong password; forgot password happy path then success banner on Login with no stale error; failed login hides the success banner; relaunch keeps session; log out then relaunch lands on Welcome; language switch to Burmese changes the whole app including the error banners and the countdown digits.
- Screenshots in Light and Dark, at font scale largest (and Burmese at largest). Also check TalkBack labels for the OTP field, banners and the language menu, landscape, and Reduce animations.
- Run the verifier and ui-reviewer subagents (they count toward the limit of 5) before you say it is done. Say plainly that no automated tests exist.
- Report outcomes faithfully. If something failed or was skipped, say so with the output.

DO NOT
- Do not commit, push, or create a repository without asking me.
- Do not add dependencies, permissions or plugins beyond the approved list.
- Do not touch ../ZayWalIOS or ../ZayWalServer. Edit ../zaywal-docs only if a business rule must change, and tell me first.
- Do not re-ask the decisions listed above.

If you are blocked or something in the docs conflicts, ask me one clear question with a recommended default. Otherwise keep going. When done, give me: build output, what was verified and how, what was not verified, open decisions, and a suggested commit split.
```

Notes for the person sending the prompt:
- Commit `zaywal-docs` first (`design/` and `handoff/` are new) so the Android plan can cite a SHA.
- The Android repo has no git repository yet.
- The Burmese strings were written by the assistant and need a native speaker's review before any release.
