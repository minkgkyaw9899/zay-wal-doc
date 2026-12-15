# Spec: Ledger slice 1 (from intent.md 2026-12-12)

Rules: BUSINESS_LOGIC 3.3 (permissions), 5.2 (expenses), 5.3, 6 (cycle), 7.2 (shares), 7.4 (Fund and Advances), 7.5 (status), 7.9 (exact amounts), 11 (audit), 13. No business rule changes.

## Contract changes of 2026-12-14 (read before the sections below, they win)
- **Roles:** Owner, Editor, Reader (`viewer`). No collector. `Member.isCollector` is removed. See BUSINESS_LOGIC 0.11.
- `POST topups`: **Owner only** (`403 forbidden` for Editor and Reader). `collector_required` is **removed**: a `FUND` expense can be paid by any active member.
- `POST expenses/{id}/delete` and `/restore`: **Owner only** for now (`403 forbidden` otherwise). An Editor's delete becomes a request (API step 7).
- **Client ids are unique per Space.** The same `id` in another Space is a new expense there. A replay in the same Space with the same body answers `200` with the original. A different body or a different caller answers `409 conflict`.
- New codes: `member_not_found` **404** (the member id is not an active member of the Space, on top-up, attendance or `payerId`), `rate_limited` **429** on writes (`Retry-After` header and `details.retryAfter`, budgets per user and per Space).
- Over is red: `status.over > 0` is the red state.
- New endpoint `GET /v1/spaces/{spaceId}/activity`, see `activity.md`.

## Current contract (BUSINESS_LOGIC 0.10): read this first
This file grew in layers. Slices 1 to 2 below were written for weekly billing cycles, which were **removed** (BUSINESS_LOGIC 0.9). Where a slice section and this section disagree, **this section and "Slice 3" win**. Slice 4 (members, roles, requests) is in `features/spaces/spec.md`.

**Removed:** `GET .../cycle`, `GET .../cycles/{cycleId}`, `history?period=`, the `cycle` object in every write reply, `POST .../delete` (deletion is now a request), the errors `cycle_closed` and `date_out_of_cycle`, and `cycleLengthDays` and `collectionDay` on the Space.

**Current endpoints** (all under `/v1/spaces/{spaceId}`, caller must be an active member, reads `GET`, writes `POST`)

| Endpoint | Who | Notes |
|---|---|---|
| `GET summary?month=YYYY-MM` | member | `{ period, status, month, me, days, lastReset }`. Only the current and previous month. |
| `GET members?month=YYYY-MM` | member | Any past month. Member has `share`, `paidIn`, `balance` since the last reset and `monthShare`. |
| `GET expenses?date=` | member | One day, oldest first. Soft-deleted expenses are not listed, so the list matches the day total (a client that shows Undo keeps the deleted one from the delete reply). |
| `POST expenses`, `expenses/{id}/update`, `.../delete`, `.../restore` | Owner, Editor | Reply `{ expense, summary }`. Idempotent create by client `id`. |
| `GET topups`, `POST topups` | member (`POST`: Owner only) | List since the last reset. Reply `{ topUp, summary }`. |
| `GET days/{date}`, `POST days/{date}/attendance` | member, Owner/Editor | Reply `{ day, summary }`. |
| `GET days?from&to&payerId` | member | At most 62 days, any age, newest first. |
| `GET history?from&to&group=week\|month\|year&cursor` | member | `{ items, nextCursor, total, resets }`. |
| `POST reset` | Owner | `{ confirmName, note? }` returns `{ summary }`. |

Plus, from `features/spaces/spec.md` Slice 4: `rename`, `members/{id}/role`, `requests` (create, list, approve, reject, cancel), `GET /v1/requests/open-count`, `delete-check`, `leave`.

**Changed shapes:** every write reply carries `summary` where it carried `cycle`. `ExpenseResult = { expense, summary }`, `TopUpResult = { topUp, summary }`, `AttendanceResult = { day, summary }`.

**Errors:** `period_locked` 422 (date before last month or before the last reset), `date_in_future` 422, plus the existing `version_conflict`, `forbidden`, `not_found`, `validation_failed`.

