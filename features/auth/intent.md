# Intent: Auth (email, OTP, password)
Author: Min Kaung Kyaw. Status: draft. Date: 2026-12-10.

## Problem
Every ZayWal feature needs a signed-in user (BUSINESS_LOGIC 4). No auth exists on the server or any client yet.

## Proposed outcome
Users can register, log in and reset a forgotten password with email, a one-time code (OTP) and a password. The OTP expires after 2 minutes.

## Affected users and systems
iOS, Android, server. All users, before they belong to any space (no roles involved yet).

## Constraints
- OTP verifies email ownership at register and forgot password only. Login is email + password.
- OTP expiry is 2 minutes, owned by server config.
- No Apple or Google sign-in in this phase.
- TLS only, tokens in platform secure storage, no secrets in builds (BUSINESS_LOGIC 14).

## Open questions
1. Email delivery provider and its cost, retry and failure behaviour (server decision).
2. Access and refresh token lifetimes.
3. (Resolved) Password min 8 chars, 6-digit OTP, resend cooldown 60 s, 5 wrong attempts, 10-minute verification tokens.
