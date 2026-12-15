# Spec: Spaces (from intent.md 2026-12-11)

## Behaviour
Rules: BUSINESS_LOGIC 3 (roles), 5.1 (create), 8 (invitations), 14 (security).

- **Home:** lists my Spaces (name, my role, member count). Empty state offers Create and Join.
- **Create:** name (1 to 60 characters after trimming, at least one letter, number or mark, no control or invisible characters), currency (`MMK` default, `USD`), optional IANA `timezone` (the client sends the device timezone; a missing or unknown value falls back to the server default `Asia/Yangon`, it is not an error), optional client `id` (UUID v4, idempotent create, see `api/CONVENTIONS.md` 0.4). Cycle length 7 days and collection day Sunday are server defaults in this phase. The creator becomes Owner, first Collector and first active member.
- **Invite (Owner or Editor):** creates a token. Default life 24 hours, up to 7 days. Optional `maxUses`. Creating a new invite does not cancel older ones. An Owner can revoke an invite.
- **Join:** the client first calls `preview` (no side effect) and shows the Space name and member count. The user taps Join, the client calls `accept`. A user who is already an active member gets `alreadyMember: true` and nothing changes, even if the invite has since expired or used up its `maxUses` (a retry after a lost reply must succeed). A user who was removed earlier joins again with a fresh membership (8.7).
- **Link and QR:** `zaywal://join/<token>`. The QR holds the same text. The token is 43 characters of base64url (32 random bytes). It is stored hashed on the server and shown once at creation.
- **Logged-out user:** the client keeps the pending token in memory only, shows login or sign-up, then continues with `preview` (8.3, BUSINESS_LOGIC 4).

## Rules touched
R-ROLE-1 to R-ROLE-3. 5.1.1 to 5.1.5. 8.1 to 8.4, 8.7, 8.8. No money rules or invariants.

## API and data changes
All endpoints need `Authorization: Bearer <accessToken>` and use the envelope in `api/CONVENTIONS.md`. Reads use `GET` with no body.

| Endpoint | Who | Request | Success |
|---|---|---|---|
| `GET /v1/spaces` | signed in | none | `200 { items: [Space] }` (the complete list of my active memberships, no paging while the limit is 50; clients replace their cache with it) |
| `POST /v1/spaces` | signed in | `{ id?, name, currency, timezone? }` | `201 { space }`, replay of the same `id` and body `200 { space }`, `id` collision `409 conflict` |
| `GET /v1/spaces/{spaceId}` | member | none | `200 { space }` |
| `POST /v1/spaces/{spaceId}/invites` | Owner, Editor | `{ expiresIn?, maxUses? }` | `201 { invite }` |
| `POST /v1/spaces/{spaceId}/invites/{inviteId}/revoke` | Owner | `{}` | `200 {}` |
| `POST /v1/invites/preview` | signed in | `{ token }` | `200 { space: { name, memberCount }, expiresAt, alreadyMember }` |
| `POST /v1/invites/accept` | signed in | `{ token }` | `200 { space, alreadyMember }` |

```json
Space  = { "id": "uuid", "name": "Our House", "currency": "MMK", "timezone": "Asia/Yangon", "role": "owner|editor|viewer", "memberCount": 3, "joinedAt": "RFC 3339", "createdAt": "RFC 3339" }
Invite = { "id": "uuid", "token": "43 chars base64url", "link": "zaywal://join/<token>", "expiresAt": "RFC 3339", "maxUses": null }
```

`expiresIn` is whole seconds, 60 to 604800 (default 86400). `maxUses` is 1 to 20 or null.

Error codes (in addition to those in CONVENTIONS):