**Open items:** only the current and previous month can be asked for in `summary`, and edits are limited to the same window (6.4).

## Behaviour
- **Cycle:** one open cycle per Space (6.1). The client shows it, it never creates or closes it in this slice. The server creates the first cycle with the Space (start = creation date in the Space timezone).
- **Cost status (7.5):** `available = fundAtStart + topUps`, `spent`, `over = outstanding Advances`. Over: red, icon, "Over by N". Within: green, icon, "N left". Equal is green with 0 left. All numbers come from the server.
- **Daily totals:** one row per date in the cycle that has at least one expense: `date` (Space timezone, `YYYY-MM-DD`), `total`, `count`. Newest first. Deleted expenses are not counted.
- **Add expense (Owner, Editor):** `amount` (positive integer), `fundingSource` (`FUND` default, `PERSONAL`), `date` (default today in the Space timezone, within the open cycle), `payerId` (default me), optional `note` (max 200 chars). Allocation is always `SHARED` in this slice. Any active member may pay a `FUND` expense (2026-12-14, no collector role). `PERSONAL` creates an Advance for the payer (R-FUND-2).
- **Edit / delete:** Owner and Editor, any expense in the open cycle (5.3), with `version`. Stale version: `409 version_conflict` with the latest expense in `details.current`, the client shows it and asks. Delete is a soft delete. `restore` brings it back (undo) while the cycle is open.
- **My total (7.5 member card):** `yourCost` (my share), `paidIn`, `overBy = max(0, yourCost - paidIn)`, `credit = max(0, paidIn - yourCost)`. Extra and "please pay" arrive with top-up requests (slice 2).
- **Members:** list of active members with `displayName`, `role`, `isMe` (true for the caller, so the client can default the payer), `share`, `paidIn`, `balance`. Everyone can read it (3.3).
- **Shares:** server computes with 7.2 (person-days, largest remainder, sum exact). With no attendance data every member is present every day.
- **Viewer:** read only. Add, edit, delete answer `403 forbidden`.

## API and data changes
All endpoints need `Authorization: Bearer <accessToken>`, use the envelope in `api/CONVENTIONS.md`, and the caller must be an active member (else `404 not_found`). Reads are `GET`, writes `POST`. Amounts are integers in the Space currency's smallest unit.

| Endpoint | Who | Request | Success |
|---|---|---|---|
| `GET /v1/spaces/{spaceId}/cycle` | member | none | `200 { cycle, status, me, days }` |
| `GET /v1/spaces/{spaceId}/members` | member | none | `200 { items: [Member] }` |
| `GET /v1/spaces/{spaceId}/expenses?date=YYYY-MM-DD` | member | none | `200 { items: [Expense] }` (one day, oldest first, at most 200, soft-deleted expenses omitted) |
| `POST /v1/spaces/{spaceId}/expenses` | Owner, Editor | `{ id?, amount, fundingSource, payerId?, date?, note? }` | `201 { expense, cycle }`, replay `200`, `id` collision `409 conflict` |
| `POST /v1/spaces/{spaceId}/expenses/{expenseId}/update` | Owner, Editor | `{ version, amount, fundingSource, payerId, date, note }` | `200 { expense, cycle }` |
| `POST /v1/spaces/{spaceId}/expenses/{expenseId}/delete` | Owner, Editor | `{ version }` | `200 { expense, cycle }` |
| `POST /v1/spaces/{spaceId}/expenses/{expenseId}/restore` | Owner, Editor | `{ version }` | `200 { expense, cycle }` |

`update` replaces all editable fields. Every write answers with the new `cycle` object so the client shows the server's numbers at once.

