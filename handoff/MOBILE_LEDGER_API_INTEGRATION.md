# Mobile guide: integrate the Ledger, Space management and Requests API (iOS and Android)

Written 2026-12-14 for the server plan `ZayWalServer/docs/plans/ledger.md` (approved), built from this docs repo at commit `e4e5555`. Audience: whoever replaces `FakeLedgerRepository` and `FakeMembershipRepository` in `ZayWalIOS` and `ZayWalAndroid`. Contract sources, in order of authority: `api/CONVENTIONS.md`, `features/ledger/spec.md` ("Current contract" and "Slice 3" win over the older slices), `features/spaces/spec.md` ("Slice 4"), `BUSINESS_LOGIC.md` 0.10, this file. Setup, envelope, CA trust, token refresh and the Bearer interceptor are in `MOBILE_AUTH_API_INTEGRATION.md` and `MOBILE_SPACES_API_INTEGRATION.md`. They are not repeated here, read them first.

## 0. Status: read this before coding

**Nothing in this guide is live yet.** Only the database schema exists on the server. Each endpoint group below ships as its own server PR. Do not point a build at an endpoint until its row says "live". The server developer updates the Status column when a step is merged and verified.

| Step | Endpoints | Status |
|---|---|---|
| 1 | Schema only, no endpoints | built, awaiting merge |
| 2 | Ledger engine (no endpoints) | not started |
| 3 | Write: `expenses` (create, update, delete, restore), `topups`, `days/{date}/attendance` | not started |
| 4 | Read: `summary`, `members`, `expenses?date`, `topups`, `days/{date}`, `days`, `history` | not started |
| 5 | `reset` | not started |
| 6 | `GET space` (no cycle fields), `rename`, `members/{id}/role`, `delete-check`, `leave` | not started |
| 7 | `requests` (create, list, approve, reject, cancel), `GET /v1/requests/open-count` | not started |
| 8 | Notification hooks only. No push in this phase | not started |

Integration order that works with the steps above: read endpoints first (4), then writes (3), then Space management (6), then reset (5), then requests (7). Steps 3 and 4 may merge in either order, check the table.

## 1. What changed from the cycle-era contract

The weekly billing cycle is gone. Do not build or keep any of these:

- `GET .../cycle`, `GET .../cycles/{cycleId}`, `history?period=`, `POST .../delete` (deletion is a request now).
- The `cycle` object in write replies. It is `summary` now.
- Errors `cycle_closed` and `date_out_of_cycle`. They are `period_locked` and `date_in_future`.
- `cycleLengthDays` and `collectionDay` on the Space. The server stops sending them (the columns remain in the database, unused).

Time is the calendar **month** in the **Space timezone**. Weeks (Monday to Sunday) and years only group History.

## 2. Rules for every request

- Every route here needs `Authorization: Bearer <accessToken>`. Reads are `GET` with no body. Writes are `POST` with a JSON **object** body, `{}` at least. Unknown fields and duplicate keys get `400 validation_failed`.
- The caller must be an **active member**. A non-member, a former member and a missing Space or entity all get `404 not_found`, same body, so existence is never revealed. A removed member loses access at once.
- Every response uses the envelope. Switch on `error.code`, never on `message`.
- **Money is a JSON integer of whole units** (MMK whole kyat, USD cents). Never a float, never a string. Do not compute shares, balances, Fund or Advances as truth. Show the server's numbers. A client preview that differs from the server is a client bug.
- **Member identity:** every `id` in a Member (and `payerId`, `memberId`, `targetMemberId`, `voter`, `requestedBy`) is the person's **user id**. It stays the same if the person leaves and rejoins.
- Dates are `YYYY-MM-DD` in the Space timezone. Instants are RFC 3339 UTC.
- Names and notes are personal data. Notes are at most 200 characters. Use fake data in dev, never log names, notes or amounts.

## 3. Endpoints (all under `/v1/spaces/{spaceId}` unless noted)

