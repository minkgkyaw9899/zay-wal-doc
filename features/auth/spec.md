# Spec: Auth (from intent.md 2026-12-10)

## Behaviour
Account rules: BUSINESS_LOGIC 4. Security rules: BUSINESS_LOGIC 14.
- **Register:** email > OTP > display name, password, language > signed in.
- **Login:** email + password > signed in.
- **Forgot password:** email > OTP > new password > must log in again. All existing sessions are revoked.
- **OTP:** 6 digits, valid 2 minutes (`expiresIn` = 120, from server config), single use, stored hashed. Max 5 wrong attempts, then locked until a new code is sent. Resend allowed after `resendAfter` seconds (default 60). A new code invalidates the previous one.
- Responses for register-start and forgot-password are identical whether or not the email exists (no account enumeration). An existing email at register-start receives a "you already have an account" email instead of an OTP.
- Clients count down from the server's `expiresIn`, never a hardcoded value.

## Rules touched
None of the money rules or invariants. R-ROLE rules are not involved (no space yet).

## API and data changes
Base path `/v1/auth`. JSON. Success and error envelopes, status mapping and headers are defined in `api/CONVENTIONS.md`. `retryAfter` and `attemptsLeft` are in `error.details`. Operations shown as 204 below answer `200` with `data: {}` instead.

| Endpoint | Body | Success |
|---|---|---|
| POST /register/start | email | 200 {expiresIn, resendAfter} |
| POST /register/verify | email, otp | 200 {registrationToken} |
| POST /register/complete | registrationToken, displayName, password, language (my, en, vi) | 201 {accessToken, refreshToken, expiresIn, user} |
| POST /login | email, password | 200 same as above |
| POST /password/forgot | email | 200 {expiresIn, resendAfter} |
| POST /password/verify | email, otp | 200 {resetToken} |
| POST /password/reset | resetToken, newPassword | 204, revokes all sessions |
| POST /token/refresh | refreshToken | 200 new pair, old refresh token revoked (rotation) |
| POST /logout | refreshToken | 204 |

Error codes: `otp_expired`, `otp_invalid` (attemptsLeft), `otp_locked`, `rate_limited` (retryAfter), `invalid_credentials`, `weak_password`, `validation_failed`.
`registrationToken` and `resetToken` are single use and expire in 10 minutes [DEFAULT].
Rate limits per email and per IP on every OTP-sending and verifying endpoint.

## Acceptance scenarios (extend BUSINESS_LOGIC 17, numbers to be assigned on merge)
A1. Register happy path: valid OTP within 2 minutes creates the account and signs in.
A2. OTP expired: a correct code entered after 2 minutes is rejected with `otp_expired`, Resend issues a new code, and the old code no longer works.
A3. Wrong OTP: shows attempts left. The 5th wrong attempt returns `otp_locked`.
A4. Resend before `resendAfter` is rejected with `rate_limited`.
A5. Forgot password for an unknown email returns the same response as a known one.
A6. Password reset revokes existing sessions: the old refresh token fails.
A7. Login with a wrong password returns `invalid_credentials` and does not say which field was wrong.
A8. Refresh token reuse after rotation is rejected and revokes the session family.

## Flagged concerns
- Security: OTP brute force (mitigated by attempts and rate limits), enumeration (identical responses), token theft (rotation, secure storage).
- Personal data: email is personal data. Never log it, mask in analytics.
- Single point of failure and cost: email delivery. Use a managed provider with retry and a monitored failure rate. Avoid lock-in by hiding it behind a server interface.
- Conflict check: BUSINESS_LOGIC 4 says "email + password". OTP email verification is an addition, so update section 4 and the change log in the same PR as this spec.

## Out of scope
Apple and Google sign-in, biometric unlock, account deletion, social profile, multi-device session list.
