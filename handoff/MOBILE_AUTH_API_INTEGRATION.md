# Mobile guide: integrate the auth API (iOS and Android)

Written 2026-12-11 against the server as built (`ZayWalServer`, branch `feat/auth-phase-1`). Audience: whoever builds the real auth repository in `ZayWalIOS` and `ZayWalAndroid`, replacing the fake repository. Contract sources, in order of authority: `api/CONVENTIONS.md` (0.2), `features/auth/spec.md`, this file. Every example payload below was captured from the running server with fake data.

Read order: sections 1 and 2 to get a call working, 3 for the endpoints, 4 for errors, 5 for behaviour the client must implement, 6 and 7 for platform setup.

## 1. Quick start

| Item | Value |
|---|---|
| Base URL, iOS simulator | `https://localhost:8443` |
| Base URL, Android emulator | `https://10.0.2.2:8443` |
| Base URL, physical iPhone (Debug only) | `https://<MacLocalHostName>.local:8443`, only while the server runs `make up-lan` (see 6.3) |
| Base path | `/v1/auth` |
| Health | `GET /healthz`, `GET /readyz` (same envelope, `data.status`), for tooling only, the app does not call them |
| OTP emails in dev | Mailpit web UI at `http://localhost:8025` on the Mac (or real inbox when the server uses Resend) |

Start the server (from `ZayWalServer`): `make env`, `make tls-dev`, `podman machine start`, `make up`, `make migrate-up`. Details are in the server's `docs/run-guide.md`.

The dev server uses **HTTPS with a local CA**. Never turn off certificate checks, never allow cleartext HTTP, in any build. Trust the CA instead (sections 6 and 7). Each developer generates their own CA with `make tls-dev`, so the CA file is never committed.

A release build with no configured server URL must fail fast. The base URL comes from build configuration, not from a constant in code.

## 2. Rules for every request and response

- `Content-Type: application/json; charset=utf-8` on every POST, even `logout`. Anything else gets `415 unsupported_media_type`.
- Body limit 1 MiB. Unknown JSON fields and **duplicate keys** get `400 validation_failed`. Send exactly the fields in section 3, nothing extra.
- Optional headers: `Accept-Language: my|en|vi` (language of the OTP email, default `en`), `X-Request-ID` (8 to 64 characters of letters, digits, `.`, `_` or `-`; otherwise the server replaces it). Log the returned `meta.requestId` for support, never log tokens, codes, passwords or emails.
- Every response, including 404, 405, 413, 415 and 500, is JSON in the envelope:

```json
{ "success": true,  "data": { }, "meta": { "requestId": "..." } }
{ "success": false, "error": { "code": "otp_invalid", "message": "...", "details": { } }, "meta": { "requestId": "..." } }
```

- Decode with one function: if `success` is false, switch on `error.code` (never on `message`, never on the HTTP status alone). `message` is English for developers. Show your own localized text.
- `data` is always an object. "Nothing to return" is `200 {"data": {}}`, never 204. Creating the account is `201`.
- Responses carry `Cache-Control: no-store`. HTTP/2 is used, no special handling needed. `OPTIONS` is not supported and answers `405 method_not_allowed` in the envelope (native apps send no preflight).
- Treat any non-JSON or non-envelope reply (a proxy error page, a TLS failure, a timeout) as a **network error**, not as an auth error.

## 3. Endpoints

All are `POST`, all under `/v1/auth`. No endpoint needs an `Authorization` header in this phase.

| Endpoint | Request | Success |
|---|---|---|
| `/register/start` | `{email}` | `200 {expiresIn, resendAfter}` |
| `/register/verify` | `{email, otp}` | `200 {registrationToken}` |
| `/register/complete` | `{registrationToken, displayName, password, language}` | `201 {accessToken, refreshToken, expiresIn, user}` |
| `/login` | `{email, password}` | `200` same session body |
| `/password/forgot` | `{email}` | `200 {expiresIn, resendAfter}` |
| `/password/verify` | `{email, otp}` | `200 {resetToken}` |
| `/password/reset` | `{resetToken, newPassword}` | `200 {}` (all sessions revoked) |
| `/token/refresh` | `{refreshToken}` | `200` new session body (old refresh token dies) |
| `/logout` | `{refreshToken}` | `200 {}` |

Field rules (check on the client for fast feedback, the server decides):

