# iOS prompt: build, run and test the auth feature on a physical iPhone

Server side first (on the Mac, in `ZayWalServer`): `TLS_EXTRA_SANS=Mins-MacBook-Air.local make tls-dev-lan`, then `make up-lan`. On the phone: install the dev CA profile, turn on full trust (see `ZayWalServer/docs/run-guide.md` section 6), enable Developer Mode, plug in and trust the Mac. Then paste the block into a session in `ZayWalIOS`.

```text
Check, finish and run the ZayWal iOS app against the real dev server on my physical iPhone, then test the auth flows on the device.

READ FIRST
1. ../zaywal-docs/handoff/MOBILE_AUTH_API_INTEGRATION.md (sections 1, 2, 4, 5 and 6) and ../zaywal-docs/api/CONVENTIONS.md
2. ../ZayWalServer/docs/run-guide.md section 6 (Physical device), read only.

FACTS
- Server base URL for the phone: https://Mins-MacBook-Air.local:8443 (the .local name, never the Wi-Fi IP). HTTPS signed by a local dev CA that I installed on the phone and trusted under Certificate Trust Settings.
- The simulator URL is https://localhost:8443 and must keep working.
- I start the server with `make up-lan` while testing. Real OTP mail goes only to my allowlisted test addresses. When the app asks for a code, ask me for it. Do not read my inbox or the server logs for it.

CHECK FIRST (report each as pass or fail before changing anything)
1. The base URL comes from build configuration per configuration. Debug uses the .local URL for device builds. Release has no default and fails fast when unset. Show exactly where each value is set.
2. No ATS exception, no cleartext, no URLSession challenge handler or delegate that accepts any certificate, no trust override anywhere. If you find one, stop and tell me.
3. The live auth repository is bound to the real API as the guide says (register start, verify, complete; login; forgot, verify, reset; refresh single-flight; logout), error.code mapping, 429 countdown from details.retryAfter, 503 message. Refresh token in the Keychain (AfterFirstUnlockThisDeviceOnly), access token in memory only.
4. Nothing logs emails, codes, passwords, names or tokens, in app logs or crash text.
5. Info.plist has NSLocalNetworkUsageDescription (iOS asks permission before reaching a .local host on the Wi-Fi). Add it for Debug with a plain sentence if missing.
6. OTP field: textContentType .oneTimeCode and keyboardType .numberPad, so iOS offers the emailed code above the keyboard. A pasted code with spaces or dashes keeps only the digits. The field is cleared after a correct code or a lock.

IMPLEMENT whatever is missing. Do not add libraries outside the approved list without asking me. Do not touch ../ZayWalServer, ../ZayWalAndroid or ../zaywal-docs. If the contract is wrong or incomplete, stop and tell me.

BUILD AND RUN ON THE DEVICE
1. List devices with `xcrun xctrace list devices` and `xcrun devicectl list devices`. Show the real output. If my iPhone is not available, tell me what to fix (cable, unlock, Trust, Developer Mode) and wait.
2. Signing: use my existing team and automatic signing. If there is no development team, stop and ask me. Never commit signing settings or provisioning files with my team or device identifiers.
3. Build for the device with xcodebuild, Debug configuration. Paste the real ending lines. Zero warnings from our code.
4. Install and launch with `xcrun devicectl device install app` and `xcrun devicectl device process launch`. If it fails on trust, tell me to trust the developer under Settings > General > VPN & Device Management.
5. Before testing, ask me to open https://Mins-MacBook-Air.local:8443/readyz in Safari on the phone and tell you whether it shows the ready envelope with no certificate warning. If it warns or fails, stop. Do not work around it in the app.

TEST ON THE DEVICE (tell me what to tap, I confirm what I see)
A. Register with a new email I give you: start, wrong code (attemptsLeft shown), correct code, complete with name and password, lands signed in. Check that iOS offers the code above the keyboard when the mail arrives.
B. Kill the app, reopen: still signed in.
C. Logout, login again. A wrong password shows the invalid credentials message, not a generic error.
D. Forgot password: start, verify, reset. The old password fails, the new one works.
E. Request a code twice quickly: the second shows a resend countdown from details.retryAfter, no automatic retry.
F. I stop the server (`make down`), you tap login: the app shows a try-again-later message and does not crash. Then I run `make up-lan`.
Use languages my, en and vi at least once for an error message.

RULES
- Fake or my own test addresses only. Never put codes, emails, passwords or tokens in your report.
- Do not commit unless I ask. Never use em dashes.
- Report: files changed, real command output tails, what passed on the device, what failed, what you could not verify, and a suggested conventional commit message.
```
