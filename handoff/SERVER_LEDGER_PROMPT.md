# Server prompt: ledger (calendar months, running balance, history), members, roles, requests

How to use: open a Claude Code session with the working directory set to `ZayWalServer`, then paste everything inside the block below. Auth phase 1 and the Spaces API (access-token middleware, spaces, invites) must already be merged.

```text
You are extending the ZayWal server (Go, Echo v5, Postgres 18, Valkey, Podman). ZayWal is a shared-household expense ledger, not a wallet: no money moves in the app, collectors hold cash and the app records, calculates and notifies. Sibling repos: ../zaywal-docs (shared docs, the contract), ../ZayWalIOS (reference client, built against this API on fakes), ../ZayWalAndroid.

GOAL
Build the ledger and Space management API exactly as specified, so both mobile apps can switch from their fakes to this server. The server is the authority for every money number.

READ FIRST, in this order
1. ../zaywal-docs/BUSINESS_LOGIC.md version 0.10: sections 3 (roles, matrix, R-ROLE-5), 5 (expenses), 6 (calendar, running balance, reset, edit window, daily view, history), 7 (shares, Fund, Advances, status), 9 (leaving, removal by vote, requests), 10 (deletion, ownership transfer, settings), 13 (invariants), 14, 17 (scenarios 17.24 to 17.33).
2. ../zaywal-docs/features/ledger/spec.md: start at "Current contract" at the top, then "Slice 3". The older slice sections talk about billing cycles, which were removed. Where they disagree, "Current contract" and "Slice 3" win.
3. ../zaywal-docs/features/spaces/spec.md: "Slice 4" (rename, roles, requests, ownership transfer) and the invite and Space sections already built.
4. ../zaywal-docs/api/CONVENTIONS.md (envelope, idempotent creates, errors) and ../zaywal-docs/features/offline/spec.md.
5. Your own CLAUDE.md, constitution and the existing auth and Spaces code. Follow their patterns.
6. Reference only: ../ZayWalIOS/ZayWalIOS/Features/Ledger and ../ZayWalIOS/ZayWalIOS/Features/Spaces (the FakeLedgerRepository and FakeMembershipRepository show the exact rules the client expects, including replay order, shares and request voting).

DECISIONS ALREADY MADE (do not ask again)
- No billing cycles, no collection day, no closing. Time is read in the Space timezone. The main unit is the calendar month. Weeks (Monday to Sunday) and years only group History.
- Running balance (6.2): everything collected against everything spent since the last reset, replayed in the order entries were RECORDED (created_at), not by their date field. Top-up repays outstanding Advances oldest first, the rest goes to the Fund (R-FUND-3). FUND expense takes from the Fund, the shortfall becomes an Advance. PERSONAL expense is an Advance of the full amount. Red when Advances are outstanding. Exactly equal is green with 0 left.
- Reset (6.3): Owner only, `confirmName` must be the exact Space name, optional note up to 200 chars. It stores date (today in the Space timezone), left or over, note. From the reset date the Fund, Advances, paid in, shares and status start from zero, credits and debts are forgiven. Nothing is deleted. Entries before the reset become read only. Notify everyone, not mutable.
- Edit window (6.4): add, edit, delete and restore of expenses, attendance and top-ups are allowed only for dates in the current or previous month, not before the last reset date, and not after today. Otherwise 422 `period_locked` or `date_in_future`.
- Shares (7.2): person-days over the calendar MONTH, largest remainder, exact sum. A member's `share` and `balance` are the sum since the last reset, `monthShare` is that month only. The per-day `perPerson` figure is informational.
- Money is integer whole units (MMK, USD cents). Never float.
- Roles (R-ROLE-5): the Owner changes any other member between Editor and Viewer with no approval. A member may lower their own role (Editor to Viewer) with no approval, never raise it. The Owner can never lower their own role, nobody can be set to Owner directly. Only an ownership transfer moves the Owner role.
- Requests (9.2, 9.2a, 10.2, 10.3): types `removal`, `delete_space`, `ownership_transfer`.
  - removal: started by Owner or Editor. Voters are active members except the target. Requester counts as one approval. Done when approvals are more than half of the voters (1 voter needs 1, 2 voters need 2). One Owner rejection cancels it unless the Owner is the target. Expires in 48 hours. One open removal per target.
  - delete_space: started by the Owner. Voters are every other active member, all must approve. One rejection or expiry cancels it. Expires in 7 days. The delete-check (open dues, outstanding Advances, Fund not zero, activity in the last 15 days) runs when the request is created and again when the last approval arrives. Opening or voting on this request is not activity. Space with one member (the Owner) needs no approval: it completes at once. On completion the Space goes to PENDING_DELETION for 30 days (restorable by the Owner), then purge.
  - ownership_transfer: started by the Owner, the target must be an active member and is the only voter. Expires in 7 days. On approval roles swap (old Owner becomes Editor).
  - Removal of the Owner by vote: ownership auto-transfers to the longest-tenured active Editor (9.4). Requests involving a removed member end as cancelled.
  - A voter can change Approve to Reject until the request completes, never the other way. Same vote twice: 409 `already_voted`. Finished requests stay visible for 30 days. The server computes `approvals`, `needed`, `myVote`, `canVote`, `canCancel`. The client never decides an outcome.
- Space list: the Space object also returns `joinedAt` (when the caller became an active member, a rejoin is a new time) next to `createdAt`. `GET /v1/spaces` should default to newest `joinedAt` first. The client sorts by it (Latest joined, Oldest joined, Name).
- Former members: shares are charged through the leave date inclusive (9.3). A removed member loses access (404 not_found).

BUILD, IN ORDER (small PRs, one per step, conventional commits, branch from develop)
1. Schema and migrations: ledger entries (expenses, top-ups, attendance, resets) with created_at recording order, optimistic `version` on expenses, soft delete, client ids for idempotency. Resets table. Requests and votes tables. Indexes for month and day queries.
2. Core ledger engine as a pure, well tested function: replay since last reset, Fund, Advances, status (available, spent, over, left), month totals, shares by person-days, member balances. Property tests for the invariants in 13 (F >= 0, AO >= 0, sum of balances = F - AO, shares sum exactly to the cost).
3. Write endpoints: expenses (create idempotent, update with version, delete, restore), top-ups (collector only, idempotent), attendance. Each answers with the new `summary`. Edit window checks.
4. Read endpoints: summary, members (with month), expenses by day, top-ups, day detail, days range (at most 62 days), history (from, to, group, cursor, total, resets, 3 year cap, weeks clipped to the range, totals add up).
5. Reset.
6. Space management: GET space (no cycle fields), rename (Owner, 1 to 60 chars), role change, delete-check, leave (Owner gets 422 `owner_must_transfer`).
7. Requests engine and endpoints (create idempotent by client id, list open and closed, approve, reject, cancel, GET /v1/requests/open-count) with expiry (a scheduled job plus lazy expiry on read) and completion side effects. Race safe voting: concurrent last votes complete the request exactly once.
8. Notifications are phase 12: leave clear hooks, do not build push now.

CONTRACT (hard requirements)
- Exactly the endpoints, shapes and error codes in the spec: summary, members, expenses, top-ups, days, history, reset, rename, role, requests, delete-check, leave. Responses are wrapped: `{ space }`, `{ member }`, `{ request }`, `{ expense, summary }`, `{ topUp, summary }`, `{ day, summary }`, `{ items }`. If the contract must change, propose the doc change first.
- Errors: `validation_failed` 400, `forbidden` 403, `owner_role_locked` 403, `not_a_voter` 403, `not_found` 404, `member_not_found` 404, `version_conflict` 409, `conflict` 409 (id reuse), `request_exists` 409, `request_closed` 409, `already_voted` 409, `delete_blocked` 409 with `details.reasons`, `period_locked` 422, `date_in_future` 422, `collector_required` 422, `owner_must_transfer` 422.
- A non-member or former member gets 404, same as missing.
- Idempotent creates (expense, top-up, request): same id and same body replays 200 with the original, a different body or another user's id is 409 conflict with an identical body. Race safe, prove it with a concurrent test.

SECURITY AND ORG RULES (non-negotiable)
- Secure by design. Parameterised queries only. Least privilege DB role. No hardcoded secrets. TLS in transit, encryption at rest.
- Roles and collector rights are enforced on the server (R-ROLE-3). Check role on every write.
- Logs never contain names, emails, amounts, notes, tokens or invite tokens. Log requestId, route, status, duration.
- Audit trail (11): expenses, attendance, top-ups, resets, role changes, requests and votes.
- Money and member data tied to individuals is regulated: remind me to check with Legal or the Data Protection lead before any real household data leaves the team.
- Never disable TLS verification or bypass auth, not even for tests. Terraform for any AWS work, assume a multi-account setup. Flag single points of failure, cost traps and vendor lock-in you notice.
- Write plainly. Never use em dashes in anything you write for me.
- Use at most 5 subagents in total, only when they save real effort.

VERIFY (do it, do not just claim it)
- Build and run all tests, paste the real ending lines. Cover scenarios 17.24 to 17.33 and L12 to L30 from the specs: running balance and red status, reset forgiving credits, period_locked, History totals adding up for weeks, months and years, role rules, removal majority with the Owner block, delete needs everyone, one member deletes at once, transfer needs the target, concurrent voting and replay.
- Run the server under Podman and call every endpoint with curl against the real stack.
- Then ask me to point the iOS simulator build at it (ZAYWAL_LIVE_LEDGER=1 and ZAYWAL_LIVE_MEMBERSHIP=1) and run the flows end to end. Do not ask for OTP codes by reading my inbox or logs.
- Run SAST, dependency and secret scans if the pipeline has them. Report outcomes faithfully, including anything skipped.

DO NOT
- Do not commit, push or open PRs without asking me. Do not change the shared docs without telling me.
- Do not add ATS-style exceptions, plaintext listeners or auth bypasses.
- Do not compute or round money with floating point.
```
