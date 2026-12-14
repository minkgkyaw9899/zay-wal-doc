# Spec: Space activity log (owner decision 2026-12-14)

Rules: BUSINESS_LOGIC 0.11 item 7. Audience: iOS, Android, Backend.

## What it is
One screen per Space, a tab placed before Settings. It lists what members did, newest first. Every member can read it, a Reader included. Nobody can edit it.
The app shows only **who did what kind of action and when**. It never shows an expense title, amount, note or any other detail, and the server does not send them.
Entries older than **1 year** are not shown, and the server purges them.

## Endpoint
`GET /v1/spaces/{spaceId}/activity?limit=30&cursor=` (any active member, else `404 not_found`)

- `limit`: 1 to 50, default 30. Another value answers `400 validation_failed` with `details.fields.limit`.
- `cursor`: the `nextCursor` of the previous page. Opaque, never build one. A bad one answers `400 validation_failed` with `details.fields.cursor`.
- Reply: `{ "success": true, "data": { "items": [ { "id": "uuid", "actor": { "id": "uuid", "displayName": "Aye" }, "action": "expense.delete", "at": "2026-12-14T10:00:00Z" } ], "nextCursor": "opaque or null" } }`
- `items` is never null. `nextCursor` is `null` on the last page. `at` is UTC, show it in the device time zone.
- Newest first. Two entries with the same instant keep a stable order, so paging never repeats or skips a row.

## Action codes (closed list, add a generic "did something" line for an unknown code)
| Code | Meaning for the sentence "`actor` ..." | Written by |
|---|---|---|
| `space.create` | created the Space | live |
| `member.join` | joined the Space | live |
| `expense.create` | added an expense | live |
| `expense.update` | changed an expense | live |
| `expense.delete` | deleted an expense | live |
| `expense.restore` | restored an expense | live |
| `topup.create` | recorded a top-up | live |
| `attendance.set` | changed attendance | live |
| `balance.reset` | reset the balance | later step |
| `space.rename` | renamed the Space | later step |
| `member.leave` | left the Space | later step |
| `member.remove` | removed a member | later step |
| `member.role_change` | changed a role | later step |
| `space.transfer_ownership` | transferred ownership | later step |
| `request.create` | asked for approval | later step |
| `request.approve` | approved a request | later step |
| `request.reject` | rejected a request | later step |
| `request.cancel` | cancelled a request | later step |

## Scenarios
- AL1. Owner adds an expense, an Editor edits it, the Owner deletes it. Any member reads three entries, newest first, with the right names, and no amount or note anywhere in the reply.
- AL2. `limit=2` returns two entries and a `nextCursor`. Passing it returns the rest and `nextCursor` null. No entry repeats.
- AL3. A person who is not an active member gets `404 not_found`. Another Space's entries never appear.
- AL4. An entry older than one year does not appear.
- AL5. A Reader reads the log and cannot write anything anywhere.
