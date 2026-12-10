# ZayWal: AI-Native SDLC

Version: 0.1 (draft) | Status: For review | Audience: iOS, Android, Backend

How we build ZayWal on every platform. Based on the Anthropic "AI-Native SDLC Playbook" (Louis Claxton, 54 pages). This file is **shared and platform-neutral**. Platform-specific rules (constitution, agents, design system) live in each platform repo and are **not** shared.

Items marked **[DEFAULT]** are my recommendations awaiting your approval. Review them in section 10.

---

## 1. Principle

Code is no longer the bottleneck. Planning, review, testing and release still run at human speed, so we move our effort there. AI writes most of the code. **Humans stay accountable for every decision that needs judgment**, and every stage ends by committing a file the next stage reads. The commit chain is the audit trail: who asked for what, what the agent produced, who approved it.

```
intent.md  >  spec.md  >  plan.md  >  diff + tests  >  PR + review findings  >  release  >  monitoring  >  next intent.md
```

---

## 2. Source of truth

| Artifact | Lives in | Why |
|---|---|---|
| `BUSINESS_LOGIC.md` | `zaywal-docs` repo | One business rulebook for iOS, Android, server. |
| `SDLC.md` (this file) | `zaywal-docs` repo | One process for all teams. |
| `intent.md`, `spec.md` per feature | `zaywal-docs` repo, `features/<slug>/` | A feature spans platforms, so its "what" is written once. |
| `plan.md` per feature | Each platform repo, `docs/plans/<slug>.md` | The "how" differs per platform. |
| Code, tests, PRs | Each platform repo | |
| Tickets | Existing tracker, linked by ID in the artifacts and by commit SHA in the ticket | Linkage is the minimum bar. Do not keep two truths. |

**Shared docs home [DECIDED]:** a dedicated `zaywal-docs` repo, checked out next to `ZayWalIOS`, `ZayWalAndroid` and `ZayWalServer`. Platform repos read it at `../zaywal-docs/`. One copy only: never duplicate these files into a platform repo. **Risk:** a platform branch can be built against a stale checkout, so pull `zaywal-docs` before starting a plan, and cite the docs commit SHA in each `plan.md`.

---

## 3. Stages and gates

| Stage | Human does | Claude does | Artifact | Gate (human decision) |
|---|---|---|---|---|
| 1 Plan | Describes the problem in own words | Asks analyst questions, writes `intent.md` | `intent.md` | Product owner accepts or closes it |
| 2 Design | Reviews, resolves flagged concerns | Reads intent + business logic, writes `spec.md`, flags conflicts | `spec.md` | Product owner accepts; tech lead for higher-risk items |
| 3 Build | Interrogates and approves the plan | Plan mode first, then implements | `plan.md`, code | Engineer approves plan before any code |
| 4 Test | Defines the target | Runs build and tests until green, shows output | Tests, logs | Evidence attached to PR |
| 5 Deploy | Code owner approves | Reviews PR against spec and plan, fixes comments | PR | Code owner approval, release manager for production |
| 6 Maintain | Triages findings | Diagnoses anomalies, writes new `intent.md` | Incident record | Service owner triages |

**Never skipped:** nothing is implemented without an accepted plan, and the agent that wrote the code never approves it.

### 3.1 Plan: `intent.md`

Template, short on purpose:

```
# Intent: <name>
Author: <name>. Status: draft | accepted | closed. Date: <YYYY-MM-DD>.
## Problem
## Proposed outcome
## Affected users and systems     (iOS / Android / server / which roles)
## Constraints
## Open questions
```

### 3.2 Design: `spec.md`

Claude takes `intent.md` plus `BUSINESS_LOGIC.md` and produces:

```
# Spec: <name> (from intent.md <date>)
## Behaviour                 reference BUSINESS_LOGIC sections, do not restate them
## Rules touched             which R-xxx rules and invariants this feature affects
## API and data changes      for server and every client
## Acceptance scenarios      numbered, platform-neutral, extend section 17 of BUSINESS_LOGIC
## Flagged concerns          security, regulated data, money, conflicts between rules
## Out of scope
```

If a feature changes a business rule, **update `BUSINESS_LOGIC.md` in the same PR as the spec** and add a change log line. The rulebook must never lag the product.

### 3.3 Build: `plan.md`

Per platform repo. Names the files that change, order of work, risks, and the proof (which tests, which screenshot). Test: an engineer who never saw the conversation could implement from it. If implementation departs from the plan, update `plan.md` in the same commit.

### 3.4 Test: feedback loop

- Every session has a one-command build, plus a one-command test where the platform has tests, and pastes the real output before reporting done. A platform may defer automated tests (iOS does for now, see its constitution) but must say so in its `CLAUDE.md`, and the server stays the test authority for money logic.
- Bug fix = failing test first, committed, then the fix. The fix must not edit the test.
- **Acceptance scenarios (BUSINESS_LOGIC section 17) are the cross-platform test source.** Server and each client map every scenario to a test and cite its number in the test name. The money invariants (`sum of balances = F - AO`, `F >= 0`, `AO >= 0`) are asserted in server tests after every ledger operation.
- UI work closes the loop with a screenshot against the approved mock.

