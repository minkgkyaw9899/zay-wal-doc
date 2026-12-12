# Mobile guide: integrate the Spaces API (iOS and Android)

Written 2026-12-12 against the server as built (`ZayWalServer`, uncommitted work on branch `feat/auth-phase-1`, plan in `docs/plans/spaces.md`). Audience: whoever replaces the fake Spaces repository in `ZayWalIOS` and `ZayWalAndroid`. Contract sources, in order of authority: `api/CONVENTIONS.md`, `features/spaces/spec.md`, this file. Setup, envelope, CA trust and token storage are in `MOBILE_AUTH_API_INTEGRATION.md` and are not repeated here, read it first.

## 1. What changed since the auth guide

- **Every Spaces route needs `Authorization: Bearer <accessToken>`.** This is the first protected API. The server now validates the access token and checks that the session is still active.
- Base path `/v1`. Base URLs are unchanged (`https://localhost:8443` iOS simulator, `https://10.0.2.2:8443` Android emulator).
- The server is the authority. Clients preview, the server decides.

## 2. Rules for every Spaces request

- All the rules in the auth guide section 2 still hold: JSON content type on every POST, unknown fields and duplicate keys get `400`, the envelope on every reply, switch on `error.code`.
- **POST bodies must be a JSON object, even when empty.** Invite create and revoke need `{}` at least. An empty body gets `400 validation_failed`.
- `GET` requests have no body.
- Responses carry `Cache-Control: no-store`.

## 3. Endpoints

| Endpoint | Who | Request | Success |
|---|---|---|---|
| `GET /v1/spaces` | signed in | none | `200 { items: [Space] }` |
| `POST /v1/spaces` | signed in | `{ id?, name, currency, timezone? }` | `201 { space }`, replay `200 { space }` |
| `GET /v1/spaces/{spaceId}` | member | none | `200 { space }` |
| `POST /v1/spaces/{spaceId}/invites` | Owner, Editor | `{ expiresIn?, maxUses? }` | `201 { invite }` |
| `POST /v1/spaces/{spaceId}/invites/{inviteId}/revoke` | Owner | `{}` | `200 {}` |
| `POST /v1/invites/preview` | signed in | `{ token }` | `200 { space: { name, memberCount }, expiresAt, alreadyMember }` |
| `POST /v1/invites/accept` | signed in | `{ token }` | `200 { space, alreadyMember }` |

```json
Space  = { "id": "uuid", "name": "Our House", "currency": "MMK", "timezone": "Asia/Yangon", "role": "owner|editor|viewer", "memberCount": 3, "createdAt": "2026-12-12T04:05:06Z" }
Invite = { "id": "uuid", "token": "43 chars base64url", "link": "zaywal://join/<token>", "expiresAt": "RFC 3339", "maxUses": null }
```

Field rules (check on the client for fast feedback, the server decides):

| Field | Rule |
|---|---|
| `id` (create) | Optional. A UUID **v4** generated on the client. Always send it, it makes create safe to retry (section 5.1) |
| `name` | 1 to 60 **characters after trimming**, counted in Unicode code points (not grapheme clusters, so a long emoji sequence counts more than it looks). At least one letter, number or mark. Control, invisible, filler and direction characters are refused. An emoji with variation selector (a heart) is fine, joined emoji sequences (family) are refused |
| `currency` | `MMK` (default) or `USD` |
| `timezone` | Optional IANA name. Send the device timezone. A missing or unknown value falls back to `Asia/Yangon`, it is **not** an error. Read the final value from the reply |
| `expiresIn` | Whole seconds, 60 to 604800, default 86400 |
| `maxUses` | 1 to 20, or null for unlimited |
| `token` (preview, accept) | Exactly 43 base64url characters. Anything else gets `400` without a lookup |

- `createdAt` has second precision.
- `memberCount` is live. A replay of create returns the current role and member count, not a frozen copy.
- Space names are personal data. Use fake data in dev, and never log names or tokens.

## 4. Errors

All use the envelope. Details come in `error.details` where noted.