```json
cycle   = { "cycle": { "id": "uuid", "startDate": "YYYY-MM-DD", "endDate": "YYYY-MM-DD", "state": "open" },
            "status": { "available": 100000, "spent": 120000, "over": 20000, "left": 0 },
            "me": { "yourCost": 31111, "paidIn": 25000, "overBy": 6111, "credit": 0 },
            "days": [ { "date": "2026-12-12", "total": 15000, "count": 2 } ] }
Expense = { "id": "uuid", "amount": 15000, "fundingSource": "FUND|PERSONAL", "allocation": "SHARED",
            "payer": { "id": "uuid", "displayName": "Aye" }, "date": "YYYY-MM-DD", "note": "Rice",
            "createdBy": { "id": "uuid", "displayName": "Aye" }, "version": 3,
            "deleted": false, "createdAt": "RFC 3339", "updatedAt": "RFC 3339" }
Member  = { "id": "uuid", "displayName": "Aye", "role": "owner|editor|viewer", "isMe": true,
            "share": 31111, "paidIn": 25000, "balance": -6111 }
```
`status.over` and `status.left` are never both above 0. `spent`, `available` and the member numbers obey the invariants in 13 (`F >= 0`, `AO >= 0`, `sum of balances = F - AO`).

Error codes (in addition to CONVENTIONS):

| Code | Status | When |
|---|---|---|
| `validation_failed` | 400 | amount not a positive integer, note too long, bad date, unknown `fundingSource` |
| `forbidden` | 403 | Viewer writes |
| `not_found` | 404 | Space, expense or member not visible to the caller |
| `version_conflict` | 409 | stale `version`, `details.current` holds the latest Expense |
| `cycle_closed` | 422 | date or expense belongs to a closed cycle (6.4) |
| `date_out_of_cycle` | 422 | date is outside the open cycle or before the payer joined |

## Acceptance scenarios (extend BUSINESS_LOGIC 17, numbers assigned on merge)
L1. Add default: Editor adds 15,000 (FUND, SHARED, today, me). The day row shows 15,000, status updates from the server's reply. Maps to 17.4 when it exceeds the Fund.
L2. Red (17.5): 100,000 collected (seeded), cost 120,000. Status "Over by 20,000", my card "over by" matches the server, member overages 6,111 / 6,111 / 6,111 / 1,667 with D absent (needs attendance, otherwise equal split).
L3. Green (17.6): 100,000 collected, cost 80,000. "20,000 left", no overage.
L4. Exact amounts (17.3): 100,000 among 3 members shows 33,334 / 33,333 / 33,333.
L5. Edit by another member (17.13): C edits A's expense, version increments, totals recompute.
L6. Stale edit: two devices edit version 3. The second gets `version_conflict`, the app shows the latest and asks.
L7. Closed cycle (17.14): dating an expense in a closed cycle answers `cycle_closed`.
L8. Delete and undo: delete lowers the day total, Undo restores it, one expense remains.
L9. Idempotent add: the same `id` and body sent three times creates one expense.
L10. Viewer: add, edit and delete answer `forbidden`, the app hides the buttons.
L11. FUND payer (2026-12-14): an Editor adds `FUND` with themself as payer and it succeeds, there is no collector role.

## Slice 1.1 (added 2026-12-12 at the product owner's request): top-ups, day detail, attendance per day
Rules: BUSINESS_LOGIC 3.3, 7.1 (attendance), 7.2 (shares), 7.4 R-FUND-3, 7.6 (collecting, tracking only), 13.

- **Top-up (Owner only):** the Owner records cash received from a member: `memberId`, `amount` (positive integer), `date` (default today, inside the open cycle), client `id`. R-FUND-3 on the server: the amount first repays outstanding Advances (oldest first), the rest goes to the Fund, and the member's `paidIn` grows by the full amount. A non-collector gets `403 forbidden`. Everyone can read the list. Correcting a wrong top-up is out of scope (needs the dispute and reversal rules in 7.6).
- **Ledger order:** the Fund and Advances are replayed in the order entries were recorded (`createdAt`), not by their date field. A top-up repays the Advances outstanding when it is recorded, even if it is dated earlier.
- **Day detail:** for one day the client shows the day `total`, how many members were present, and `perPerson`: that day's total split equally among the members present that day, largest remainder, sums exactly to the total. It is informational. A member's real share for the cycle stays person-days over the whole cycle (7.2), because bulk groceries are eaten over several days. The screen says so in one sentence.
- **Attendance per day (7.1):** each member is `present` by default. Owner and Editors set it for anyone, Viewers cannot (3.3). Setting someone absent removes them from that day's split and from the cycle's person-days. Every change answers with the new `cycle` numbers. Closed cycle: `cycle_closed`.