### 3.5 Deploy: review and gates

- All changes arrive by PR. Branch protection requires a code owner. The agent has no route to push to `main`.
- Each repo has a `REVIEW.md` with three passes: **Bugs**, **Security**, **Compliance** (matches `spec.md`, `plan.md`, `BUSINESS_LOGIC.md`). Important means breaks behaviour, leaks data or breaches policy. Style is a nit.
- Production release needs a named release authorization, enforced by a hook or pipeline gate, not by habit.
- Money logic and permission logic (roles, collectors, former members) are **critical code**: always human-reviewed, never auto-merged.

### 3.6 Maintain: close the loop

Crash rate, API 5xx rate, and ledger-invariant violations are the first metrics to watch. Detection is deterministic (thresholds in version-controlled config). A breach invokes Claude read-only to diagnose, and the finding is written as a new `intent.md`. Any fixed incident gets a permanent regression test.

---

## 4. Security and compliance baseline (all platforms)

Follows Yoma Fleet engineering standards.

- Secure by design: parameterized queries, least-privilege IAM, encryption in transit and at rest, **no hardcoded secrets**, never disable TLS verification or bypass auth, even "just for testing".
- Server enforces roles, collector rights and membership state. Clients hide UI but never rely on it (R-ROLE-3).
- CI is DevSecOps: SAST, dependency scanning (SCA), secret scanning, signed artifacts.
- AWS infrastructure is Terraform, multi-account. Flag single points of failure, cost traps and vendor lock-in in every design.
- **Regulated and personal data:** names, attendance, money records and receipt photos are personal data (BUSINESS_LOGIC section 14). Check with Legal or the Data Protection lead before sharing real data externally, including screenshots, analytics, crash reports, and any prompt sent to an AI tool. Use fake data in development, tests and demos.
- Never paste credentials into a chat or a file. If it happens, rotate immediately.

---

## 5. Agent configuration is code

- Each platform repo keeps its own `CLAUDE.md` (under one page), constitution, subagents in `.claude/agents/`, skills in `.claude/skills/`, and hooks in `.claude/settings.json`. Changes are reviewed in PRs like code.
- **Rule:** when Claude makes the same mistake twice, the correction goes into `CLAUDE.md`.
- A skill is advisory. Anything that must always hold (no secrets in the diff, no edits to test files during a fix, production gate) gets a **hook** behind it.
- Run two or three Claude sessions in parallel worktrees only while you can still review each one properly.
- Config changes to `CLAUDE.md`, skills or hooks should be regression-tested with a small eval set (20 to 50 real tasks) once the team has one. **[DEFAULT]** Start after the first release, not before.

---

## 6. Definition of done (every PR, every platform)

1. Links to `intent.md` and `spec.md`. Plan updated if the work departed from it.
2. Build, tests and lint pass, with real output pasted.
3. Each affected acceptance scenario has a test.
4. No secrets, no real personal data, no new permission without a reason.
5. Business logic changes also change `BUSINESS_LOGIC.md` and its change log.
6. AI review findings addressed or explicitly dismissed with a reason. Human code owner approved.

---

## 7. Metrics

| Stage | Leading | Lagging |
|---|---|---|
| Plan | Time from first conversation to committed `intent.md` | Share of intents accepted into Design |
| Design | Time from `intent.md` to `spec.md` commit | `spec.md` commits after the first `plan.md` (rework) |
| Build | Share of changes merged from the first pass | Rework cycles per change |
| Test | First-pass CI success rate | Change failure rate |
| Deploy | Time to first review | Defects caught before merge vs escaping |
| Maintain | Time from breach to `intent.md` | Repeat incidents of the same class |

All are readable from git history and PR metadata. Review monthly.

---

## 8. Adoption order

1. This doc and `BUSINESS_LOGIC.md` agreed (now).
2. Per repo: constitution, `CLAUDE.md`, one-command build and test.
3. `intent.md` and `spec.md` for the first feature, in plan mode.
4. Hooks (secrets, test-file protection, production gate) and `REVIEW.md`.
5. AI review in PRs, then CI automation.
6. Monitoring and the maintenance loop, then evals.

---

## 9. Not in scope here

Platform architecture, design system, and UI rules. Those belong in each platform's own constitution.

## 10. Review list: defaults I added

1. (Decided) Shared `zaywal-docs` repo as home for shared artifacts (section 2).
2. `intent.md` and `spec.md` shared, `plan.md` per platform repo (section 2).
3. Money and permission code always human-reviewed (3.5).
4. Evals start after first release (section 5).
5. Scenario numbers from BUSINESS_LOGIC section 17 used in test names (3.4).

## Change log

- **0.1:** Initial version from the AI-Native SDLC Playbook.