| HTTP | `code` | Meaning | Client action |
|---|---|---|---|
| 400 | `validation_failed` | Bad name, currency, `id`, `expiresIn`, `maxUses`, body or token shape. `details.fields` maps field to `required` or `invalid` | Show the field message |
| 401 | `token_expired` | **Access token** expired | Refresh once (auth guide 5.4, single flight), retry the request once |
| 401 | `token_invalid` | Access token invalid, or the session was revoked (logout, password reset, reuse) | Sign out, go to login. Do not try to refresh |
| 403 | `forbidden` | Not Owner or Editor on invite create, not Owner on revoke | Hide the action, show a plain message |
| 404 | `not_found` | Space does not exist **or** you are not a member (same reply on purpose) | Drop it from the cache, show "not available" |
| 404 | `invite_invalid` | Token unknown or revoked (same reply for both) | "This invite is not valid" |
| 410 | `invite_expired` | Token expired or `maxUses` reached, and you are not yet a member | "This invite has expired, ask for a new one" |
| 409 | `conflict` | Create: the `id` was already used with a different body, or by another user | Generate a **new** `id` and ask again. Do not retry with the same one |
| 409 | `space_full` | The Space already has 20 members | Tell the user the Space is full |
| 409 | `space_limit_reached` | You are in 50 Spaces (create or accept) | Tell the user to leave one first |
| 429 | `rate_limited` | `details.retryAfter` seconds, also the `Retry-After` header | Disable the button, show the time left |
| 503 | `unavailable` | Database or cache is down. The server never skips a check | Keep the state, show retry. Safe to retry |
| 500 | `internal_error` | Server fault | Generic message, `requestId` in debug builds |
| 404, 405, 413, 415 | `not_found`, `method_not_allowed`, `payload_too_large`, `unsupported_media_type` | Client bug | Log, show generic error |

Two reads of `token_expired`: on a Spaces route it means the **access** token (refresh and retry). On `register/complete` and `password/reset` it means a spent flow token (restart). Decide by endpoint.

## 5. Behaviour the client must implement

### 5.1 Create a Space (S1, S2, S11a)

1. Generate a UUID v4 `id` **when the user taps Create** and keep it with the pending request.
2. `POST /v1/spaces`. `201` means created. `200` means the same request was already applied (a retry after a lost reply): treat both as success.
3. On a timeout, a dropped connection or `503`, **retry with the same `id` and the same body**. The server never creates a second Space.
4. Never reuse an `id` after editing the name or currency. Use a new `id` for a new request. `409 conflict` means the `id` is taken by a different body or user.
5. Optimistic UI (offline-first): store the Space locally with that `id`, send it when online, and overwrite the local row with the reply.

### 5.2 Home list (S2)

`GET /v1/spaces` returns your **complete** list of active memberships, with no paging while the limit is 50. Replace the local cache with it (this removes Spaces you were removed from). There is no `If-Modified-Since` or cursor yet.

### 5.3 Invite and share (S3)

1. Only Owner and Editor see "Invite". Send `{}` or `{ "expiresIn": 86400, "maxUses": 5 }`.
2. **The token is shown once.** The server stores only a hash and there is no way to read it again. Show the QR (text is `link`) and a share sheet right away, and keep the token **in memory only**. Do not store it, log it, or put it in crash reports. If the user loses it, create another invite.
3. Creating another invite does not cancel older ones. An Owner can revoke by invite `id` (`POST .../revoke` with `{}`). Revoke UI is out of scope on clients for now.
4. The link is `zaywal://join/<token>`. A custom scheme can be claimed by another app, so the token alone grants nothing: joining needs a signed-in user and an explicit tap.

### 5.4 Join (S3 to S7)

