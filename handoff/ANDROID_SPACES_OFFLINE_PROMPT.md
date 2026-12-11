# Android prompt: Spaces and offline-first

How to use: open a Claude Code session with the working directory set to `ZayWalAndroid`, then paste everything inside the block below. Auth phase 1 must already be merged.

```text
You are continuing the ZayWal Android app (Kotlin, Jetpack Compose, Material 3, minSdk 28). ZayWal is a shared-household expense ledger, not a wallet: no money moves in the app. Sibling repos: ../zaywal-docs (shared docs), ../ZayWalIOS (reference implementation, Spaces and offline-first), ../ZayWalServer (Spaces API may not exist yet).

GOAL
Build the Spaces feature (Home list, create, invite by QR and link, join by scan or link) and make it offline-first, matching the iOS behaviour, using Material 3 instead of Liquid Glass. Everything runs on a fake repository until the server ships.

READ FIRST, in this order
1. ../zaywal-docs/features/spaces/intent.md and spec.md (API, errors, scenarios S1 to S11a)
2. ../zaywal-docs/features/offline/intent.md and spec.md (cache, queue, retry rules, scenarios O1 to O9)
3. ../zaywal-docs/api/CONVENTIONS.md (0.4: authenticated requests, refresh once, idempotent creates)
4. ../zaywal-docs/handoff/IOS_OFFLINE_FIRST.md and ../zaywal-docs/BUSINESS_LOGIC.md sections 3, 5.1, 8, 13, 14
5. Your own CLAUDE.md, CONSTITUTION.md and docs/plans/auth.md (follow their patterns)
6. Reference only: ../ZayWalIOS/ZayWalIOS/Features/Spaces, ../ZayWalIOS/ZayWalIOS/Core/Networking/AuthenticatedClient.swift, ../ZayWalIOS/ZayWalIOS/Localizable.xcstrings (English keys and Burmese text to port), ../ZayWalIOS/docs/plans
Do NOT copy iOS-only files (CONSTITUTION.md, CLAUDE.md).

DECISIONS ALREADY MADE (do not ask again)
- Currencies: MMK and USD only. Languages: English and Burmese only.
- Invite link: zaywal://join/<token>, 43 base64url characters, parsed strictly (scheme zaywal, host join, one path segment). The QR holds the same text. Join needs a signed-in user, a preview first, and an explicit Join tap. A link received while logged out is kept in memory only and continues after login.
- Navigation: bottom bar with Home and Profile. Profile has cards that open detail screens (Profile, Language, Theme) with radio lists, and Log out at the bottom with a confirmation. Theme is System, Light, Dark. Home header is the "ZayWal" wordmark.
- Offline scope, first phase: read cache of the Space list plus queued Create Space. Invite and Join are online-only and say "Needs internet". Details in features/offline/spec.md.
- The client generates a UUID v4 id for every create. It is the idempotency key (CONVENTIONS 0.4). Waiting rows show an icon plus "Waiting to upload". Failed rows show the reason with Retry and Discard. Logout with unsent items warns first and then wipes everything.
- Retry rules: network, timeout, 5xx, unavailable, 429 stay Waiting with backoff (30 s, 60 s, 2 min, 5 min cap). validation_failed, space_limit_reached, forbidden and other 4xx become Failed. token_expired refreshes once then retries. Network errors during refresh never sign the user out.
- Mock first: a FakeSpaceRepository in the debug source set only (idempotent by id, tokens: 43 x A valid preview "Sunrise House" with 3 members, 43 x B expired, 43 x C space full, 43 x D already a member, anything else invalid). A DEBUG "Simulate offline" switch lets you test offline flows. A release build with a blank API_BASE_URL must still throw at startup.
- Money (later) is whole-number Long only, never Double or Float. The server is authoritative.
- No automated tests (same as iOS). Say so plainly. Verify by hand in the emulator.

DEPENDENCIES (ask me first, with a one-line reason each, and wait)
- Local store: Room (androidx, with KSP). Recommended default.
- Network state: ConnectivityManager callback (framework, no library).
- QR image: generate with a small hand-written encoder only if zxing core is not approved. Propose zxing-core or similar and wait.
- QR scanning: propose Google Code Scanner (play-services-code-scanner, needs no camera permission) as the default, alternatives CameraX plus ML Kit barcode scanning. A manifest CAMERA permission needs my explicit approval. Include the trade-offs (Play services dependency, vendor lock-in).
- Background retry: use a foreground-only coroutine loop plus network callback in this phase. Do not add WorkManager unless I approve.

SECURITY AND ORG RULES (non-negotiable)
- Secure by design. HTTPS only: no cleartext, no network-security exceptions, no disabled certificate or hostname checks, not even for testing.
- Tokens only in the encrypted store (Keystore AES-GCM). Never log names, ids, tokens, invite tokens or amounts. The Room database must not contain tokens. Exclude the database from backup (android:allowBackup rules and data extraction rules), and wipe it on logout and on account switch.
- Use fake data in tests, screenshots and previews.
- Write plainly. Never use em dashes in anything you write for me (chat, docs, comments, strings).
- Use at most 5 subagents in total, only when they save real effort.

DELIVERABLES, IN THIS ORDER
1. Check ../zaywal-docs: git status and git log -1. If features/offline or features/spaces are not merged to develop, stop and tell me. Cite the docs SHA in your plan.
2. Enter plan mode and write docs/plans/spaces-offline.md: files, order of work, risks, proof, and the dependency requests above. Wait for my approval.
3. Implement in two commits series on separate branches if I ask for separate PRs, otherwise one feature branch from develop: feat/spaces first (UI, models, fake repository, authenticated client, deep link, scanner), then feat/offline-first (Room, NetworkMonitor, SyncEngine, SpaceStore, UI states). Conventional commits. Do not push or open PRs until I say so.
4. Keep types one per file. Reuse the auth feature's components (StatusBanner, buttons, fields, tokens, spacing, Nunito).

HOW TO VERIFY (do this, do not just claim it)
- ./gradlew :app:assembleDebug and :app:lintDebug, paste the real ending lines, zero warnings from our code.
- Drive the emulator with adb (uiautomator dump, input tap, screencap). Flows: create online; deep link zaywal://join/AAAA...(43) shows the preview then Join adds it as Editor; expired, full, already member, invalid and non-ZayWal links are handled; offline create shows Waiting, survives app kill, uploads once when back online (repeat the retry three times, one Space); failed create shows reason with Retry and Discard; logout warning and wipe; second account sees nothing of the first; skeleton only on an empty first load; airplane mode relaunch shows the cache.
- Screenshots in Light and Dark, largest font scale, English and Burmese, TalkBack labels for rows and banners, landscape.
- Run verifier and ui-reviewer subagents before you say done. Report outcomes faithfully, including what you could not verify (the live API path cannot be verified until the server ships).

DO NOT
- Do not add any dependency, manifest permission, signing or Gradle plugin change without asking.
- Do not commit, push or create PRs without asking me.
```