| Code | Status | When |
|---|---|---|
| `validation_failed` | 400 | bad name, currency, `expiresIn`, `maxUses`, or a token that is not 43 base64url characters |
| `forbidden` | 403 | not Owner or Editor on invite create, not Owner on revoke |
| `not_found` | 404 | Space does not exist or the caller is not a member (same reply, so existence is not revealed) |
| `invite_invalid` | 404 | token unknown or revoked (same reply for both) |
| `invite_expired` | 410 | token expired or `maxUses` reached, for a caller who is not yet an active member |
| `space_full` | 409 | Space already has 20 active members |
| `space_limit_reached` | 409 | caller reached the per-user Space limit [DEFAULT 50] |
| `rate_limited` | 429 | too many requests, `details.retryAfter` |
| `token_expired` | 401 | **access token** expired: refresh once and retry |
| `token_invalid` | 401 | access token invalid or session revoked: sign out |

Rate limits [DEFAULT, server config]: create Space 20 per hour per user. Invite create 30 per hour per user. `preview` and `accept` 20 per 10 minutes per user and 60 per 10 minutes per IP. Preview must not let anyone test tokens faster than that.

## Acceptance scenarios (extend BUSINESS_LOGIC 17, numbers assigned on merge)
S1. Create: a user creates "Our House" and becomes Owner. It appears on Home with role owner and memberCount 1.
S2. Many Spaces: the same user creates a second Space and joins a third. Home lists all three.
S3. Invite and join (17.1, without notifications): the Owner creates an invite. B scans the QR, sees "Our House, 1 member", taps Join, and lands as Editor. memberCount becomes 2.
S4. Link while logged out: B opens the link, signs up, and the preview continues automatically.
S5. Preview has no side effect: previewing does not change memberCount or `maxUses`.
S6. Already a member: accept returns `alreadyMember: true`, no second membership, no `maxUses` consumed. This wins over expired or used-up (S7) for an active member, on both `preview` and `accept`. Revoked or unknown tokens stay `invite_invalid` for everyone.
S7. Expired or exhausted, for a caller who is not an active member: `invite_expired`. Revoked or unknown token: `invite_invalid` with the same body for both.
S8. Space full: the 21st member gets `space_full`.
S9. Viewer cannot invite: `forbidden`. A non-member reading a Space gets `not_found`.
S10. Removed member rejoins with a fresh invite and gets a fresh membership (8.7).
S11a. Idempotent create: the same `POST /v1/spaces` with the same `id` and body sent three times creates one Space. The second and third answer `200` with the same Space. A different body with that `id` answers `409 conflict`.
S11. Rate limit: repeated `preview` or `accept` returns `429` with `details.retryAfter`.

## Slice 4 (added 2026-12-14): rename, roles, removal, requests, ownership transfer
Rules: BUSINESS_LOGIC 0.10 sections 3.3 (matrix), R-ROLE-5, 9.2, 9.2a, 10.2, 10.3, 10.5. This changes slice 2's direct `POST .../delete`: **deletion is now a request** and the direct endpoint is removed. `POST .../leave` and `GET .../delete-check` are unchanged. `delete-check` answers the same four reasons and is also run when the request is created and when the last approval arrives.

| Endpoint | Who | Notes |
|---|---|---|
| `POST /v1/spaces/{id}/rename` `{name}` | Owner | 1 to 60 chars. `403 forbidden` otherwise, `400 validation_failed`. Returns the Space. |
| `POST /v1/spaces/{id}/members/{memberId}/role` `{role}` | Owner for others, any member for self | `role` is `editor` or `viewer`. A self change may only lower (`editor` to `viewer`). Owner on self or any change to or from `owner`: `403 owner_role_locked`. Raising your own role: `403 forbidden`. Returns the Member. |
| `POST /v1/spaces/{id}/requests` `{type, targetMemberId?, confirmName?, id}` | see type | `id` client UUID (idempotent). Types below. Returns the Request. |
| `GET /v1/spaces/{id}/requests?status=open\|closed` | any active member | Open ones, or finished within 30 days. |
| `GET /v1/requests/open-count` | any user | `{count}` of open requests waiting on me, across all my Spaces (for a badge). |
| `POST /v1/spaces/{id}/requests/{requestId}/approve` | voters | Once. Completes the action when the rule is met. |
| `POST /v1/spaces/{id}/requests/{requestId}/reject` | voters | Cancels the request, except where only the Owner's rejection blocks (removal). |
| `POST /v1/spaces/{id}/requests/{requestId}/cancel` | requester | Only while open. |

