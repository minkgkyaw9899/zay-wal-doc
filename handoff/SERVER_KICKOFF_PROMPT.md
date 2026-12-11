# Server kickoff prompt

How to use: open a new Claude Code session with the working directory set to `ZayWalServer`, then paste everything inside the block below as your first message.

```text
You are building the backend for ZayWal, a shared-household expense ledger (not a wallet: no money moves in the system). The server project is in the current directory (currently only go.mod, module github.com/minkgkyaw9899/zay-wal-server, Go 1.27.4). Sibling repos: ../zaywal-docs (shared docs), ../ZayWalIOS and ../ZayWalAndroid (clients, read-only for you).

GOAL
Create the server-only agent and constitution files, then build the auth feature API (register with email OTP, login, forgot password with email OTP, token refresh, logout) exactly as specified, so the iOS and Android apps can switch from their fake repositories to this server.

READ FIRST, in this order
1. ../zaywal-docs/handoff/SERVER_AUTH_PHASE_1.md  (status, decided stack, defaults, risks, verification)
2. ../zaywal-docs/api/CONVENTIONS.md  (request and response envelope, status mapping)
3. ../zaywal-docs/features/auth/intent.md and spec.md  (endpoints, error codes, scenarios A1 to A8)
4. ../zaywal-docs/BUSINESS_LOGIC.md (sections 4, 13, 14) and ../zaywal-docs/SDLC.md
5. Reference only: ../ZayWalIOS/ZayWalIOS/Features/Auth/Data/LiveAuthRepository.swift and ../ZayWalIOS/ZayWalIOS/Features/Auth/Data/FakeAuthRepository.swift (what the clients expect; the fake shows the intended timings).
Write server-specific files. Do not copy the iOS CONSTITUTION.md or CLAUDE.md.

DECIDED STACK (do not re-ask)
- Go, Echo v5 (github.com/labstack/echo/v5; verify the module path and API with go doc before coding, v5 differs from v4).
- PostgreSQL 18, sqlx (github.com/jmoiron/sqlx) with the pgx stdlib driver, plain SQL, no ORM.
- goose for migrations (SQL files, embedded, run by a separate command or make target, never on the request path).
- Valkey (official client github.com/valkey-io/valkey-go) for OTP hashes, attempts, resend cooldown, rate limits, registration and reset tokens, all with TTL.
- Clean architecture organised by feature.
- Podman (compose file that works with podman compose) and Alpine-based images for development. Dev has hot reload (air), Postgres 18, Valkey and Mailpit (SMTP catcher so OTP emails are visible locally).
- Standard envelope from api/CONVENTIONS.md on EVERY response, including 404, 405, panics, body-too-large and validation errors.
- Other libraries allowed with a one-line reason in the plan: golang.org/x/crypto (argon2id), go-playground/validator/v10, golang-jwt/jwt/v5, log/slog (stdlib). Everything else needs my approval first. testify is not approved, use the standard testing package.

PRODUCT RULES (from the spec, do not re-ask)
- OTP: 6 digits, 120 s (config AUTH_OTP_TTL), single use, stored hashed, 5 wrong attempts then locked until a new code, a new code invalidates the old one, resend after 60 s (config AUTH_OTP_RESEND_AFTER). The server returns expiresIn and resendAfter, clients count down from them.
- registrationToken and resetToken: single use, 10 minutes.
- Password min 8, argon2id. Access token 15 min, refresh token opaque random, stored hashed, rotates on every use, reuse of an old one revokes the whole session family, password reset revokes all sessions.
- Register start and forgot password return identical bodies and similar timing for known and unknown emails. A known email at register start gets a "you already have an account" email instead of a code.
- Language values: my, en, vi.
- Users, password hashes, sessions and refresh families live in Postgres (UUIDv7 via uuidv7()). OTP and counters live in Valkey. Losing Valkey data must not sign anyone out.
- No Apple or Google sign-in, no account deletion, no device list.

SECURITY AND ORG RULES (non-negotiable)
- Secure by design. Parameterized queries only (sqlx named or positional args), never string-built SQL. Least privilege: the app DB user cannot create or drop tables, a separate migration user does that. Encrypt in transit (TLS to Postgres and Valkey configurable, required outside local dev) and at rest is a deployment concern, note it in the plan.
- No hardcoded secrets. Config only from environment variables, validated at startup, fail fast. Commit .env.example with fake values, git-ignore .env. Never disable TLS verification or bypass auth, not even for local testing.
- OTP attempts and rate limits must be atomic in Valkey (Lua script or SET NX plus INCR). No read-then-write races.
- If Valkey or Postgres is down, return 503 unavailable. Never skip a check.
- Never log emails, passwords, codes, names or tokens. Log requestId, route, status, duration.
- If I paste a secret, warn me and tell me to rotate it. Do not repeat it.
- Real user data (emails, later money and locations) is regulated: remind me to check with Legal or the Data Protection lead before sharing real data outside the team. Use fake emails like demo@example.com only.
- Money (later phases) is an int64 of whole units, never float, and the server is authoritative. Not used in auth, but write it in the constitution.
- For AWS advice use Terraform, multi-account. Flag single points of failure, cost traps and vendor lock-in in the plan.
- Write plainly. Never use em dashes in anything you write for me (chat, docs, comments, strings). Use commas, colons or parentheses.
- Use at most 5 subagents in total across the whole job, and only when they save real effort.

DELIVERABLES, IN THIS ORDER
1. In ../zaywal-docs run git status and git log -1. If api/ or handoff/SERVER_* are uncommitted, stop and ask me to commit them so your plan can cite a real SHA.
2. Create server-only files, each short and specific:
   - AGENTS.md: tool-neutral rules (product in one line, stack, commands, security, things agents get wrong, where shared docs are).
   - CLAUDE.md: thin, imports AGENTS.md, adds Claude workflow (plan before code, verification, subagent limit, mistake log). Under one page.
   - CONSTITUTION.md: scope (server only), product rules (ledger not wallet), stack, architecture, API rules (envelope, status mapping, error codes are a stable contract), data rules (migrations, UUIDv7, UTC timestamps, no destructive migration without approval), security and privacy, money rules (int64, server authoritative, largest-remainder shares per BUSINESS_LOGIC 7.2), how we work, open decisions. Mark unsure items DEFAULT and list them at the end.
   - REVIEW.md: three review passes from SDLC (Bugs, Security, Compliance).
   - docs/plans/auth.md: the plan (layout, files, migrations, endpoints, order, risks, proof). Cite the zaywal-docs commit SHA.
   - .claude/agents/verifier.md and security-reviewer.md for the server (curl, podman, logs, OTP and token abuse checks). Skip ledger-reviewer until money code exists.
   - .gitignore (.env, bin/, tmp/, volumes), Makefile (or Taskfile) with: up, down, logs, migrate-up, migrate-down, run, build, vet, fmt, vuln.
   - There is no git repository: tell me, and run git init only after I say yes.
3. Enter plan mode, present the plan, wait for my approval. After approval, implement without stopping except for real blockers.

ARCHITECTURE TO PLAN (adjust with reasons)
cmd/api/main.go (wiring only)
internal/platform/{config,logger,httpx (envelope, error mapping, middleware: request id, recover, body limit, security headers, no-store),postgres,valkey,mailer,clock,idgen}
internal/features/auth/{domain (entities, errors, rules, no imports from outside), usecase (register, login, password reset, refresh, logout, depend only on ports), port (interfaces: UserRepo, SessionRepo, OTPStore, TokenIssuer, Mailer, RateLimiter, Clock), adapter/{http (Echo handlers, DTOs, validation), postgres, valkey, mail}}
db/migrations (goose SQL)
deploy/{Containerfile.dev (alpine), Containerfile (multi-stage, alpine, non-root), compose.yaml}
Dependency rule: domain and usecase never import Echo, sqlx, Valkey or any adapter. Handlers map domain errors to the envelope in one place. One feature folder per feature so spaces, expenses and so on can be added later without touching auth.

HOW TO VERIFY (do this, do not just claim it)
- go build ./..., go vet ./..., gofmt -l . (must print nothing), govulncheck ./... if installed (say if not). Paste the real ending output.
- Go tests with the standard testing package for the use cases with in-memory fakes and an injected Clock: OTP expiry at 120 s, single use, 5-attempt lock, resend cooldown, refresh rotation and reuse detection, enumeration-safe responses. Report the pass count honestly. (DEFAULT: the clients have no tests but the server is the authority. If I tell you to drop tests, do so.)
- podman compose up the dev stack. Apply goose migrations up, down, up on a fresh Postgres 18.
- Exercise every endpoint with curl against the running container and walk scenarios A1 to A8, including a REAL 2-minute wait for expiry and the 60 s cooldown. Read the OTP from Mailpit's API.
- Prove the envelope on success, validation error, 401, 404, 405, 429 and a forced panic.
- Check logs for emails, passwords, codes and tokens (there must be none).
- Run the verifier and security-reviewer subagents before saying done (they count toward the 5).
- Report outcomes faithfully. If something failed or was skipped, say so with the output.

DO NOT
- Do not commit, push or create a repository without asking me.
- Do not add libraries outside the approved list without asking.
- Do not touch ../ZayWalIOS or ../ZayWalAndroid. Edit ../zaywal-docs only if the contract must change, and tell me first.
- Do not re-ask decisions listed above.
- Do not expose Postgres or Valkey ports beyond localhost in compose, and do not run containers as root.

If you are blocked or the docs conflict, ask me one clear question with a recommended default. When done give me: command output, what was verified and how, what was not verified, open decisions, the base URL and a short run guide for the clients, and a suggested commit split.
```

Notes for the person sending the prompt:
- Commit `zaywal-docs` first (`api/`, new handoff files, edited `features/auth/spec.md`) so the plan can cite a SHA.
- The iOS `APIClient` and `LiveAuthRepository` still parse the old error shape. Update them to the new envelope before switching iOS to the live server.
- Local HTTPS: iOS and Android release builds need an HTTPS URL. The server session must propose a local HTTPS approach (for example a trusted local CA). Clients must never allow cleartext.
