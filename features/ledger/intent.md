# Intent: Ledger slice 1 (cost status, daily spend, add and edit expense, my total)
Author: Min Kaung Kyaw. Status: draft. Date: 2026-12-12.

## Problem
A Space exists but nothing happens in it. The household cannot yet record what was spent, see whether the money collected covers it, or see what each person's share is (BUSINESS_LOGIC 1, 5.2, 7.5).

## Proposed outcome
- Inside a Space, every member sees the current cycle's **cost status**: spent against available money, green with "left" or red with "over by" (7.5).
- A list of **daily totals** for the cycle, newest first. Tapping a day shows that day's expenses.
- Owner and Editors **add** an expense in 3 taps or fewer for the default case (FUND, SHARED, today, me as payer), and **edit or delete** one while the cycle is open. Delete offers undo.
- Every member sees **their own total** (their cost, paid in, over by) and a **member list** with each person's total.

## Affected users and systems
iOS, Android, server. Roles: Owner, Editor (add, edit), Viewer (read only).

## Constraints
- Ledger, not wallet: no payment wording (BUSINESS_LOGIC 1).
- Money is an integer. The server is authoritative for shares, Fund, Advances and status (13). Clients may preview only.
- Days are evaluated in the Space timezone. Writes carry a client `id` (idempotent) and, for edits, the record `version` (13).
- Closed cycles are read-only (6.3, 6.4).

## Open questions
1. Recording top-ups is **slice 2**. Until then Fund and available money are 0, so a real Space shows red from the first expense. Dev data and the iOS fake seed a top-up.
2. Attendance is not built. Until it is, every member counts as present every day (7.1 default).
3. USD amounts: integer cents [DEFAULT]. MMK has no minor unit.
4. `SPECIFIC` allocation, categories, receipt photos and the offline queue for expenses are later slices.
