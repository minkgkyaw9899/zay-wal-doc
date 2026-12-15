# API conventions (shared by server, iOS, Android)

Version 0.4, 2026-12-11. Applies to every endpoint under `/v1`. Feature specs define paths, bodies and error codes. This file defines the envelope around them.

## Request
- JSON body, `Content-Type: application/json`, UTF-8. HTTPS only.
- Header `Accept-Language: my|en|vi` is optional (used for email text, default `en`). Header `X-Request-ID` is optional. The server generates one if missing and always returns it.
- Authenticated calls send `Authorization: Bearer <accessToken>`.
- Money (later phases) is a whole-number integer. Never a float or a string.
- Times are RFC 3339 UTC strings. Durations are whole seconds.

## Success envelope
```json
{
  "success": true,
  "data": { },
  "meta": { "requestId": "01J..." }
}
```
- `data` is always an object (never a bare array or null). Lists use `{ "items": [ ], "nextCursor": "..." }`.
- Operations with nothing to return answer `200` with `"data": {}`. `204` is not used, so clients have one parsing path.
- Create answers `201`.

## Error envelope
```json
{
  "success": false,
  "error": {
    "code": "otp_invalid",
    "message": "The code is not correct.",
    "details": { "attemptsLeft": 3 }
  },
  "meta": { "requestId": "01J..." }
}
```
- `code`: stable snake_case string. Clients switch on `code`, never on `message`.
- `message`: short English text for logs and developers. Clients show their own localized text, not this.
- `details`: optional object. Known keys: `attemptsLeft` (int), `retryAfter` (seconds), `fields` (map of field name to code, for `validation_failed`).
- Never put personal data, stack traces, SQL or internal names in an error.

## HTTP status mapping
| Status | Use | Example codes |
|---|---|---|
| 200 / 201 | Success | |
| 400 | Malformed or invalid input | `validation_failed`, `weak_password` |
| 401 | Not signed in, bad or expired credentials | `invalid_credentials`, `token_invalid`, `token_expired` |
| 403 | Signed in but not allowed | `forbidden`, `owner_role_locked`, `not_a_voter` |
| 404 | Not found (or hidden), or a member id that is not an active member of the Space | `not_found`, `member_not_found` |
| 405 | Wrong method for a known path, sends an `Allow` header | `method_not_allowed` |
| 409 | State conflict | `conflict`, `version_conflict`, `request_exists`, `request_closed`, `already_voted`, `delete_blocked` (`details.reasons`) |
| 410 | Code or token expired | `otp_expired`, `token_expired` |
| 413 | Body larger than 1 MiB | `payload_too_large` |
| 415 | `Content-Type` is not `application/json` | `unsupported_media_type` |
| 422 | Valid shape but rejected by a rule | `otp_invalid`, `otp_locked`, `period_locked`, `date_in_future`, `owner_must_transfer` |
| 429 | Rate limited, send `Retry-After` header and `details.retryAfter` | `rate_limited` |
| 500 / 503 | Server fault, dependency down | `internal_error`, `unavailable` |

`token_expired` has two statuses, chosen by the kind of token:
- `registrationToken` and `resetToken` (single use, 10 minutes): `410`. This also answers a token that was already used.
- Refresh token past its lifetime: `401`. The client signs out and shows the login screen.

Every response uses the envelope, including `404`, `405`, `413`, `415` and panics (`500 internal_error`). A client never has to parse a non-envelope body.

Every unexpected error returns `500 internal_error` with a generic message and a `requestId`. The detail goes to the server log only.

## Authenticated requests and reads
- Protected routes need `Authorization: Bearer <accessToken>`. Missing or malformed: `401 token_invalid`.
- Access token expired: `401 token_expired`. The client refreshes once (single flight, see `handoff/MOBILE_AUTH_API_INTEGRATION.md` 5.4) and retries the call once. If the refresh fails with `token_invalid` or `token_expired`, the client signs out. Note the same code `token_expired` means "refresh token past its life" on `/v1/auth/token/refresh`.
- Reads use `GET` with no body. Identifiers in the path are UUIDs. A resource the caller may not know exists answers `404 not_found`, the same as a missing one.
- Writes stay `POST` with a JSON body.

## Idempotent creates (client ids)
Clients that can work offline generate the identifier of a new resource themselves.
- A create request may carry `id` (UUID v4). Spec says which creates accept it.
- First time: `201` with the resource. Same `id`, same user, same body: `200` with the original resource, nothing created twice (a replay). Same `id` with a different body, or an `id` that belongs to another user: `409 conflict` with the same body in both cases, so existence is not revealed.
- The server compares the meaningful fields after normalising (for example the trimmed name), not raw bytes.
- A create without `id` still works: the server generates one (online-only clients).
- Keep replay records at least 7 days.

## Security headers and behaviour
- Responses use `Cache-Control: no-store` on all auth endpoints.
- Identical response body and similar timing for known and unknown emails where the spec says "no enumeration".
- Request body size limit 1 MiB. Unknown JSON fields and duplicate JSON keys are rejected on auth endpoints with `400 validation_failed`.
- Logs never contain emails, passwords, codes, names or tokens. Log the `requestId`, route, status and duration.

## Change log
- 0.4: idempotent creates with client `id` (offline-first). See `features/offline/spec.md`.
- 0.3: authenticated requests, `GET` for reads, access token `token_expired` versus `token_invalid`. Needed by `features/spaces/spec.md`.
- 0.1: first version. Replaces the bare `{ "code": ... }` error shape in `features/auth/spec.md`.
- 0.2: added `method_not_allowed` (405), `payload_too_large` (413), `unsupported_media_type` (415), the `token_expired` 401 versus 410 rule, `vi` in `Accept-Language`, duplicate JSON keys rejected. Matches the server as built, see `handoff/MOBILE_AUTH_API_INTEGRATION.md`.
