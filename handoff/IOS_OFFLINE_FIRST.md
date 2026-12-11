# iOS handoff: Offline-first

Status 2026-12-11. Read before starting `feat/offline-first` in `ZayWalIOS`.

## Where things stand
- Spaces (PR #2 into `develop`) is built on a fake repository. `LiveSpaceRepository` is written to spec but never run because the server has no Spaces API yet (`handoff/SERVER_SPACES_PROMPT.md`).
- Offline-first is specified in `features/offline/spec.md`. API additions: client `id` on `POST /v1/spaces`, `timezone` on `Space`, complete `GET /v1/spaces`.

## Decided
- First phase: read cache plus queued Create Space. Invites and Join stay online-only and say "Needs internet".
- Storage: SwiftData (system framework, no dependency). No third-party packages.
- Order: merge Spaces PR first, then branch `feat/offline-first` from `develop`. Docs PR for this feature merges first so the plan cites a real docs SHA.

## Build plan (summary, full version in the iOS plan file)
1. `NetworkMonitor` (`NWPathMonitor`, `@Observable`).
2. `SpaceLocalStore` (`@ModelActor`) with `CachedSpace` and `PendingOperation`, versioned schema, scoped by user id, Data Protection on, excluded from backup.
3. `SyncEngine`: ordered drain, retry and backoff rules from spec item 5, reconcile from `GET /v1/spaces`.
4. `SpaceStore` between view models and repositories: `cached()`, `refresh()`, `create`, `retry`, `discard`, `pendingCount`.
5. `SpaceRepository.createSpace` takes a client `id` (UUID). Fake repository becomes idempotent by id and gains an offline switch for DEBUG.
6. UI: cache first, offline notice, Waiting and Failed rows (icon plus words), Invite disabled for a Waiting Space, logout warning, DEBUG "Simulate offline" switch.
7. Spec fix-ups: Space gets `timezone`, so show invite expiry in the Space timezone (open item from the Spaces review).

## Do not
- Store tokens, invite tokens or names in logs. No `print`.
- Add a test target (decided: no automated tests). Verify by hand and say so.
- Touch protected settings (entitlements, Info.plist privacy keys, ATS, signing). Offline needs none.

## Open items
- Native Burmese review for new strings (Waiting to upload, offline notice, Retry, Discard, Needs internet).
- Server must ship idempotent create before the live path can be verified. Until then, scenarios O2 and O3 are proven on the fake only.
