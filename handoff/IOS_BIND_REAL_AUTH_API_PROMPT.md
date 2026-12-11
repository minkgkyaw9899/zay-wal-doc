# iOS prompt: bind the auth feature to the real server API

Paste the block into a session in `ZayWalIOS`. The server is built and verified for auth (register, login, forgot password, refresh, logout). Replace the fake repository with the live one.

```text
Bind the auth feature to the real ZayWal server API.

READ FIRST
1. ../zaywal-docs/handoff/MOBILE_AUTH_API_INTEGRATION.md (the integration guide: endpoints, errors, token rules, rate limits, iOS dev setup, switching from the fake repository)
2. ../zaywal-docs/api/CONVENTIONS.md (envelope, error codes, version 0.2)
3. ../zaywal-docs/features/auth/spec.md (product behaviour)

WHAT IS TRUE NOW
- Dev base URL: https://localhost:8443. HTTPS with a local CA, never disable certificate checks. Setup steps are in the guide.
- All endpoints are POST under /v1/auth/. Every response, including 404, 405, 413, 415 and 503, uses the envelope. Switch on error.code only, never show error.message.
- A code is 6 digits, valid 120 s, resend after 60 s, 5 wrong tries lock it. registrationToken and resetToken live 10 minutes and are single use.
- Access token 15 minutes, refresh token 30 days and rotating. Reusing an old refresh token revokes the whole session family. Refresh must be single-flight (one refresh at a time, other callers wait for it).
- Store the refresh token in the Keychain. Keep the access token in memory. Never log emails, codes, names or tokens.

DO
1. Add the live auth repository behind the existing repository interface. Keep the fake one for previews and tests. Choose live or fake by build configuration, not a runtime toggle a user can reach.
2. Implement register (start, verify, complete), login, forgot password (forgot, verify, reset), refresh and logout exactly as the guide says. Map every error.code in the guide's error table to a localized message (my, en, vi). Treat token_invalid and token_expired on a refresh as "session expired".
3. Handle 429 with error.details.retryAfter (show a countdown, do not retry automatically) and 503 unavailable (generic "try again later").
4. OTP field: set textContentType to .oneTimeCode and keyboardType .numberPad, so iOS offers the emailed code above the keyboard. Accept a pasted code with spaces or dashes and keep only the digits. Clear the field after a correct code or a lock. Do not log the code.
5. Do not add libraries outside the approved list without asking me.
6. Verify: xcodebuild for the simulator (build and, if tests exist, test), with the real ending lines. Then run the app against the real server (make up in ../ZayWalServer) and walk register, login, logout, forgot password. The server sends real email only to its allowlisted test addresses, so ask me for the OTP, or ask me to switch the server to Mailpit. Say plainly what you did not run.
7. Do not touch ../ZayWalServer or ../zaywal-docs. If the contract is wrong or missing something, stop and tell me instead of working around it.
8. Do not commit unless I ask. Report what changed, what was verified, what was not.
```