| Endpoint | Who | Request | Success |
|---|---|---|---|
| `GET /v1/spaces/{spaceId}/topups` | member | none | `200 { items: [TopUp] }` (open cycle, newest first) |
| `POST /v1/spaces/{spaceId}/topups` | Owner | `{ id?, memberId, amount, date? }` | `201 { topUp, cycle }`, replay `200`, `id` collision `409 conflict` |
| `GET /v1/spaces/{spaceId}/days/{date}` | member | none | `200 { day }` |
| `POST /v1/spaces/{spaceId}/days/{date}/attendance` | Owner, Editor | `{ memberId, present }` | `200 { day, cycle }` |

```json
TopUp = { "id": "uuid", "member": { "id": "uuid", "displayName": "Aye" }, "amount": 25000, "date": "YYYY-MM-DD", "recordedBy": { "id": "uuid", "displayName": "Aye" } }
Day   = { "date": "YYYY-MM-DD", "total": 90000, "presentCount": 3, "perPerson": 30000,
          "members": [ { "id": "uuid", "displayName": "Aye", "isMe": true, "present": true, "share": 30000 } ] }
```
`members[].share` is that member's part of the day (0 when absent). Same error codes as the rest of this spec, plus `validation_failed` for a bad amount, date or unknown member.

Scenarios: L12 the Owner records 25,000 from B with an open Advance of 20,000: Advance repaid, 5,000 to the Fund, B's `paidIn` +25,000 (17.9). L13 an Editor records a top-up: `forbidden` (17.11). L14 D marked absent on one day: that day's `perPerson` rises, D's cycle share drops, the shares still sum to the cost (17.2). L15 Viewer toggles attendance: `forbidden`.

## Slice 2 (added 2026-12-14): top tabs, daily filter, quick add, history
Rules: BUSINESS_LOGIC 6.6, 6.7 (R-HIST-1 to 5), 3.3, 5.2, 7.5. No change to money rules.

**Space screen.** The cost status card stays on top. Under it, four top tabs (a scrollable tab strip so labels never clip):
1. **Daily spend:** one row per day with that day's total (empty days show 0 and "Nothing recorded"). Filter by period (this cycle, last 7 days, date range) and by payer. A `+` on each row adds an expense for that day (Owner and Editor). A date picker opens any day of the cycle.
2. **Top-ups and people:** the fund (collected, record top-up for the Owner), my breakdown, every member's cost (share), paid in and over or left, and the top-up list.
3. **History:** a Weeks, Months, Years switch. Weeks rows are cycles and open a cycle detail. Month and year rows are totals only.
4. **Settings:** Space info, members (name, role, no email), Invite members (Owner, Editor), Leave space, Delete space (Owner). Rules in BUSINESS_LOGIC 10.5. Rename, role and collector changes, ownership transfer and archive are later.

| Endpoint | Who | Request | Success |
|---|---|---|---|
| `GET /v1/spaces/{spaceId}/days?from=YYYY-MM-DD&to=YYYY-MM-DD&payerId=` | member | none | `200 { items: [DayTotal], total }` one item per day from `from` to `to` (newest first, zeros included), `total` is the sum. `payerId` optional. Range at most 62 days and inside the open cycle, else `400 validation_failed`. |
| `GET /v1/spaces/{spaceId}/history?period=cycle\|month\|year&cursor=` | member | none | `200 { items: [HistoryRow], nextCursor }` newest first, 20 per page |
| `GET /v1/spaces/{spaceId}/cycles/{cycleId}` | member | none | `200 { cycle, status, members: [Member] }` for any cycle of the Space (closed ones come from the snapshot) |
| `GET /v1/spaces/{spaceId}` | member | none | `200 { space }` (existing, now also `cycleLengthDays`, `collectionDay` 0 to 6 with 0 = Sunday) |
| `GET /v1/spaces/{spaceId}/delete-check` | Owner | none | `200 { allowed, reasons: [code] }`, reasons from `open_dues`, `outstanding_advances`, `fund_not_zero`, `recent_activity` |
| `POST /v1/spaces/{spaceId}/delete` | Owner | `{ confirmName }` | `200 {}` (starts the 30-day grace, 10.2). `422 delete_blocked` with `details.reasons`, `400 validation_failed` if `confirmName` is not the exact name |
| `POST /v1/spaces/{spaceId}/leave` | member | `{}` | `200 {}`. The Owner gets `422 owner_must_transfer` |

