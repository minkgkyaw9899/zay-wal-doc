# Spec: Offline-first (from intent.md 2026-12-11)

Rules: BUSINESS_LOGIC 13 (offline entry, idempotency, versions, server authority), 4 (session), 14 (security and privacy).

## Terms
- **Cache:** the phone's local copy of server data, per signed-in user. Never the source of truth.
- **Operation:** a user change saved locally until the server accepts it. First kind: `createSpace`.
- **Waiting:** operation saved, not yet accepted. **Failed:** the server refused it for a reason a retry cannot fix.

## Behaviour
1. **Read cache.** Every list the app shows is stored on success. On open the app shows the cache at once, then refreshes in the background. A loading skeleton shows only when the cache is empty and a first load is running.
2. **Offline banner.** When the network is unreachable the app shows a quiet notice, "You are offline. Showing saved data." The notice is informational, never blocks the screen.
3. **Queued create.** Create Space always saves locally first. The client generates a UUID v4 `id`, shows the new Space immediately with a **Waiting to upload** mark (icon plus words), and tries to upload straight away. If the network is down it stays queued.
4. **Order.** Operations upload one at a time in the order created.
5. **Retry rules.**
   - Network error, timeout, `5xx`, `unavailable`, `429` (after `retryAfter`): stay Waiting, retry later.
   - `token_expired`: refresh once and retry (CONVENTIONS). `token_invalid`: sign out (see Logout).
   - `validation_failed`, `space_limit_reached`, `forbidden` and any other `4xx`: mark Failed with the reason.
   - Retry triggers: network returns, app becomes active, pull to refresh, manual Retry, and about every 60 seconds while something waits. Use backoff (30 s, 60 s, 2 min, 5 min cap) after repeated failures.
6. **Failed operations** are never retried silently and never dropped silently. The row shows the reason in plain words with **Retry** and **Discard**. Discard asks for confirmation naming the item.
7. **Reconcile.** After the queue drains (or if empty) the client fetches the full list `GET /v1/spaces` and replaces cached rows with it. Cached rows the server no longer lists are removed. Waiting and Failed operations are kept and shown on top of the server list. A row never appears twice: when an upload succeeds the local row is replaced by the server's copy with the same `id`.
8. **Blocked offline.** Invite create, Join (preview and accept) and any action that needs a server-made secret say "Needs internet" before the call. A Waiting Space cannot create invites: "Available once uploaded".
9. **Logout and account switch.** Logout, `token_invalid` sign-out and a different account signing in delete the cache and all operations of the previous user. If operations are Waiting or Failed, the logout confirmation names them ("1 space has not uploaded yet. Logging out will delete it."). On an involuntary sign-out the unsent items are lost, so refresh failures from network errors never sign out (existing rule).
10. **Idempotency (server contract).** The client `id` is the idempotency key. See `api/CONVENTIONS.md` 0.4 and `features/spaces/spec.md`.

## Data kept on the phone
Space id, name, currency, timezone, role, member count, created time, and the queued operations (id, kind, payload, created time, attempts, state, failure code). Never tokens (Keychain or Keystore only), invite tokens, passwords or OTP codes.

## Rules touched
BUSINESS_LOGIC 13 expanded (0.7). No money rules in this phase. When money entries use the layer: amounts stay integers, the client may only preview, the server's number wins once known (13).

## API and data changes
- `POST /v1/spaces` accepts client `id` (idempotent create). `Space` gains `timezone`. `GET /v1/spaces` returns the complete list. See `features/spaces/spec.md` and `api/CONVENTIONS.md` 0.4.
- General rule for every future create endpoint that can be queued: request carries client `id` (UUID v4), replay returns `200` with the original resource.

## Acceptance scenarios (extend BUSINESS_LOGIC 17, numbers assigned on merge)
O1. Cache first: after one online session, airplane mode and relaunch show the same Space list.
O2. Offline create: creating "Our House" offline shows it with Waiting. Reconnect: it uploads and the mark disappears. The server has exactly one.
O3. Retry safety: the same queued create is sent three times (lost responses). The server still has one Space and all three replies carry the same Space.
O4. Failed create: the server answers `space_limit_reached`. The row shows Failed with the reason, Retry and Discard. It is not retried by itself.
O5. Reconcile: a Space removed on the server disappears from the cache after the next sync. A Waiting Space is not removed.
O6. Blocked offline: Join and Invite say "Needs internet" with no network and make no call.
O7. Logout warning: logout with one Waiting Space warns, and after logout a second account sees none of the first account's data.
O8. Network loss at refresh: an expired access token with no network keeps the user signed in and the cache readable.
O9. Id collision: the same `id` with a different body or from another user returns `409 conflict` and the client marks the item Failed.

## Flagged concerns
- **Duplicates:** safe only if the server honours the client `id`. It is a hard server requirement.
- **Privacy:** Space names are stored on the phone. Use OS data protection, exclude the store from cloud backup, wipe on logout. Check with Legal or the Data Protection lead before sharing real household data from a device cache.
- **Data loss:** a reinstall or involuntary sign-out loses unsent items by design (no backup). The logout warning is the mitigation.
- **Clock and timezone:** queued items keep the creation time in UTC. Days are still evaluated in the Space timezone on the server.
- **Lock-in:** each platform uses its own local store (SwiftData on iOS, Room on Android) behind this one contract. No shared sync service, so no new vendor and no new single point of failure.

## Out of scope
Expenses and attendance queues, edit conflicts (`version`, BUSINESS_LOGIC 13) UI, background sync tasks, push, merging data across devices.