| Endpoint | Who | Success |
|---|---|---|
| `GET summary?month=YYYY-MM` | member | `200 { period, status, month, me, days, lastReset }` (current or previous month only) |
| `GET members?month=YYYY-MM` | member | `200 { items: [Member] }` (any past month) |
| `GET expenses?date=YYYY-MM-DD` | member | `200 { items: [Expense] }` one day, oldest first |
| `POST expenses` | Owner, Editor | `201 { expense, summary }`, replay `200` |
| `POST expenses/{id}/update` | Owner, Editor | `200 { expense, summary }` |
| `POST expenses/{id}/delete` and `/restore` | Owner, Editor | `200 { expense, summary }` |
| `GET topups` | member | `200 { items: [TopUp] }` since the last reset, newest first |
| `POST topups` | collector only | `201 { topUp, summary }`, replay `200` |
| `GET days/{date}` | member | `200 { day }` |
| `POST days/{date}/attendance` | Owner, Editor | `200 { day, summary }` |
| `GET days?from&to&payerId` | member | `200 { items: [DayTotal], total }` at most 62 days, newest first, zeros included |
| `GET history?from&to&group=week\|month\|year&cursor` | member | `200 { items, nextCursor, total, resets }` |
| `POST reset` | Owner | `200 { lastReset, summary }` |
| `GET` space | member | `200 { space }` (no cycle fields) |
| `POST rename` `{ name }` | Owner | `200 { space }` |
| `POST members/{memberId}/role` `{ role }` | see 5.6 | `200 { member }` |
| `GET delete-check` | Owner | `200 { allowed, reasons }` |
| `POST leave` `{}` | member | `200 {}` |
| `POST requests` `{ id, type, targetMemberId?, confirmName? }` | by type | `201 { request }`, replay `200` |
| `GET requests?status=open\|closed` | member | `200 { items: [Request] }` |
| `POST requests/{id}/approve`, `/reject`, `/cancel` | see 5.7 | `200 { request }` |
| `GET /v1/requests/open-count` | signed in | `200 { count }` |

Shapes are in `features/ledger/spec.md` (Slice 3) and `features/spaces/spec.md` (Slice 4). Copy them from there, they are not duplicated here so they cannot drift. Request bodies:

```json
POST expenses     { "id": "uuid v4", "amount": 15000, "fundingSource": "FUND|PERSONAL", "payerId": "uuid", "date": "2026-12-14", "note": "Rice" }
update            { "version": 3, "amount": 15000, "fundingSource": "FUND", "payerId": "uuid", "date": "2026-12-14", "note": "Rice" }
delete / restore  { "version": 3 }
POST topups       { "id": "uuid v4", "memberId": "uuid", "amount": 25000, "date": "2026-12-14" }
attendance        { "memberId": "uuid", "present": false }
POST reset        { "confirmName": "Our House", "note": "New year" }
```

`update` replaces every editable field. `payerId`, `date` and `fundingSource` default on create only (me, today, `FUND`).

## 4. Errors

| HTTP | `code` | When | Client action |
|---|---|---|---|
| 400 | `validation_failed` | Amount not a positive integer, note over 200, bad date, bad `month`, unknown `fundingSource`, range over 62 days or 3 years, `confirmName` not the exact Space name. `details.fields` maps field to `required` or `invalid` | Show the field message |
| 401 | `token_expired` / `token_invalid` | As in the Spaces guide | Refresh once and retry once / sign out |
| 403 | `forbidden` | Viewer writes, non-collector top-up, non-Owner reset or rename, raising your own role, non-Owner delete check | Hide the action |
| 403 | `owner_role_locked` | Any role change to or from `owner`, or the Owner changing their own role | Show a plain message |
| 403 | `not_a_voter` | Voting on a request you are not a voter of | Hide the vote buttons (use `canVote`) |
| 404 | `not_found` | Space, expense or request not visible to you | Drop it from the cache |
| 404 | `member_not_found` | Unknown or inactive member in a body or path | Refresh the member list |
| 409 | `version_conflict` | Stale `version`. `details.current` holds the latest Expense | Show it, ask the user to retry on top of it |
| 409 | `conflict` | A client `id` reused with a different body, or by another user | New `id`, never retry the same one |
| 409 | `request_exists` | An open removal for that target, or an open delete or transfer, already exists | Open the existing request |
| 409 | `request_closed` | Vote or cancel on a finished request | Refresh the request |
| 409 | `already_voted` | Same vote twice | Refresh the request |
| 409 | `delete_blocked` | Delete request refused. `details.reasons` from `open_dues`, `outstanding_advances`, `fund_not_zero`, `recent_activity` | Show every reason |
| 422 | `period_locked` | Date is before last month, or before the last reset | Ask for a date inside `summary.period.editableFrom` and today |
| 422 | `date_in_future` | Date after today in the Space timezone | Same |
| 422 | `collector_required` | `FUND` expense whose payer is not a collector | Pick a collector or switch to `PERSONAL` |
| 422 | `owner_must_transfer` | Owner calls `leave` | Offer ownership transfer |
| 429 | `rate_limited` | `details.retryAfter` | Disable the action |
| 503 | `unavailable` | Postgres or Valkey down, the server never skips a check | Keep state, safe to retry |