```json
HistoryRow = { "key": "cycle id | 2026-12 | 2026", "period": "cycle|month|year",
               "startDate": "YYYY-MM-DD", "endDate": "YYYY-MM-DD",
               "spent": 120000, "topUps": 100000, "expenseCount": 14,
               "state": "open|closed|settled", "over": 20000, "left": 0 }
```
`state`, `over` and `left` appear only on `period=cycle` rows. `startDate` and `endDate` bound the month or year for the other periods. The existing `GET cycle` keeps its `days` for the status card.

Errors: as above, plus `not_found` for an unknown `cycleId`. A former member gets `404`.

Scenarios: L20 Settings shows info and members without emails. L21 Owner opens Delete with an open Advance and activity today: both reasons shown, nothing deleted, `delete` answers `422 delete_blocked` (17.25). L22 Editor sees no Delete (`forbidden` if called, 17.21). L23 the Owner has no Leave button and `leave` answers `owner_must_transfer`. L24 after Delete succeeds the Space leaves the list.
Scenarios: L16 daily list shows empty days as 0 and a filter by payer changes day totals but not the status card (17.24). L17 quick add on yesterday's row opens the sheet with that date and saves to that day. L18 History weeks row of a closed cycle equals its snapshot, month totals equal the sum by expense date (17.26). L19 Viewer sees all three tabs but no `+` and no Record top-up.

## Slice 3 (added 2026-12-14): calendar months, running balance, reset, History range filter
Supersedes every "cycle" part of slices 1 to 2. Rules: BUSINESS_LOGIC 0.9 sections 6.1 to 6.7, 7.2, 7.3, 7.5, 10.5, R-HIST-1 to 5. There is no cycle, no `cycle_closed`, no `date_out_of_cycle`, no `cycles/{id}`, and Space no longer has `cycleLengthDays` or `collectionDay`.

**Changed endpoints**

| Endpoint | Replaces | Notes |
|---|---|---|
| `GET /v1/spaces/{spaceId}/summary?month=YYYY-MM` | `GET .../cycle` | `month` optional, default the current month in the Space timezone. Only the current and previous month are allowed, else `400 validation_failed`. |
| `GET .../members?month=YYYY-MM` | `GET .../members` | `month` optional (default current), any past month. `monthShare` is that month's share. Used by the History month row. |
| `GET .../days?from&to&payerId` | same | Range may reach any month (at most 62 days, 3 years back), days outside the edit window are read-only. |
| `GET .../history?from=YYYY-MM-DD&to=YYYY-MM-DD&group=week\|month\|year&cursor=` | `history?period=` | Range at most 3 years. Returns `{ items, nextCursor, total, resets }`. |
| `POST .../reset` | new | Owner only. `{ confirmName, note? }`. `200 { lastReset, summary }`. `400 validation_failed` if `confirmName` is not exact, `403 forbidden` for non-Owner. |

All writes (`expenses`, `topups`, `days/{date}/attendance`) now answer with `summary` where they answered with `cycle`, and refuse a date outside the edit window (6.4) with `422 period_locked` (before last month or before the last reset) or `422 date_in_future`.

