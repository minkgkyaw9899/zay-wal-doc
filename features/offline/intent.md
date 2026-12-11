# Intent: Offline-first

## Why
Households use ZayWal in kitchens, markets and buildings with weak or no signal. An app that shows a spinner or an error when the network drops feels broken, and a member who records an entry at the shop must not lose it. BUSINESS_LOGIC 13 already says clients may queue entries offline with a client UUID. This feature makes that real and shared across iOS and Android.

## Principle
The phone keeps a local copy and shows it first. The server stays the authority for every number (BUSINESS_LOGIC 13). Changes made offline are saved on the phone as queued operations and uploaded later, safely. The user can always see what is saved and what is still waiting.

## Users and moments
- A member opens the app on the bus with no signal and still sees their Spaces.
- A member creates a Space (later: an expense) offline. It appears at once with a "waiting" mark and uploads when the network returns, never twice.
- A member logs out with something unsent. The app tells them before it deletes it.

## Scope of the first offline phase
In: read cache of the Space list, queued Create Space, sync engine, offline and waiting indicators, wipe on logout.
Out: expenses, attendance, edit queue and version conflicts (the layer is built so they plug in), background sync tasks, push, multi-device merge screens.

## Success
- The Home list opens with no network and shows the last known data.
- Create Space works with no network and ends with exactly one Space on the server after any number of retries.
- Nothing a user typed is dropped silently.
- No new third-party dependency on either platform.