`not_found`, `forbidden` and `period_locked` are different on purpose: hide actions the role cannot do, and block dates the window forbids before the call (`editableFrom` and "not after today" tell you).

## 5. Behaviour the client must implement

### 5.1 The summary is the truth, every write returns it
Every write reply carries a fresh `summary`. Replace the cached summary with it, do not patch it locally. `status.over` and `status.left` are never both above 0. Red when `over > 0`, green otherwise (equal is green with "0 left"), always icon plus words. `me` and every member's `share`, `paidIn`, `balance` are **since the last reset**. `monthShare` and `me.monthCost` are **this month only**. `lastReset` is null if never reset.

### 5.2 Idempotent creates (expenses, top-ups, requests)
Generate the UUID v4 `id` when the user taps Save and keep it with the queued item (`features/offline/spec.md`). First time `201`. A retry after a lost reply gets `200` with the original: treat both as success. On timeout, `5xx`, `503` or `429` retry with the **same id and body**. `409 conflict` means mark Failed with Retry (new id) and Discard. Never reuse an `id` after editing the body.

### 5.3 Edit window (6.4)
A day accepts add, edit, delete, restore, attendance and top-ups only if it is on or after `summary.period.editableFrom` and not after today. Hide quick add, "Open a day" and edit actions outside it, and still handle `period_locked` and `date_in_future` from the server (the clock can differ). Older days are read-only but always visible in Daily spend and History.

### 5.4 Edit conflicts
`update`, `delete` and `restore` send the `version` you last saw. The reply bumps it. On `version_conflict` show `details.current` and ask. Never overwrite silently. Delete is soft: Undo is `restore` with the new version.

### 5.5 Running balance order
The server replays the Fund and Advances in the order entries were **recorded**, not by their date field. A top-up dated earlier still repays the Advances outstanding when it was recorded. Do not re-sort or recompute locally. Ledger writes in one Space are serialised by the server, so two phones can race and both get a valid, ordered answer.

### 5.6 Roles (R-ROLE-5)
- Owner changes any other member between `editor` and `viewer` with no approval.
- A member may lower **their own** role (`editor` to `viewer`) with no approval, never raise it.
- Nobody is set to `owner` by this endpoint. The Owner can never lower their own role (`owner_role_locked`). Only an accepted ownership transfer moves the Owner role.
- Collector rights are separate from roles. Read `isCollector` from `members`.

### 5.7 Requests
Types: `removal`, `delete_space`, `ownership_transfer`. Rules are in `features/spaces/spec.md` Slice 4 and BUSINESS_LOGIC 9.2, 9.2a, 10.2, 10.3.
- **The client never decides an outcome.** Show `approvals` of `needed`, `myVote`, `canVote`, `canCancel` exactly as sent. After approve, reject or cancel, replace the request with the reply and refresh `summary` or `members` if the request completed.
- A vote can change from approve to reject until the request completes, never the other way. The same vote twice is `already_voted`.
- Finished requests stay listed for 30 days (`status=closed`).
- `delete_space`: the client sends `confirmName` with the stored Space name after a confirmation dialog naming the Space (no typing). A Space with one member (the Owner) completes at once. On completion the Space becomes `PENDING_DELETION` for 30 days and drops off `GET /v1/spaces`. Handle `not_found` on it like any removed Space.
- A removed member (by vote) or a Space that was deleted answers `404 not_found` afterwards. Drop the cache.
- `GET /v1/requests/open-count` is for the badge, call it on app active and pull to refresh. It is not push. Push comes in phase 12.
- Expiry (48 hours for removal, 7 days for the others) is applied by the server on read and by a sweep, so a request you just opened may already show `expired` with `reason`.