Responses are wrapped like the rest of the API: `{ space }` for rename, `{ member }` for role, `{ request }` for create, approve, reject and cancel, `{ items }` for the lists.

Request types
- `removal`: needs `targetMemberId`. Starter: Owner or Editor. Voters: active members except the target. Done when approvals are more than half of voters (requester counts as one). An Owner rejection cancels it (unless the Owner is the target). Expires in 48 hours.
- `delete_space`: Starter: Owner. The client sends `confirmName` with the stored Space name after a confirmation dialog (the user does not type it). Server runs `delete-check` first: `409 delete_blocked` with `details.reasons`. Voters: every other active member, all must approve. Expires in 7 days. With no other member it completes at once.
- `expense_delete` (2026-12-14): body `{ id, type, targetExpenseId, version }`. Starter: an Editor (an Owner who posts it completes it at once). Needs one approval from another Editor or the Owner, never the requester. On approval the expense is soft deleted exactly like the ledger delete, with the approver as the activity actor. A stale `version` closes it with reason `version_conflict`. Expires in 7 days.
- `ownership_transfer`: needs `targetMemberId` (an active member). Starter: Owner. Only the target votes and must approve. Expires in 7 days. On approval roles swap (old Owner becomes Editor).

```json
Request = { "id": "uuid", "type": "removal|delete_space|ownership_transfer|expense_delete",
            "targetExpenseId": "uuid or absent (expense_delete only)",
            "targetExpense": { "date": "YYYY-MM-DD", "amount": 15000, "note": "Rice or null" } /* absent unless expense_delete, still sent after the expense was deleted */,
            "status": "open|approved|rejected|expired|cancelled",
            "requestedBy": { "id": "uuid", "displayName": "Aye" },
            "target": { "id": "uuid", "displayName": "Hla" },
            "createdAt": "ISO UTC", "expiresAt": "ISO UTC",
            "approvals": 2, "needed": 3, "myVote": "approve|reject|none", "canVote": true, "canCancel": false,
            "reason": null }
```
`target` is null for `delete_space`. `reason` is set on `cancelled` or `rejected` (for example `delete_blocked`, `owner_rejected`, `expired`). The client shows `approvals` against `needed` as the server gives them and never decides an outcome.

Errors added: `owner_role_locked` 403, `delete_blocked` 409 (already), `request_exists` 409 (one open removal per target, one open delete or transfer per Space), `request_closed` 409 (vote on a finished request), `already_voted` 409, `not_a_voter` 403, `member_not_found` 404.

Notifications (phase 12, not this slice): new request to all voters, outcome to everyone.

Scenarios: BUSINESS_LOGIC 17.29 to 17.33.

## Flagged concerns
- **Security:** an invite token is a bearer secret. Hash at rest, short life, rate limits, one reply for unknown and revoked, never log tokens. A custom URL scheme can be claimed by another app, so a token alone must grant nothing: join needs a signed-in user and an explicit tap. Universal Links later remove the hijack risk.
- **Personal data:** the preview shows only the Space name and member count, no names or emails.
- **Server prerequisite:** access token validation (401 `token_invalid` or `token_expired`) shipped with this feature and applies to every route in this spec.
- **Single point of failure and cost:** same Postgres and Valkey as auth. No new vendor.
- **Conflict check:** BUSINESS_LOGIC 8 says "link and QR" without a form. The link scheme and "preview before join" are added there in the same PR.

## Out of scope
Expenses, attendance, cycles, member list and role changes, "approve new members" (8.5), join notifications (8.6, phase 12), leaving and removal, Space settings, Universal Links, invite revoke UI on clients.

## Space list order (added 2026-12-14)
The Space object also carries `joinedAt`: when the caller became an active member (for the Owner, the creation time). `GET /v1/spaces` returns all of the caller's Spaces and the client sorts them: Latest joined (default), Oldest joined, or Name A to Z, by `joinedAt` and falling back to `createdAt`. The server may return them in any order but should default to newest `joinedAt` first. A rejoin after removal is a new membership, so `joinedAt` is the new join time.