1. Parse the token from the link or QR. Check it is 43 base64url characters before calling.
2. `POST /v1/invites/preview`. It has no side effect. Show the Space name and `memberCount`. Never show it as a success screen of joining.
3. If `alreadyMember` is true, skip the Join button and open the Space. This is also true for an expired or used-up invite: an existing member always gets it.
4. On Join tap, `POST /v1/invites/accept`. The reply has the Space with `role` (new members are `editor`). Add it to the local cache and open it.
5. **Retry accept safely.** If the reply was lost, call `accept` again. An active member gets `200` with `alreadyMember: true`, even if the invite's last use was just spent.
6. Logged out (S4): keep the pending token **in memory only**, show login or sign-up, then continue with preview. Do not write it to disk.
7. Preview and accept share one limiter (20 per 10 minutes per user, 60 per 10 minutes per IP). Do not call preview in a loop or on every keystroke, and do not prefetch.

### 5.5 Auth interplay

- Add the Bearer header in one place (an interceptor). On `401 token_expired` run the single-flight refresh from auth guide 5.4, then retry the original request **once**. A second 401 on the retry means sign out.
- On `401 token_invalid`, do not call refresh, sign out.
- On `503` or no network, keep tokens and Spaces cache, show a retry state.

### 5.6 Rate limits (defaults, for planning, use `retryAfter`)

| What | Default |
|---|---|
| Create Space | 20 per hour per user |
| Create invite | 30 per hour per user |
| Preview and accept | 20 per 10 minutes per user, 60 per 10 minutes per IP (IPv6 grouped by /64) |

Limits count a request even if it fails validation. The server answers `503`, not a skipped check, when its limiter store is down. `GET` routes and revoke have no limit yet.

## 6. Hard limits to know

- 20 active members per Space, 50 Spaces per user.
- A removed member joins again with a fresh membership (8.7). There is no API for removal or leaving yet.
- Roles `viewer` exist in the model, but no API creates one yet. Handle the value anyway.

## 7. Not built yet (do not code against it)

Member list, role changes, leaving or removal, Space settings or rename, delete, "approve new members" (8.5), join notifications (8.6), Universal Links, and any expense or attendance route.

## 8. Switching from the fake repository

1. Add a real `SpacesRepository` behind the existing interface, one method per endpoint in section 3. Keep the fake for debug builds only.
2. Add error cases: `space_full`, `space_limit_reached`, `invite_invalid`, `invite_expired`, `not_found`, `forbidden`, plus the two `token_*` 401 reads above.
3. Remove client-side limits that differ from section 3 and 6 unless they are only for fast feedback.
4. Walk the scenarios by hand against the dev server with two fake accounts (`demo@example.com`, `demo2@example.com`):
   - S1 create, check role `owner` and `memberCount` 1.
   - S2 create a second Space and join a third.
   - S3 invite on A, preview and join on B, B lands as `editor`, count is 2.
   - S4 open the link logged out, sign up, preview continues.
   - S5 preview twice, count and uses do not change.
   - S6 accept again as B, `alreadyMember` true, count stays 2.
   - S7 an invite created with `expiresIn: 60`, wait, preview as a new user gives `invite_expired`. A revoked token gives `invite_invalid`.
   - S9 a non-member `GET /v1/spaces/{id}` gives `not_found`.
   - S11a send the same create three times (same `id`), expect `201`, `200`, `200` and one Space.
   - S11 hit preview 21 times in 10 minutes, expect `429` with `retryAfter`.
5. Ask the server developer to point the simulator build at the server (`ZAYWAL_API_BASE_URL`). OTP codes are read in Mailpit or your own inbox by you, never requested from anyone else's logs.

## 9. cURL cheat sheet (server developer machine)

```sh
BASE=https://localhost:8443; CA=ZayWalServer/.local/tls/ca.pem
# log in first, copy accessToken into $T (do not paste it into chats or tickets)
curl --cacert $CA -sS -X POST $BASE/v1/spaces \
  -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  -d '{"id":"6f1d2c3e-4b5a-4c6d-8e7f-0a1b2c3d4e5f","name":"Our House","currency":"MMK","timezone":"Asia/Yangon"}'
curl --cacert $CA -sS $BASE/v1/spaces -H "Authorization: Bearer $T"
curl --cacert $CA -sS -X POST $BASE/v1/spaces/<spaceId>/invites \
  -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d '{}'
```

Never use `curl -k`. Real user data is regulated: check with Legal or the Data Protection lead before sharing it outside the team.