### 5.8 History and daily views
- `days`: one row per day from `from` to `to`, zeros included, newest first, at most 62 days, any age up to 3 years. `payerId` filters totals only, never status or balances.
- `history`: range at most 3 years. Weeks (Monday date as key) and months are clipped to the range, so groups add up to `total`. `resets` lists reset markers inside the range. `cursor` is opaque, send back `nextCursor` as given.
- A month row opens `members?month=YYYY-MM` for that month's shares.

### 5.9 Reset
Owner only. Show what will be cleared (status and `lastReset`), say credits and debts are forgiven and it cannot be undone, require the typed Space name and an optional note. After success replace `summary`. Entries before the reset become read-only and the edit window starts at the reset date if later than last month.

## 6. Planned server decisions you can rely on (defaults, the owner may change them)

1. Attendance: Owner and Editor set it for anyone, per `features/ledger/spec.md`. Members do not set their own yet (BUSINESS_LOGIC 7.1 says they may). Do not build a self toggle for Viewers.
2. `summary.days` lists only days with an expense. Use `GET days` when you need zeros.
3. `needed` is the number of voters for `delete_space` and 1 for `ownership_transfer`. For `removal` it is more than half of the voters (1 voter needs 1, 2 voters need 2), and the requester already counts as one approval.
4. `history` cursor is opaque. Do not parse it.
5. Removing an Owner by vote moves ownership to the longest-tenured active Editor. If there is no Editor the contract has no code yet, the server plans `409 conflict` and a doc change. Treat it as "cannot remove" for now.
6. Former members: their shares are charged through the leave date inclusive. They disappear from `members` for months after they left.

## 7. Not in this API

Push notifications (phase 12), `SPECIFIC` allocation, categories, receipt photos, export, audit feed screen, top-up requests and correcting a top-up, "approve new members", Universal Links.

## 8. Switching from the fake repositories

1. Add real `LedgerRepository` and `MembershipRepository` behind the existing interfaces, one method per endpoint in section 3, enabled by `ZAYWAL_LIVE_LEDGER=1` and `ZAYWAL_LIVE_MEMBERSHIP=1`. Keep the fakes for debug builds and previews.
2. Delete everything cycle related (section 1). Add the error cases in section 4.
3. Remove any client side share, Fund or Advance math that feeds a displayed number. Keep it only as a preview, and replace it with the server's numbers on reply.
4. Walk these by hand against the dev server with two or three fake accounts (`demo@example.com` and friends), one step at a time as the server steps go live. L means `features/ledger/spec.md`, 17.x means BUSINESS_LOGIC 17.
   - L1, L4: add an expense, status and 33,334 / 33,333 / 33,333 split come from the server.
   - L2, L3, L25 (17.27): red then green running balance.
   - L5, L6, L9: another member edits, stale `version`, the same create sent three times gives `201`, `200`, `200` and one row.
   - L10, L11, L12, L13: Viewer and non-collector rules, a top-up repays the oldest Advance first.
   - L14, L15: attendance changes shares, Viewer gets `forbidden`.
   - L16 to L19, L28, L29 (17.24, 17.26): daily and History views, weeks, months and years add up.
   - L26, L27 (17.28): reset forgives, old entries are `period_locked`, non-Owner gets `403`.
   - L30: future date is `date_in_future`.
   - L20 to L24, then 17.29 to 17.33: settings, rename, roles, removal majority with the Owner block, delete needs everyone, one member deletes at once, transfer needs the target, concurrent last votes and replay.
5. Ask the server developer to confirm the step is "live" in section 0, then point the simulator build at the server (`ZAYWAL_API_BASE_URL`). OTP codes are read in Mailpit or your own inbox by you, never requested from anyone else's logs.

## 9. Flagged concerns

- **Regulated data:** amounts, balances, notes and member names are financial and personal data. Check with Legal or the Data Protection lead before real household data leaves the team, including the device cache and any AI tool. The cache is per user, excluded from cloud backup, and wiped on logout.
- **Offline:** expenses and top-ups may be queued with their client `id`. Reset, requests, role changes and anything whose result is made by the server need internet, say "Needs internet" before the call.
- **Contract changes:** if a client needs a field or code that is not in the specs, propose the doc change to the owner first. Do not invent it and do not rely on server behaviour that is not written down.