| Field | Rule |
|---|---|
| `email` | Plain ASCII address, at most 254 characters. The server trims and lowercases. No quoted names, no domain literals, no non-ASCII characters, so an internationalized domain must be sent as punycode (`400`, `fields.email = "invalid"`, also for too long) |
| `otp` | 6 digits, send as a **string** (leading zeros matter) |
| `password`, `newPassword` | At least 8 characters, at most 128 bytes. Shorter gives `400 weak_password`. No other composition rule |
| `displayName` | 1 to 80 characters after trimming, with at least one letter, number or mark. Control, invisible, direction and filler characters are refused (`fields.displayName = "invalid"`). A zero width space between two visible characters (Burmese word breaks) is allowed |
| `language` | `my`, `en` or `vi`. Sent once, at register. There is no language field on the form, take it from the app language |

### Session body (register/complete, login, token/refresh)

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJ...",
    "refreshToken": "kJ8...",
    "expiresIn": 900,
    "user": { "id": "01a26375-fd4e-724a-9ed7-1e6ebfe63df5", "displayName": "Demo User", "language": "en" }
  },
  "meta": { "requestId": "..." }
}
```

- `expiresIn` is seconds until the access token expires (900 today, do not hardcode).
- `accessToken` is a signed JWT (HS256, claims `sub` user id, `sid` session id, `iss`, `iat`, `exp`). Treat it as opaque: do not parse it for business decisions. Only `Authorization: Bearer` use is planned, and no endpoint checks it yet.
- `refreshToken` is an opaque 43-character string. It lives 30 days, sliding (each refresh extends it).

### OTP challenge body (register/start, password/forgot)

```json
{ "success": true, "data": { "expiresIn": 120, "resendAfter": 60 }, "meta": { "requestId": "..." } }
```

Count down from the server values. Never hardcode 120 or 60.

## 4. Errors

| HTTP | `code` | Meaning | Client action |
|---|---|---|---|
| 400 | `validation_failed` | Bad shape. `details.fields` maps field to `required` or `invalid` (`too_long` only for a `password` over 128 bytes, and a password over 512 bytes is `invalid`) | Show the field message |
| 400 | `weak_password` | Password under 8 characters | Show the password hint |
| 401 | `invalid_credentials` | Wrong email or password (same reply for unknown email) | Show one generic "email or password is not correct" |
| 401 | `token_invalid` | Refresh token unknown, used before, or revoked | Sign out (see 5.4) |
| 401 | `token_expired` | Refresh token older than 30 days | Sign out |
| 410 | `otp_expired` | Code older than `expiresIn` | Offer Resend, clear the input |
| 410 | `token_expired` | `registrationToken` or `resetToken` expired (10 min) or already used | Restart the flow from the email step |
| 422 | `otp_invalid` | Wrong code, `details.attemptsLeft` (4, 3, 2, 1) | Show "Tries left: N", keep the screen |
| 422 | `otp_locked` | 5 wrong codes, or locked | Show locked message, only Resend helps. A correct code is still refused while locked |
| 409 | `conflict` | Email already registered, found at `register/complete` | Offer "Log in" |
| 429 | `rate_limited` | Too many requests. `details.retryAfter` seconds, also the `Retry-After` header | Disable the button and show the time left |
| 503 | `unavailable` | A dependency (database, cache) is down, or the server is busy hashing passwords. Always safe to retry later, there is no `Retry-After` | Show a retry message, keep any stored tokens (see 5.4) |
| 500 | `internal_error` | Server fault | Generic "something went wrong", show `requestId` in a debug build |
| 404, 405, 413, 415 | `not_found`, `method_not_allowed`, `payload_too_large`, `unsupported_media_type` | Client bug | Log, show generic error |

Example (`otp_invalid`):

```json
{ "success": false, "error": { "code": "otp_invalid", "message": "The code is not correct.", "details": { "attemptsLeft": 4 } }, "meta": { "requestId": "..." } }
```

## 5. Behaviour the client must implement

### 5.1 Register (scenarios A1 to A4)

1. `register/start` with the email, `Accept-Language` set to the app language. Always answers `200`, **even if the email already has an account** (no enumeration). Do not say "code sent to an existing account".
2. Show the code screen. Count down `expiresIn`, disable Resend for `resendAfter`.
3. `register/verify`: on `200`, keep `registrationToken` **in memory only** (10 minutes, single use).
4. `register/complete` with name, password and language. `201` means signed in: store both tokens and go to the app.
5. If the email already belongs to an account, the server sends that person a "You already have a ZayWal account" email instead of a code, and the app still sees `200`. The user then types a code that does not exist and sees `otp_invalid` until locked. Show a neutral hint such as "Check your email, or log in if you already have an account". Never say the address is registered.
6. Resend is `register/start` again. It issues a new code, kills the old one and clears a lock. Inside the cooldown the server answers `429 rate_limited` with the seconds left.

### 5.2 Forgot password (A5, A6)

`password/forgot`, `password/verify`, `password/reset`, same code screen as register. The answer is identical for known and unknown emails, so the UI must be too. After `password/reset` succeeds, **every session of that user is dead**: go to the login screen, do not auto-sign in, and clear any stored tokens on this device.

### 5.3 Login (A7)

`login` with email and password. One generic error for any failure. The limiter is per email and IP, so a user who mistypes a few times is fine. On `429` show the wait time and keep the form.

### 5.4 Tokens, refresh and logout (A8)

Storage: refresh token in Keychain (iOS) or an Android Keystore-encrypted store. Access token in memory, or in the same store. Never in logs, crash reports, plain preferences or backups.

Refresh rules:
- **Single flight.** Only one `token/refresh` call at a time per app. Other callers wait for its result. Two parallel refreshes with the same token look like token theft and revoke the whole session family.
- **Write the new pair before using it**, and replace the old refresh token atomically.
- Refresh when a call returns `401` or when `exp - now` is small. Do not refresh on a timer in the background without the app open.
- `token_invalid` or `token_expired` (401) on refresh: delete tokens, go to the login screen.
- `503`, a timeout or no network on refresh: **keep the tokens**, show a retry state, do not sign the user out.
- Known trade-off (open decision on the server): reuse detection is strict with no grace window. If a refresh succeeded on the server but the response never reached the app (the connection dropped), the app still holds the old token, the next refresh looks like reuse, and the session family is revoked. The user then logs in again. Keep the refresh response parsing and storing path short and robust to reduce this.

Logout: call `logout` with the refresh token, then always delete local tokens, whatever the result. It answers `200` even for an unknown or already revoked token, so it is safe to call twice and when offline-then-online.

`register/complete` and `password/reset` hash the password first and consume the token second, so a busy server (`503`) does not spend it. If the database fails after the token was consumed, the token is still spent: when a retry gives `410 token_expired` or `token_invalid`, restart from the email step instead of showing an error loop.

### 5.5 Rate limits

Do not hardcode limits, use `retryAfter`. Today's defaults, for planning only. Tight budgets are per email and IP, so one bad actor cannot lock another person out, and a higher per-email ceiling still stops email bombing.

| What | Default |
|---|---|
| Code requests (register and forgot) | 5 per hour per email and IP, 30 per hour per email, 20 per hour per IP. Only a code that was really sent counts. Resend cooldown 60 s, a request inside it gets `429` and costs nothing |
| Code verification | 8 per 10 min per email and IP, 40 per 10 min per email, 40 per 10 min per IP. Each code also allows 5 wrong tries |
| Login | 10 per 15 min per email and IP, 50 per 15 min per email, 60 per 15 min per IP |
| `register/complete`, `password/reset`, `token/refresh`, `logout` | 60 per 10 min per IP (shared), so users behind one shared network address can see `429` here |

### 5.6 Languages

The app language goes in `Accept-Language` for the OTP email (`my`, `en`, `vi`) and in `language` at register. The Burmese and Vietnamese email texts still need native-speaker review before launch.

The code email is a styled HTML mail with a plain text fallback, sent from `noreply@sms.invisigate.asia`. It shows the 6-digit code in a large box, the expiry and a warning not to share it. Nothing in the app depends on its layout: the app only needs the 6 digits the user types. The email arrives within seconds in normal conditions, so show the resend countdown from `resendAfter` and tell the user to check spam. The sending domain was still only partially verified at the time of writing, so early mail may land in spam until its DNS records are complete.

## 6. iOS setup

1. Trust the dev CA in the simulator (once per simulator): `xcrun simctl keychain booted add-root-cert <ZayWalServer>/.local/tls/ca.pem`. No App Transport Security exception is needed (the server is HTTPS and the host name `localhost` is in the certificate).
2. Use `URLSession` with the default trust evaluation. Do not implement a `urlSession(_:didReceive:)` challenge handler that accepts any certificate.
3. A physical iPhone on the same Wi-Fi needs the dev CA installed as a profile and the Mac's `.local` name in the server certificate. On the Mac: `TLS_EXTRA_SANS=<MacLocalHostName>.local make tls-dev-lan` (reissues only the server certificate, the CA stays the same, so the simulator keeps working), then `make up-lan` (opt-in, makes the dev API visible to the whole Wi-Fi; plain `make up` stays localhost only). On the phone: AirDrop `ca.pem`, install it under Settings > General > VPN & Device Management, switch on full trust under Settings > General > About > Certificate Trust Settings, and check `https://<MacLocalHostName>.local:8443/readyz` in Safari. Use the `.local` name, not the Wi-Fi IP, which changes. Full steps and the security note are in the server's `docs/run-guide.md` section 6. Simulator first.
4. Keep tokens in Keychain (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`).
5. Base URL from an xcconfig or build setting per configuration. Debug points to `https://localhost:8443`.

## 7. Android setup

1. Base URL `https://10.0.2.2:8443` (the emulator's name for the host Mac). The certificate already lists `10.0.2.2`.
2. Trust the dev CA **in debug builds only**. Copy `<ZayWalServer>/.local/tls/ca.pem` to `app/src/debug/res/raw/zaywal_dev_ca.pem` (do not commit it) and add `app/src/debug/res/xml/network_security_config.xml`:

```xml
<network-security-config>
  <debug-overrides>
    <trust-anchors>
      <certificates src="@raw/zaywal_dev_ca"/>
      <certificates src="system"/>
    </trust-anchors>
  </debug-overrides>
</network-security-config>
```

   and point to it from a debug-only manifest (`android:networkSecurityConfig="@xml/network_security_config"`). `debug-overrides` is ignored in release builds. Do not set `cleartextTrafficPermitted="true"` and never install a trust-all `TrustManager` or `HostnameVerifier`.
3. OkHttp with the default client. One `Authenticator` or interceptor only, and it must use the single-flight rule from 5.4.
4. Keep tokens in a Keystore-encrypted store, and exclude it from Auto Backup.

## 8. Switching from the fake repository

1. Add a real `AuthRepository` behind the existing interface, one method per endpoint in section 3. Keep the fake for debug builds only.
2. Map `error.code` to your existing error enum. New cases you probably lack: `otp_locked`, `conflict`, `rate_limited` (with seconds), `unavailable`, `token_expired` (two meanings by endpoint, section 4).
3. Remove any client-side OTP or timing constants. Use `expiresIn` and `resendAfter`.
4. Walk the scenarios by hand against the dev server: A1 register, A2 wait 2 minutes then verify (`410 otp_expired`), A3 five wrong codes, A4 resend inside 60 seconds, A5 forgot with an unknown email (same screen), A6 reset then use an old refresh token (`401`), A7 wrong password, A8 refresh twice with the same token.
5. Read OTP codes in Mailpit (`http://localhost:8025`). Use fake addresses such as `demo@example.com`. Do not put real customer data into dev.

## 9. Not built yet (do not code against it)

- The access token is now validated on the Spaces routes (see `MOBILE_SPACES_API_INTEGRATION.md`). There is still no profile, account deletion or session list endpoint. The first protected route will say so in its own handoff.
- Social sign-in, biometrics and push are out of scope in this phase.
- Production base URL, certificate and rate limits are not decided. Do not hardcode a host.
- Regulated data: emails and names are personal data. Check with Legal or the Data Protection lead before sharing real data outside the team.

## 10. cURL cheat sheet (server developer machine)

```sh
BASE=https://localhost:8443; CA=ZayWalServer/.local/tls/ca.pem
curl --cacert $CA -sS -X POST $BASE/v1/auth/register/start \
  -H 'Content-Type: application/json' -d '{"email":"demo@example.com"}'
# read the code in Mailpit, then:
curl --cacert $CA -sS -X POST $BASE/v1/auth/register/verify \
  -H 'Content-Type: application/json' -d '{"email":"demo@example.com","otp":"123456"}'
```

Never use `curl -k`. If the certificate check fails, run `make tls-dev` again and re-trust the CA.
