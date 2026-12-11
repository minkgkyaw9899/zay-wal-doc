# Intent: Spaces (home, create, invite, join)
Author: Min Kaung Kyaw. Status: draft. Date: 2026-12-11.

## Problem
After signing in, a user has nowhere to go. Every later feature (expenses, attendance, cycles) lives inside a Space (BUSINESS_LOGIC 2, 5.1), and a household only works if its members can get into the same Space.

## Proposed outcome
- A signed-in user sees a Home screen listing every Space they belong to.
- Any user can create their own Spaces, as many as they like (5.1.4).
- Any user can join another user's Space by scanning a QR code with the camera, or by opening or pasting an invite link.
- The Owner or an Editor can create the QR and link (3.3, 8.1). A new member joins as Editor (8.4).

## Affected users and systems
iOS, Android, server. All signed-in users. Roles involved: Owner (creator), Editor (default for new members). Viewer exists but nothing in this phase assigns it.

## Constraints
- Server is authoritative for membership, roles and invite validity (R-ROLE-3). Clients hide UI but never enforce.
- Invite tokens are random, unguessable, hold no personal data, expire and are rate-limited (8.2, 8.8, 14). A link or QR must never join anyone by itself: the user sees the Space name and member count and taps Join (8.3).
- Link form until a domain exists: `zaywal://join/<token>`. Universal Links (https) come later.
- Space size limit 20 members (5.1.5).
- No money is involved in this phase.

## Open questions
1. Per-user Space limit to stop abuse [DEFAULT 50, server config].
2. Whether Viewers may be invited directly (not in this phase, new members are Editors).
3. Join notifications to all members (8.6) wait for the notifications phase (12).
