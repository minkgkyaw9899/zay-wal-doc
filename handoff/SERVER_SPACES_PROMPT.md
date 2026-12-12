# Server prompt: access-token middleware, Spaces, invites, idempotent create

How to use: open a Claude Code session with the working directory set to `ZayWalServer`, then paste everything inside the block below.

```text
You are extending the ZayWal server (Go, Echo v5, Postgres 18, Valkey, Podman) already built for auth phase 1. ZayWal is a shared-household expense ledger, not a wallet. Sibling repos: ../zaywal-docs (shared docs), ../ZayWalIOS (client, builds against this API), ../ZayWalAndroid.

GOAL
1. Protect routes with access-token validation (does not exist yet).
2. Build the Spaces API exactly as specified, including idempotent create by client id.
Both mobile apps are already built or being built against this contract and run on fakes until you ship.

READ FIRST
1. ../zaywal-docs/api/CONVENTIONS.md (0.4: envelope, authenticated requests, idempotent creates)
2. ../zaywal-docs/features/spaces/intent.md and spec.md (endpoints, errors, rate limits, scenarios S1 to S11a)
3. ../zaywal-docs/features/offline/spec.md (why client ids matter, scenarios O2, O3, O9)
4. ../zaywal-docs/BUSINESS_LOGIC.md sections 3, 5.1, 8, 13, 14 and SDLC.md
5. Your existing CLAUDE.md, constitution and the auth code, to follow its patterns.

BUILD, IN ORDER (small PRs, one per step, conventional commits, branch from develop)
1. Auth middleware: validate the access token on protected routes. Missing or malformed: 401 token_invalid. Expired: 401 token_expired. Revoked session: 401 token_invalid. Put the user id in the request context. Add a protected test route only if useful, remove it after.
2. Migrations (golang-migrate or your existing tool): spaces (id uuid pk supplied by client or generated, name, currency MMK|USD, timezone, cycle defaults, created_at), memberships (space_id, user_id, role owner|editor|viewer, status, joined_at, unique active membership), invites (id, space_id, token_hash, expires_at, max_uses, uses, revoked_at, created_by), create_requests (user_id, id, body_hash, response, created_at) for idempotency replay kept 7 days or fold this into spaces with a request hash. Index for "my spaces" and invite lookup by token_hash.
3. GET /v1/spaces (complete list, no paging while the per-user limit is 50), POST /v1/spaces (client id optional, idempotent), GET /v1/spaces/{id}.
4. POST /v1/spaces/{id}/invites, POST /v1/spaces/{id}/invites/{inviteId}/revoke.
5. POST /v1/invites/preview (no side effect) and POST /v1/invites/accept (new members join as Editor, max 20 members, alreadyMember rule, removed member rejoin).
6. Rate limits per the spec using Valkey. 429 with Retry-After header and details.retryAfter.

IDEMPOTENT CREATE (hard requirement)
- First time: 201 { space }. Same id, same user, same normalised body (trimmed name, currency, timezone): 200 { space } with the original, nothing created twice. Same id with a different body, or an id owned by another user: 409 conflict, identical body in both cases.
- Make it race safe: two concurrent identical requests must produce one Space (unique constraint on id plus insert-or-select in one transaction). Prove it with a concurrent test.
- Space.timezone is returned. Default to the client timezone if valid IANA, else a server default.

SECURITY AND ORG RULES (non-negotiable)
- Secure by design. Parameterised queries only. Least privilege DB role. No hardcoded secrets. TLS in transit, encryption at rest.
- Invite token: 32 random bytes, base64url (43 chars), stored hashed (SHA-256 is fine for high-entropy tokens), shown once at creation, never logged. Unknown and revoked tokens give the same invite_invalid reply. Compare in constant time.
- Non-member reading a Space gets 404 not_found, same as missing.
- Logs never contain names, emails, tokens or invite tokens. Log requestId, route, status, duration.
- Never disable TLS verification or bypass auth, not even for tests. Terraform for any AWS work, assume a multi-account setup. Flag single points of failure, cost traps and vendor lock-in you notice.
- Write plainly. Never use em dashes in anything you write for me.
- Use at most 5 subagents in total, only when they save real effort.

VERIFY (do it, do not just claim it)
- Build and run all existing and new tests, paste the real ending lines. Add tests for scenarios S1 to S11a and O3, O9 (including the concurrent replay).
- Run the server under Podman and call every endpoint with curl against the real stack. Show a replayed create returning 200 with the same Space.
- Then ask me to point the iOS simulator build at it (ZAYWAL_API_BASE_URL) and run the Spaces flows end to end. Do not ask for OTP codes by reading my inbox or logs.
- Run SAST, dependency and secret scans if the pipeline has them. Report outcomes faithfully, including anything skipped.

DO NOT
- Do not commit, push or open PRs without asking me. Do not change the shared docs without telling me: if the contract needs to change, propose the doc change first.
- Do not add ATS-style exceptions, plaintext listeners or auth bypasses.
```
