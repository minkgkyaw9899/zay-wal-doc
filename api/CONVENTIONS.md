# API conventions (shared by server, iOS, Android)

Version 0.1, 2026-12-11. Applies to every endpoint under `/v1`. Feature specs define paths, bodies and error codes. This file defines the envelope around them.

## Request
- JSON body, `Content-Type: application/json`, UTF-8. HTTPS only.
- Header `Accept-Language: my|en` is optional (used for email text). Header `X-Request-ID` is optional. The server generates one if missing and always returns it.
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
| 403 | Signed in but not allowed | `forbidden` |
| 404 | Not found (or hidden) | `not_found` |
| 409 | State conflict | `conflict` |
| 410 | Code or token expired | `otp_expired`, `token_expired` |
| 422 | Valid shape but rejected by a rule | `otp_invalid`, `otp_locked` |
| 429 | Rate limited, send `Retry-After` header and `details.retryAfter` | `rate_limited` |
| 500 / 503 | Server fault, dependency down | `internal_error`, `unavailable` |

Every unexpected error returns `500 internal_error` with a generic message and a `requestId`. The detail goes to the server log only.

## Security headers and behaviour
- Responses use `Cache-Control: no-store` on all auth endpoints.
- Identical response body and similar timing for known and unknown emails where the spec says "no enumeration".
- Request body size limit 1 MiB. Unknown JSON fields are rejected on auth endpoints.
- Logs never contain emails, passwords, codes, names or tokens. Log the `requestId`, route, status and duration.

## Change log
- 0.1: first version. Replaces the bare `{ "code": ... }` error shape in `features/auth/spec.md`.
