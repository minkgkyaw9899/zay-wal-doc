# Android prompt: ledger (calendar months, running balance, history), members, roles, requests

How to use: open a Claude Code session with the working directory set to `ZayWalAndroid`, then paste everything inside the block below. Auth phase 1 and Spaces (Home, create, invite, join) must already be merged.

```text
You are continuing the ZayWal Android app (Kotlin, Jetpack Compose, Material 3, minSdk 28). ZayWal is a shared-household expense ledger, not a wallet: no money moves in the app, collectors hold cash and the app records, calculates and notifies. Sibling repos: ../zaywal-docs (shared docs, the contract), ../ZayWalIOS (reference implementation, built and reviewed), ../ZayWalServer (the ledger API may not exist yet).

GOAL
Build the Space screen with the cost status card and four top tabs (Daily spend, Top-up, History, Settings), expense add and edit, top-ups, per-day attendance, History with a date range filter, Space settings (rename, members and roles, requests, ownership transfer, reset balance, leave, delete). Match the iOS behaviour, using Material 3 instead of Liquid Glass. Everything runs on fake repositories until the server ships.

READ FIRST, in this order
1. ../zaywal-docs/BUSINESS_LOGIC.md version 0.10: sections 3 (roles, matrix, R-ROLE-5), 5, 6 (calendar, running balance, reset, edit window, daily view, history), 7.2 to 7.5, 9.2, 9.2a, 10.2, 10.3, 10.5, 13 and scenarios 17.24 to 17.33.
2. ../zaywal-docs/features/ledger/spec.md: start at "Current contract" at the top, then "Slice 3". The older slice sections mention billing cycles, which were removed. Where they disagree, "Current contract" and "Slice 3" win. Also ../zaywal-docs/features/ledger/intent.md.
3. ../zaywal-docs/features/spaces/spec.md: "Slice 4" (rename, roles, requests, ownership transfer).
4. ../zaywal-docs/api/CONVENTIONS.md (envelope, authenticated requests, idempotent creates) and your own CLAUDE.md, CONSTITUTION.md and docs/plans (follow their patterns).
5. Reference only: ../ZayWalIOS/ZayWalIOS/Features/Ledger and ../ZayWalIOS/ZayWalIOS/Features/Spaces (models, view models, the FakeLedgerRepository and FakeMembershipRepository with their test hooks), ../ZayWalIOS/ZayWalIOS/Core/Money (MoneyFormatter, LedgerCalendar), ../ZayWalIOS/ZayWalIOS/Localizable.xcstrings (English keys and Burmese text to port), ../ZayWalIOS/docs/plans/ledger.md.
Do NOT copy iOS-only files (CONSTITUTION.md, CLAUDE.md).

DECISIONS ALREADY MADE (do not ask again)
- Languages: English and Burmese only. No Vietnamese. Currencies: MMK (no minor digits) and USD (cents).
- Money is whole-number Long only, never Double, Float or BigDecimal. One MoneyFormatter and one MoneyInput parser (digits only, no overflow, never crash on huge input). The server is authoritative for every number: the client shows the server's number and never computes shares, balances or status.
- No billing cycles. The unit is the calendar month in the Space timezone (never the device timezone). Days travel as "YYYY-MM-DD". Weeks (Monday to Sunday) and years only group History.
- The status card shows the running balance since the last reset: red "Over by N" with a warning icon, or green "N left" with a check icon, always icon plus words. Under it: "<Month>: spent X, topped up Y", and "Balance restarted on <date>" after a reset.
- Edit window: dates from the first of last month (or the last reset if later) up to today. The summary gives `editableFrom`. Quick add, Open a day and edit controls appear only inside it. Older days open read only.
- Daily spend: period menu (This month, Last month, Last 7 days, Choose dates up to 62 days) and Paid by menu. A filter changes only what is listed, never the status card or balances. Quick add `+` per day, a date picker for forgotten days, total for the filter.
- Top-up tab: collected so far, record top-up (collectors only), my breakdown (cost so far, paid in, over or left) with a "how is this worked out" screen, each person's cost this month with their balance since the reset, the top-up list.
- History: range menu (This month, Last month, Last 3 months, This year, Choose dates up to 3 years) plus Group by (Weeks, Months, Years), a total on top, reset markers, paging with Show more. A month row opens that month's per-person shares (hide the header totals when the range clips the month).
- Settings: Space info (name, members, currency, timezone, role), rename (Owner, no approval), members list where each member opens a detail screen (Owner changes another member's role between Editor and Viewer with no approval, a member lowers their own role Editor to Viewer with a confirmation, the Owner's own row explains they cannot lower their role, Owner or Editor can "Ask to remove" which only creates a request), Invite, Requests list, Transfer ownership (Owner), Reset balance (Owner, typed exact Space name plus optional note, says credits and debts are forgiven and it cannot be undone), Leave (Owner is told to transfer first), Delete.
- Delete (10.2): Owner only. The screen first asks the server for the delete-check and lists every blocking reason with icon plus words. When allowed, a delete button opens a dialog that names the Space (no typing). It sends a deletion request that every other member must approve within 7 days. When the Owner is the only member nobody needs to approve and the button reads "Delete space". Never delete directly.
- Requests (9.2a): list with "Waiting for your vote", "Open" and "Finished". Each shows who asked, the target, approvals against needed, time left (in the app language) and my vote. Approve and Reject, requester can Cancel. Approving a removal or a deletion asks for a confirmation that names the person or Space. The client shows the server's `approvals`, `needed`, `myVote`, `canVote`, `canCancel` and never decides an outcome. After a request ends, reload members and my own role. A completed deletion closes the Space screen. A 404 on a vote or cancel means the request ended, not that the Space is gone.
- Confirmations for leave, transfer, lowering a role and removal are centered dialogs (not anchored popups). One primary action per screen. Touch targets at least 48 dp.
- Idempotency: the client generates a UUID v4 `id` for every create (expense, top-up, request) and keeps it across retries. A 409 `conflict` rotates the id and says "this may already be saved". Edits send the record `version`. A `version_conflict` refetches the latest and asks "Use the latest" or "Keep my changes". Delete expense offers Undo (restore). Keep a failed create's id after a lost connection, free it after any real server answer.
- Roles and collector status come from the server. The UI hides actions the user cannot do and the server enforces.
- Debug fakes: FakeLedgerRepository and FakeMembershipRepository in the debug source set only, with the iOS test hooks (expense note `stale`, `replay`, `closed`, `forbidden`, a Space named "Sunrise House" blocked for delete, one more member votes each time Requests is refreshed). Debug uses the fakes even when the API URL is set. Provide Gradle or BuildConfig switches to try the live path (the iOS names are ZAYWAL_LIVE_LEDGER and ZAYWAL_LIVE_MEMBERSHIP). A release build with a blank API_BASE_URL must still throw at startup.
- No automated tests (same as iOS). Say so plainly. Verify by hand in the emulator against scenarios 17.24 to 17.33.

ARCHITECTURE (mirror iOS, adapt to Kotlin)
- Feature packages with view models (StateFlow, no logic in composables) that depend on repository interfaces (LedgerRepository, MembershipRepository, SpaceRepository), so fakes plug in. One API client with typed errors. Models are immutable data classes. Design tokens and reusable composables (MoneyText, StatusLabel, TrailingValueRow that drops the value under the label when text is long, MemberIdentity). A repeated composable is extracted on its second use.
- All user text in string resources (values and values-my). No concatenated sentences, use format arguments and plurals. Dynamic type: respect font scale up to the largest, never fixed text heights, Burmese needs extra line height and never clips. Light and Dark both first class. Never hex literals in composables, use theme colour roles.
- Tab strip is a scrollable tab row so labels never clip.

DEPENDENCIES (ask me first, with a one-line reason each, and wait)
- Anything not already in the project. The ledger needs none beyond what Spaces added.

SECURITY AND ORG RULES (non-negotiable)
- Secure by design. HTTPS only: no cleartext, no network-security exceptions, no disabled certificate or hostname checks, not even for testing.
- Tokens only in the encrypted store. Never log names, amounts, notes, ids or tokens. Use fake data in previews and screenshots.
- Money and member data tied to individuals is regulated: check with Legal or the Data Protection lead before sharing real household data outside the team, including to an AI tool.
- Write plainly. Never use em dashes in anything you write for me.
- Use at most 5 subagents in total, only when they save real effort.

WORK IN SLICES (small PRs, conventional commits, branch from develop)
1. Models, MoneyFormatter and MoneyInput, LedgerCalendar, repositories and fakes.
2. Space screen: status card, tab strip, Daily spend with filters, expense editor, day detail with attendance, top-up editor, Top-up tab.
3. History with range and group, month detail.
4. Settings: info, rename, members, role changes, requests, transfer, reset, leave, delete.
Write a plan first in docs/plans (cite the zaywal-docs commit), wait for my approval, then build.

VERIFY (do it, do not just claim it)
- Build with Gradle and paste the real ending lines, zero warnings from our code. Run the app in the emulator and exercise each flow by hand. For UI changes screenshot Light and Dark, the largest font scale and Burmese. Run your review subagents if CLAUDE.md names them.
- Report outcomes faithfully, including anything not verified.

DO NOT
- Do not commit, push or open PRs without asking me. Do not change the shared docs without telling me: propose the change first.
- Do not add cleartext traffic, auth bypasses or hardcoded secrets.
```
