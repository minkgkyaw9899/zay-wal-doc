# Handoff: auth phase 1, for the server build

Written 2026-12-11. Audience: whoever (human or Claude) builds `ZayWalServer`. The iOS client is built on a fake repository and Android is starting. The server is the authority, so its behaviour decides whether both clients work.

Read order: this file, `api/CONVENTIONS.md`, `features/auth/intent.md`, `features/auth/spec.md`, `BUSINESS_LOGIC.md` (sections 4, 13, 14), `SDLC.md`.

## 1. Status

| Item | State |
|---|---|
| Server code | Only `go.mod` (module `github.com/minkgkyaw9899/zay-wal-server`, Go 1.27.4). Not a git repository yet |
| Auth spec | Written, committed. Envelope now defined in `api/CONVENTIONS.md` (new, see section 6) |
| iOS | Auth built on a fake repository. `LiveAuthRepository` exists but was never run against a server, and still parses the old bare error shape |
| Android | Not started |
| Email provider | Undecided. Hide it behind an interface |

## 2. Decided stack (user, 2026-12-11)

| Concern | Choice |
|---|---|
| Language | Go (toolchain 1.27.4 installed) |
| HTTP | Echo **v5** (`github.com/labstack/echo/v5`). Verify the module path and API with `go doc` before coding, v5 differs from v4 |
| Database | PostgreSQL **18** |
| DB access | `sqlx` (`github.com/jmoiron/sqlx`) with the pgx stdlib driver. Plain SQL, no ORM |
| Migrations | `goose` (SQL files, embedded, run by a separate command, never on request path) |
| Key-value | **Valkey** (OTP, attempts, cooldown, rate limits, short tokens) |
| Architecture | Clean architecture, organised by feature |
| Containers | **Podman** (compose file works with `podman compose`). **Alpine** images for development |
| Responses | Standard request and response envelope, `api/CONVENTIONS.md` |

Other libraries (suggested, each needs a one-line reason in the plan): `valkey-io/valkey-go` (official client), `golang.org/x/crypto` (argon2id), `go-playground/validator/v10`, `log/slog` (stdlib logging), `golang-jwt/jwt/v5` (access token), `air` (dev hot reload, dev only), `testify` is **not** approved, use the standard `testing` package.

## 3. Decided product rules (do not re-ask)

Same as the clients. See `features/auth/spec.md`. In short:
1. Email + password login. Email OTP only at register and forgot password.
2. OTP: 6 digits, **120 s** expiry (config `AUTH_OTP_TTL`), single use, stored **hashed**, 5 wrong attempts then locked until a new code, new code invalidates the old, resend after **60 s** (config `AUTH_OTP_RESEND_AFTER`).
3. `registrationToken` and `resetToken`: single use, 10 minutes.
4. Password minimum 8 characters, hashed with argon2id.
5. Register start and forgot password answer identically for known and unknown emails. A known email at register start receives a "you already have an account" email instead of a code.
6. Access token short-lived (default 15 minutes). Refresh token opaque, random, stored hashed, **rotates** on every use. Reuse of an old refresh token revokes the whole session family. Password reset revokes all sessions.
7. Profile language values: `my`, `en`, `vi` (Vietnamese accepted, clients only offer `my` and `en` for now).
8. No Apple or Google sign-in, no account deletion, no device list, in this phase.

## 4. Defaults chosen in this handoff (change if you disagree)

| Topic | Default | Why |
|---|---|---|
| Where state lives | Users, password hashes, sessions and refresh families in **Postgres**. OTP hash, attempts, resend cooldown, rate-limit counters, registration and reset tokens in **Valkey with TTL** | Short-lived data expires by itself. Durable data is transactional |
| Valkey durability | OTP loss is acceptable (user requests a new code). Do not store sessions only in Valkey | A cache flush must not sign everyone out |
| IDs | UUIDv7 (`uuidv7()` is built into Postgres 18) | Sortable, no extension |
| Access token | JWT signed with EdDSA or HS256 from an env secret, claims: `sub`, `sid`, `iat`, `exp` | Stateless check, `sid` allows revocation lookups later |
| Rate limits | Per email and per IP, in Valkey, on every OTP and login endpoint | Spec requirement. Brute force is the main risk |
| Email | `Mailer` interface. Dev: Mailpit container (SMTP) so codes are visible locally. Prod provider decided later | Avoid lock-in, no real emails in dev |
| Tests | Go `testing` only, for the OTP, token and rate-limit use cases with in-memory fakes. No UI or e2e framework | Server is the authority and auth is security-critical. This differs from iOS and Android, which have none. Remove this line to match them |
| Prod image | Multi-stage build, final image Alpine, non-root, no shell tools beyond need | Alpine for development was requested. Prod image is a recommendation |
| Time source | Injected `Clock` interface | Makes 2-minute expiry testable without sleeping |
| Config | Environment variables only, validated at startup, fail fast. `.env.example` committed with fake values, `.env` ignored | No secrets in git |

## 5. Risks to keep in front of you

- **Account enumeration** through timing or body differences on register start, forgot password and login. Use constant-ish work (always hash, always return the same body).
- **OTP brute force.** 6 digits is 1,000,000 values. Attempt limit and per-IP and per-email rate limits are the real protection, so they must be atomic in Valkey (Lua script or `SET NX` plus `INCR`, not read-then-write).
- **Valkey is a single point of failure for auth.** If it is down, return `503 unavailable`, never skip the check. Note HA for production in the plan.
- **Email delivery** is a single point of failure and a cost line. Retry with backoff, log failures without the address.
- **Cost trap:** a managed Postgres and Valkey in production run all the time. Size small first.
- **Vendor lock-in:** keep email, cache and clock behind interfaces. Valkey is protocol compatible with Redis clients, but use the official client.
- **Personal data:** emails are personal data. Never log them, hash or mask in logs. Remind the user to check with Legal or the Data Protection lead before sharing real data outside the team.
- **Secrets:** JWT secret, DB password and SMTP credentials come from the environment or a secret manager in deployment. Terraform for any AWS infrastructure, multi-account. Not in this phase's scope to build, but do not design against it.

## 6. Contract change that affects the clients

`api/CONVENTIONS.md` (new) replaces the bare error body `{ "code": ... }` with the envelopes `success/data/meta` and `success/error/meta`, moves `attemptsLeft` and `retryAfter` into `error.details`, and answers `200 {data:{}}` instead of `204`. The server follows the new shape from day one. **iOS `APIClient` and `LiveAuthRepository` need a small update** to parse it (and Android should build it that way from the start). That iOS change is not done yet.

## 7. Verification expected on the server

- `go build ./...`, `go vet ./...`, `gofmt -l .` clean. `govulncheck ./...` if available (report if not).
- `goose` migrations apply up and down on a fresh Postgres 18 in Podman.
- Manual run with `curl` (or a small script) against the running container for every endpoint and for acceptance scenarios A1 to A8, including a **real 2-minute wait** for expiry and the 60 s cooldown.
- Check logs contain no emails, passwords, codes or tokens.
- Prove the envelope: every success and error, including panics and 404 and 405, uses it.
- Hand the base URL and a short run guide to the user so the iOS app can switch from the fake to the live repository. Release builds of the clients need an HTTPS URL, so state how local HTTPS will be handled (do **not** ask clients to allow cleartext).

## 8. What comes after auth

Spaces, invites, expenses, attendance, cycles. Money is integers, the server computes every share and balance, clients only preview. Roles and collector status are enforced on the server. None of that is in scope now, but keep the feature-folder layout ready for it.
