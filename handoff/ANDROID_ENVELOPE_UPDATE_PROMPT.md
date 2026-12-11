# Android prompt: adopt the standard API envelope

Paste the block into the existing Android session (or a new one in `ZayWalAndroid`).

```text
The shared API contract changed. Update the Android app to the standard request and response envelope.

READ FIRST
1. ../zaywal-docs/api/CONVENTIONS.md (the envelope, status mapping, details keys)
2. ../zaywal-docs/features/auth/spec.md (error codes; it now points to the envelope)
3. For reference only, the iOS change: in ../ZayWalIOS run `git show 344dd0e` (APIClient.swift and AuthError.swift).

WHAT CHANGED
- Success: { "success": true, "data": { ... }, "meta": { "requestId": "..." } }. Read the payload from `data`. Operations that used to answer 204 now answer 200 with "data": {}, so do not rely on an empty body or on 204.
- Error: { "success": false, "error": { "code", "message", "details"? }, "meta": { ... } }. `attemptsLeft` and `retryAfter` now live in `error.details`, not at the top level.
- Switch on `error.code` only. Never show `error.message` to the user (it is English, for logs). Show the localized strings from strings.xml.
- Also map `token_invalid` and `token_expired` to "session expired" (clear the session, go to Welcome), same as iOS.
- A body that cannot be parsed: 401 means session expired, anything else means a generic server error.

DO
1. Find the networking layer and the live repository (OkHttp client, kotlinx.serialization DTOs). Add two small @Serializable envelope types (success with generic data, error with code and details). Parse once in the HTTP client, not in each repository method.
2. Update the typed error mapping so attemptsLeft and retryAfter come from error.details.
3. Update FakeAuthRepository only if it imitates wire shapes (it should not need to, it returns domain types).
4. Do not add dependencies. Use the approved ones only. Do not log bodies, emails, codes or tokens.
5. If docs/plans/auth.md mentions the old error shape, update it in the same change.
6. Verify: ./gradlew :app:assembleDebug with the real ending lines, zero warnings from our code. No server exists yet, so say plainly that the live path is unverified. If you can, check the envelope parsing by a quick throwaway scratch file or a debug-only snippet that you delete afterwards (no test target, same rule as before) using these two samples:
   {"success":true,"data":{"expiresIn":120,"resendAfter":60},"meta":{"requestId":"x"}}
   {"success":false,"error":{"code":"otp_invalid","message":"m","details":{"attemptsLeft":3}},"meta":{"requestId":"x"}}
7. Do not commit unless I ask. Report what changed, what was verified, what was not.

Rules as before: secure by design, HTTPS only, no em dashes, at most 5 subagents total for the whole Android job (count the ones already used).
```