```json
summary = { "period": { "month": "2026-12", "startDate": "2026-12-01", "endDate": "2026-12-31", "editableFrom": "2026-11-01" },
            "status": { "available": 100000, "spent": 95500, "over": 0, "left": 4500 },
            "month":  { "spent": 95500, "topUps": 100000 },
            "me":     { "yourCost": 25467, "paidIn": 25000, "overBy": 467, "credit": 0, "monthCost": 25467 },
            "days":   [ { "date": "2026-12-14", "total": 8000, "count": 1 } ],
            "lastReset": { "date": "2026-11-20", "left": 4000, "over": 0, "note": "New year" } }
Member  = { "id": "uuid", "displayName": "Aye", "role": "editor", "isMe": false,
            "share": 25467, "monthShare": 25467, "paidIn": 25000, "balance": -467 }
HistoryRow = { "key": "2026-12-07 | 2026-12 | 2026", "group": "week|month|year",
               "startDate": "YYYY-MM-DD", "endDate": "YYYY-MM-DD", "spent": 120000, "topUps": 100000, "expenseCount": 14 }
history   = { "items": [HistoryRow], "nextCursor": null, "total": { "spent": 0, "topUps": 0, "expenseCount": 0 },
              "resets": [ { "date": "2026-11-20", "left": 4000, "over": 0, "note": "New year" } ] }
```
`status` is the running balance since `lastReset` (6.2): `available` all top-ups, `spent` all costs, `over` outstanding Advances, `left` the Fund when `over` is 0. `status.over` and `status.left` are never both above 0. `month` is this calendar month's spending and top-ups only. `me` and each member's `share`, `paidIn`, `balance` are also since the last reset, while `monthShare` and `monthCost` are this month only (7.2). `lastReset` is null when the Space was never reset. `editableFrom` is the first day that accepts changes (first of last month, or the last reset date if later). A day is editable when it is on or after `editableFrom` and not after today (6.4).

Week keys are the Monday date. Week and month groups are clipped to the range (R-HIST-2). A month row opens `members?month=` for that month.

**Screens (iOS)**
- Space screen: the cost card shows the running status (red or green, icon plus words) and a line "This month: spent X, topped up Y". Tabs: Daily spend, Top-up, History, Settings.
- Daily spend: period menu (This month, Last month, Last 7 days, Choose dates) and Paid by. Quick add `+` and "Open a day" only inside the edit window.
- Top-up tab: collected since the reset, my breakdown (cost so far, paid in, over or left), each person's cost this month plus their running over or left, top-up list.
- History tab: the same filter bar pattern, presets (This month, Last month, Last 3 months, This year, Choose dates) plus a Group by menu (Weeks, Months, Years), a total on top, row list, reset markers, month rows open the month detail.
- Settings tab: info without cycle fields, members, invite, **Reset balance** (Owner), leave, delete. Reset shows what will be cleared (status and `lastReset`), says credits and debts are forgiven, needs the typed Space name and an optional note.

Scenarios: L25 running balance (17.27). L26 Reset by the Owner clears status and member positions, History keeps everything, an older entry is `period_locked` (17.28). L27 a non-Owner gets `403` and sees no Reset. L28 Daily spend "Last month" lists last month's days and quick add still works there (inside the window), "Choose dates" over October is read-only. L29 History range 1 Nov to 14 Dec grouped by Months and by Weeks adds up to the same total (17.26). L30 a future date is `date_in_future`.

## Flagged concerns
- **Money correctness:** shares, Fund and Advances are server only. A client preview that disagrees with the server is a client bug. Human review for all money code.
- **Personal data:** expenses and member totals are financial data tied to individuals. Check with Legal or the Data Protection lead before sharing real household data outside the team (including to an AI tool). Logs and crash reports carry no names or amounts.
- **Concurrency:** `version` on every edit, never overwrite silently (13).
- **Cost trap:** the cycle endpoint recomputes per request. Compute from the ledger with an index on (space, date), cache per cycle version if needed.
- **Slice order risk:** without top-up recording, Fund is always 0 and status is always red on real data.

## Out of scope
Top-up recording and requests, attendance, `SPECIFIC` allocation, categories, receipt photos, cycle close and reopen, offline queue for expenses (the client still sends `id`), notifications, audit feed screen, export.
