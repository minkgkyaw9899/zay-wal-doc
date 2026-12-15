# ZayWal: Business Logic Specification

Version: 0.10 (draft) | Status: For review | Audience: iOS, Android, Backend

Development process for all platforms: see `SDLC.md` in this folder. Changes to a business rule must update this file and its change log in the same PR as the spec.

A shared-expense **tracking** app for people who live together and cook together. Each round the Space Owner (or another collector) collects a **custom top-up amount** in cash, in person. Groceries are paid from that money and **costs are cut from it automatically**. The app splits the **actual** cost fairly by **person-days** (someone absent for a day does not pay for that day) and shows the total cost against the money available: **green** when it fits, **red with the over amount** when it does not. If a collector temporarily pays from their own pocket (an **Advance**), the app records it and asks for it back in the next top-up request.

**The app is a ledger, not a wallet.** No money moves inside the app. Collectors collect and hold cash personally, and the app records it, calculates, and notifies.

Items marked **[DEFAULT]** are assumptions I added to fill gaps. Items marked **[DECIDED]** were confirmed by the product owner. Review all **[DEFAULT]** items in section 15.

---

## 0.11 Owner decisions of 2026-12-14 (these override anything below that disagrees)
1. **Three roles only: Owner, Editor, Reader (API value `viewer`).** There is **no collector role**. Sections 3.2, R-EXP-2, the "collector" columns of 3.3 and every "collector only" rule below are replaced by the rules here. The `isCollector` field is no longer sent.
2. **Owner can do anything without approval from anyone.** The other members are told by notification (notifications come in a later phase) and every action is written to the activity log.
3. **Top-ups (record cash received from a member): Owner only.**
4. **Editor can add, edit, and set any member's attendance, and can record an expense that another member paid (`payerId`).** A `FUND` expense may be paid by any active member.
5. **Deleting an expense:** the Owner deletes directly, no approval. An **Editor's delete needs approval from another Editor or the Owner** (the requests feature, API step 7). Until requests ship the server accepts delete and restore from the Owner only. A Reader never writes.
6. **Status colour:** when Advances are above the Fund (`over` > 0) the status is **red**.
7. **Activity log:** every action in a Space is recorded (who, what kind of action, when). All members can read it, a Reader included. The app shows only who did what kind of action and when, never an expense title, amount or note. Entries older than **1 year** are not shown and are purged. See `features/ledger/activity.md`.

## 1. Goals and Non-Goals

**Goals**
- Replace manual tracking and calculation of shared household food costs.
- Let every member enter data, with everyone notified of changes.
- Produce a fair, explainable amount per member each month, including partial attendance.
- Track the shared Fund, advances, and who has paid in.
- Keep an audit trail so disputes can be resolved without arguments.

**Non-goals (v1)**
- Moving or holding money (no in-app wallet, payments, or bank links).
- Receipt OCR, recipe planning, multi-currency conversion.
- Per-meal tracking (v1 tracks per day, see 7.1).

---

## 2. Glossary

| Term | Meaning |
|---|---|
| Space | A shared household group, such as "Our House". All data lives inside a space. |
| Member | A user's membership in a space. A user can belong to many spaces. |
| Active member | Member currently in the space. |
| Former member | Member who left or was removed. Stays in history up to the leave date. |
| Month | A calendar month in the Space timezone. The unit of the main screen, the daily list and each person's cost (6.1). There are no billing cycles. |
| Top-up amount | What a collector asks members to put in. **Custom each time**, not a fixed price and not a refill target. |
| Over amount | How much the actual cost exceeds the available money. Shown in red. Equals the outstanding Advances. |
| Collector | A member who collects top-ups and holds cash. Default is the Space Owner. A responsibility, not an RBAC role. |
| Top-up | Money a member hands to a collector for the Fund. Recorded by the collector. |
| Fund (F) | The ledger balance of collected money not yet spent. Never negative. |
| Advance | Money a member spent from their own pocket for the group, which the Fund still owes back. |
| Expense | A recorded cost, with a payer, an allocation, and a funding source. |
| Person-day | One member being present for one day. |
| Share | The part of the actual cost charged to one member. |
| Balance | For one member: money paid in minus shares charged. Positive is a credit, negative means they owe. |
| Request | What one member is asked to pay in a top-up request: their own overage plus any custom extra. |
| Reset | An Owner action that starts the running balance again from zero (6.3). |

---

## 3. Actors and Roles (RBAC)

### 3.1 Roles

| Role | Description |
|---|---|
| **Space Owner** | Creator of the space by default. Full control. Exactly one per space. |
| **Editor** | **Default role for every new member** [DECIDED]. Can add and edit data. |
| **Viewer** | Read-only. Still charged shares if present. |

### 3.2 Collectors (a responsibility, separate from roles) [DECIDED]

- The **Space Owner is the default and only collector** when a space is created.
- The Owner can **transfer, add, or remove** collectors (any active member can be one). There is always at least one.
- A collector can: record top-ups received, record advance repayments and payouts, hand over cash to another collector (a recorded entry), and send top-up requests.
- Removing a collector who still holds a recorded cash balance requires a recorded handover first (7.11).

### 3.3 Permission matrix

| Action | Owner | Editor | Viewer |
|---|:-:|:-:|:-:|
| View expenses, attendance, balances, history and reports (6.7) | Yes | Yes | Yes |
| Add expense | Yes | Yes | No |
| Edit / delete **own** expense | Yes | Yes | No |
| Edit / delete **others'** expense | Yes | Yes [DEFAULT, see 5.3] | No |
| Set attendance for self | Yes | Yes | No |
| Set attendance for others | Yes | Yes [DEFAULT] | No |
| Create invite link / QR | Yes | Yes [DEFAULT] | No |
| Change another member's role (Editor or Viewer) | Yes, no approval | No | No |
| Lower my own role (Editor to Viewer) | n/a, the Owner cannot (10.3) | Yes, no approval | n/a |
| Reset balance (6.3) | Yes | No | No |
| Adjust a member's due manually (with reason) | Yes | Yes [DEFAULT] | No |
| Record top-up received, payout, handover | Collector only | Collector only | Collector only |
| Send top-up request notification | Collector only | Collector only | Collector only |
| Tell collector "I have paid" | Yes | Yes | Yes |
| Appoint / remove collectors | Yes | No | No |
| Set default top-up suggestion | Yes | No | No |
| Start a removal request | Yes | Yes | No |
| Vote on a request (removal, space deletion, ownership transfer) | Yes | Yes | Yes |
| Rename space / change settings | Yes, no approval | No | No |
| Transfer ownership | Yes | No | No |
| Request space deletion (10.2) | Yes, then every other member must approve | No | No |
| Leave space voluntarily | Yes (after transferring ownership) | Yes | Yes |

**Rules**
- R-ROLE-1: Every member has exactly one role per space.
- R-ROLE-2: Exactly one Owner. Ownership changes only by explicit transfer (see 10.3).
- R-ROLE-3: Roles and collector rights are enforced on the **server**. Clients hide UI but never rely on it.
- R-ROLE-5 [DECIDED 0.10]: The **Owner** changes any other member's role between Editor and Viewer **without approval**. A member may **lower their own role** (Editor to Viewer) without approval, but never raise it. The **Owner cannot lower their own role**: the only way the Owner role moves is an ownership transfer (10.3). Nobody can set another member to Owner directly.
- R-ROLE-4: Role controls data-entry rights, not cost liability. A Viewer present on a day is still charged for it.

---

## 4. Account and Authentication

- Sign up and password reset verify the email with a one-time code (OTP) sent by email. The OTP is 6 digits and expires after **2 minutes** [DECIDED]. Resend is allowed after 60 seconds, and 5 wrong attempts lock the code. Log in is email + password, with no OTP. Details: `features/auth/spec.md`.
- Sign up / log in via email + password, plus Apple Sign In (required on iOS if any third-party login is offered) and optionally Google. [DEFAULT]
- A user profile holds: display name, avatar, preferred language (Burmese, English, Vietnamese), push token(s).
- A user may belong to multiple spaces and switch between them.
- An invite opened by a logged-out user routes through login/sign-up, then continues the join (deferred deep link).
- Deleting a user account: the user becomes a "former member" in all spaces, history remains, personal data (email, avatar) is erased or anonymised. Blocked while the user has open dues or is owed an advance in any space. [DEFAULT]

---

## 5. Core Domain Rules

### 5.1 Create a space
1. Any logged-in user can create a space.
2. Required: name. Optional: currency (default **MMK**), timezone (default device timezone), optional default top-up suggestion.
3. Creator becomes Space Owner, the first Collector, and the first active member.
4. A user can own multiple spaces. [DEFAULT]
5. Space size limit: 20 members. [DEFAULT]

### 5.2 Expenses

| Field | Rules |
|---|---|
| amount | Positive integer, whole kyat (no decimals stored). |
| payer | The member who handled the money. Defaults to the entry's creator, changeable. |
| funding source | `FUND` (paid from collected money by a collector, default) or `PERSONAL` (the payer used their own money, which becomes an Advance). |
| allocation | `SHARED` (default, split by person-days, see 7.2) or `SPECIFIC` (only chosen participants pay, for special items such as a birthday cake for two). |
| participants | Required only for `SPECIFIC`. Split equally unless custom amounts are given. |
| date | Defaults to today. Backdating allowed inside the edit window (6.4). |
| category | Optional (groceries, gas, rice, eating out, other). |
| note / photo | Optional receipt photo. |

Rules:
- R-EXP-1: `SPECIFIC` needs at least one participant. Custom amounts must sum exactly to the expense amount.
- R-EXP-2: A `FUND` expense must have a collector as payer. Any Editor may record it on the collector's behalf, and the collector is notified and can dispute it.
- R-EXP-3: Members who are absent or have left cannot be charged for `SHARED` costs on those days (7.1). `SPECIFIC` participants must be members present or active on the expense date.
- R-EXP-4: Every create, edit, and delete is written to the audit log (see 11).
- R-EXP-5: The Fund and Advances are **always recomputed from the full ledger in time order**. They are never patched by hand. Editing or deleting an expense is allowed only inside the edit window (6.4).

### 5.3 Editing others' data [DECIDED direction, details DEFAULT]
- Editors may modify any expense or attendance record inside the **edit window** (6.4).
- Every edit by someone other than the original author stores before/after values with the editor's identity and notifies the original author and any member whose share changed.

---

## 6. Calendar, Running Balance and Reset

### 6.1 Calendar [DECIDED 0.9]
There are **no billing cycles, no collection day and no closing**. The ledger is continuous. Time is read in the **calendar of the Space timezone**:
- A **month** (1st to last day) is the unit of the main screen: the daily list, the "this month" figures and each person's cost (7.2).
- Weeks (Monday to Sunday) and years are only used to group History (6.7).

### 6.2 Running balance [DECIDED 0.9]
A top-up is simply money collected to buy things. The app compares **everything collected** with **everything spent** since the last reset (6.3), in the order entries were recorded (R-FUND-1 to 3). If spending is above what was collected, the Space is **over** (red). Money left stays available and carries into the next month. An overage stays red until a top-up covers it. Month and week views only **filter what is shown**, they never reset anything.

### 6.3 Reset balance [DECIDED 0.9]
- **Owner only**, in Space settings, with a confirmation that names the Space and needs its name typed.
- A reset has a `date` (today in the Space timezone), an optional `note` (up to 200 characters), and stores the figures at that moment (the Fund left, or the amount over).
- From the reset `date`, the **Fund, Advances, every member's paid in and shares, and the status start again from zero**. Credits and debts before it are **forgiven** (normally credits stay, 7.3), and the confirmation says so.
- Nothing is deleted. Older entries stay in History and the audit log (11) and become **read-only** (6.4).
- A reset cannot be undone. A mistake is fixed by recording the missing top-ups or expenses afterwards.
- All members are notified and cannot mute it (12).

### 6.4 Edit window [DECIDED 0.9]
- Anyone who may edit (3.3) can add, edit and delete expenses and attendance, and collectors can record top-ups, dated in the **current month or the previous month**, **not before the last reset `date`** and **not after today**. Anything else is rejected `period_locked` (or `date_in_future`) with a prompt to use a date inside the window.
- Older data is read-only but always visible in History.
- Every change recomputes the Fund, Advances and shares from the ledger (R-EXP-5).

### 6.5 Carry-over
The running balance is the carry-over (6.2). Nothing else is needed.

### 6.6 Daily view and filters [DECIDED 0.9]
- The Space screen lists **every day of the current month up to today** with the day's total cost, including days with nothing recorded, so a forgotten day is easy to see. A date picker opens any day.
- A member can **filter by period** (this month, last month, last 7 days, or chosen dates, which may reach older read-only months) and **by who paid** (everyone or one member). The totals follow the filter. A filter only changes what is shown, never balances, shares, the Fund or Advances.
- From any day inside the edit window, an Owner or Editor can **add an expense for that day** in one tap (6.4).

### 6.7 History and reports [DECIDED 0.9]
History shows the cost of the **whole Space** (not one member). Every member can read it (3.3).
- **Filter:** a date range (presets: this month, last month, last 3 months, this year, or chosen dates) and a **Group by**: Weeks (Monday to Sunday), Months or Years, all in the Space timezone. A total for the range sits on top (total cost, total top-ups, expense count). Balance resets inside the range are shown as marked entries with their date and note.
- **Rows:** total cost, total top-ups and expense count for each group.

Rules
- R-HIST-1: Cost is the sum of non-deleted expenses by their **expense date**. Top-ups are summed by their **top-up date**, both in the Space timezone. Deleted expenses are never counted.
- R-HIST-2: A week or month only partly inside the chosen range counts only the days inside it.
- R-HIST-3: Rows are **totals only**, except a **month row opens that month's details**: each member's share, paid in and balance for the month (7.2).
- R-HIST-4: A week that spans two months is one row in Weeks and is split by date in Months, so the groups always add up to the same range total.
- R-HIST-5: Newest first. Currency is the Space currency, whole units (7.9). A range may cover at most 3 years.

---

## 7. Cost Calculation

**Principles [DECIDED]**
1. The **top-up amount is custom each time**. Costs are **cut automatically** from the money collected. There is no fixed budget and no refill.
2. **Actual cost is split by person-days.** Someone absent for a day is not charged for that day.
3. **Leftover money is never refunded.** It stays in the Fund as the member's credit and reduces what they are asked to pay next.
4. **The app tracks, it does not hold money.**

### 7.1 Attendance (person-days)
- Each member has a status per day: `PRESENT` (default) or `ABSENT`. Days are evaluated in the space timezone.
- A member is present from their join date through their leave date (inclusive).
- Marking someone `ABSENT` removes them from tracking for that day: they are not charged for it.
- Members set their own attendance. Editors and the Owner can set it for others (audited and notified).
- Editable inside the edit window (6.4).
- `PD(m)` = number of days member `m` was `PRESENT` in the month. `PD_total` = sum over members.

### 7.2 Allocating the actual cost
Costs of type `SHARED` for the **month** are pooled. Shares are worked out for each calendar month. A member's running balance (7.3) adds up the months since the last reset:

```
X_shared = sum of all SHARED expenses in the month
share_shared(m) = X_shared x PD(m) / PD_total
share(m) = share_shared(m) + that member's part of any SPECIFIC expenses
```

Why person-days over the month total, not by purchase date: groceries are bought in bulk (rice on Monday is eaten all week), so charging by the day the receipt was dated would be wrong.

All amounts are integers. After computing exact fractions, round down each share, then give the remaining units one by one to the members with the largest fractional remainders (ties broken by join date, then member id). Shares therefore **sum exactly to the cost**. If `PD_total = 0` (nobody present any day), split equally among active members.

**Example (your case):** actual cost 100,000, 4 members, D absent on the last day.
- Person-days: A 7, B 7, C 7, D 6, total 27. Cost per person-day is 3,703.7.
- Shares: A 25,926, B 25,926, C 25,926, D 22,222. Sum 100,000. D pays only for the 6 days.

### 7.3 Member balance
```
paid_in(m)  = sum of top-ups recorded for m since the last reset, minus any payouts made to m
share(m)    = shares charged to m since the last reset (and since they joined)
balance(m)  = paid_in(m) - share(m)
```
Positive means a credit (kept in the Fund, not refunded). Negative means they owe.

**Server assertion (invariant):** `sum of balance(all members) = F - AO`, where `F` is the Fund and `AO` the total outstanding Advances.

### 7.4 Fund, spending and Advances

State: `F` (Fund, always `>= 0`) and the list of Advances (each has a lender and an outstanding amount; `AO` is the total).

- **R-FUND-1** An expense with source `FUND` and amount `A`:
  ```
  from_fund = min(A, F)
  shortfall = A - from_fund
  F = F - from_fund
  if shortfall > 0: create Advance(lender = payer, amount = shortfall)
  ```
  This is your "sometimes I spend more than we collected and cover it from my own money".
- **R-FUND-2** An expense with source `PERSONAL` creates an Advance of the full amount for its payer. `F` is unchanged.
- **R-FUND-3** A top-up of amount `x` first repays outstanding Advances (oldest first), and the remainder goes into `F`. The member's `paid_in` increases by the full `x` either way.
- **R-FUND-4** The Fund never goes negative and Advances never go negative. The server rejects any change that would break this.

### 7.5 Cost status (red / green) and the top-up request [DECIDED]

**No fixed budget and no refill.** A collector asks for a **custom** top-up amount each time. Costs are **cut automatically** from the money that was collected. Nothing forces the Fund back to a set level.

**Cost status.** Shown on the home screen for the space and again on each member's own card.

```
available = all top-ups recorded since the last reset
spent     = all costs since the last reset (shared + specific)
over      = outstanding Advances (cost beyond the available money)
```

| State | Condition | UI |
|---|---|---|
| **Over** | `over > 0` | **Red.** Shows total cost and the amount over, for example "Spent 120,000 of 100,000, over by 20,000". |
| **Within** | `over = 0` | **Green.** Shows total cost and what is left, for example "Spent 80,000 of 100,000, 20,000 left". |

- Exactly equal counts as green with 0 left.
- After the collector records top-ups that cover the overage, Advances are repaid first (R-FUND-3), `over` drops to 0, and the status turns **green** automatically.
- A member's own card uses the same rule with their numbers: `share` against `paid in`. Red shows "your cost 31,111 of your 25,000, over by 6,111", green shows what is left of their money.
- Colour is never the only signal. Always show the words ("Over by", "Left") and an icon, for accessibility.

**Top-up request.** The collector sends a request when the status is red, or any time they want to top up.

```
request(m) = overage(m) + extra(m)
overage(m) = max(0, -balance(m))      what m owes for their actual cost (fair by person-days)
extra(m)   = a custom amount chosen by the collector (optional)
```

- The app **pre-fills the overage only**, which is exactly what clears the red state. If nobody is over, nothing is pre-filled.
- The collector can add a custom **extra** to top up for the coming days. It is split equally by default and editable per member (reason required when it differs). [DEFAULT]
- Members with a credit (they paid in more than their cost) have `overage = 0`. Their credit stays in the Fund (no refund).
- The collector, Owner, or Editors can **manually adjust** any member's request with a mandatory reason, audited and notified. This covers "someone was included on some days, others can modify".
- The collector previews the request before sending. All amounts are exact whole kyat.

The member sees this breakdown:

```
Your cost so far       (your share of every month since the reset)
- Paid in so far
= Over by              (0 if you have a credit)
+ Extra top-up chosen by the collector
= Please pay
```

### 7.6 Collecting (tracking only) [DECIDED]

1. The request notification goes to each member with their amount. No payment happens in the app.
2. The collector collects cash **personally** and records it: member, amount, date. Partial payments are allowed.
3. The member is notified that it was recorded and can **dispute** it within 48 hours. The member does not need to confirm. [DEFAULT]
4. Optionally a member taps "I have paid" to inform the collector. It is a notice only and does not change any balance.
5. A collector's **own amount** is recorded like anyone's (money they set aside from their own pocket). If the Fund owes that collector an Advance, the two **net against each other**, so the app shows the net amount.
6. Applying money follows R-FUND-3: Advances are repaid first, the rest enters the Fund.
7. A request is `SETTLED` when every requested amount is received or waived by the Owner with a reason. Reminders go out to anyone still owing.

### 7.7 Worked example 1: over the available money (red, then green)

4 members: A (Owner, collector), B, C, D. Each topped up 25,000, so the money collected is 100,000. Actual cost is **120,000**. D was absent on the last day.

Shares by person-days (7.2): total 27 person-days, A 7, B 7, C 7, D 6. A, B, C are charged 31,111 each and D is charged 26,667 (sum exactly 120,000).

| Step | Fund `F` | Advance | Status |
|---|---:|---:|---|
| Spend 120,000: 100,000 from the Fund, 20,000 from A's own pocket | 0 | A: 20,000 | **Red**: "Spent 120,000 of 100,000, over by 20,000" |

| Member | Share | Paid in | Balance | Overage (pre-filled request) |
|---|---:|---:|---:|---:|
| A | 31,111 | 25,000 | -6,111 | 6,111 |
| B | 31,111 | 25,000 | -6,111 | 6,111 |
| C | 31,111 | 25,000 | -6,111 | 6,111 |
| D | 26,667 | 25,000 | -1,667 | 1,667 |

The overages add up to exactly 20,000. B, C and D hand A cash totalling 13,889. A records their own 6,111 and nets it against the 20,000 Advance, so A receives a net 13,889.
- Ledger: top-ups 20,000 repay the Advance, so `over = 0` and the status turns **green**: "Spent 120,000 of 120,000, 0 left".
- A's wallet: -20,000 earlier, +13,889 now, total -6,111 = A's overage. Fair.

If the collector also asks for a custom extra of 10,000 each, each member pays their overage plus 10,000. After the Advance is repaid, the extra 40,000 stays in the Fund for the coming days.

### 7.8 Worked example 2: within the available money (green)

Same 4 members, each topped up 25,000 (100,000 collected), but the actual cost is only **80,000**, everyone present.
- Each share is 20,000, each balance is +5,000 (credit).
- Status is **green**: "Spent 80,000 of 100,000, 20,000 left".
- No overage, so nothing is pre-filled. Nobody is refunded. The 20,000 stays in the Fund as everyone's credit and is used by later costs. The collector may still send a custom top-up request when the Fund runs low.

### 7.9 Exact amounts, no rounding [DECIDED]

Money has to be exact in the ledger but practical in cash.

- **Ledger:** all amounts are whole kyat, and shares always add up to the exact total (7.2). Example: 100,000 split among 3 people is 33,333.33 each, so the ledger uses 33,334 / 33,333 / 33,333 (total exactly 100,000).
- **Cash:** the app asks for the **exact** amount (33,334 / 33,333 / 33,333). There is no rounding up to 100 or 1,000, and no extra credit created by rounding.
- **Why it still works:** whole-kyat amounts are the smallest unit of MMK, and the largest-remainder rule makes the shares add up to the exact total, so the Fund and balances always reconcile to the kyat.
- **Trade-off:** odd amounts are less convenient with banknotes. A collector can still accept a rounded cash amount in person, and whatever is actually received is recorded exactly. The difference simply shows up as that member's credit or amount owed in the next round.

### 7.10 Joining and leaving [DECIDED: no deposit, no refund]

- **Joining:** no deposit. They are present from their join date and are charged only for days since joining. Their first request is simply their overage, same as everyone.
- **Leaving or removal** (see 9.3): shares are charged through the leave date (inclusive).
  - If `balance < 0`, they owe that amount, and it is recorded as an open due.
  - If `balance > 0`, the credit **stays in the Fund** (no automatic refund). If the household agrees to give it back, a collector records an offline **payout** entry.
  - Any Advance owed to them is still repaid in later rounds.
  - `n` for later rounds excludes them.

### 7.11 Collectors, holdings and handover [DECIDED, details DEFAULT]

- The ledger has **one Fund**. Each recorded top-up and each `FUND` expense is tagged with the **collector** who handled it.
- The app shows a **holdings report**: for each collector, cash they recorded receiving minus cash they spent minus cash they handed over, plus what they received by handover. It helps members see who is holding what.
- A **handover** (collector to collector, amount, date) is a recorded entry that moves holding between collectors. It does not change the Fund.
- A collector's holding can show negative if they spent more than they collected (they are carrying others' cost, which is also what an Advance records). This is informational only.

### 7.12 Top-up requests (any time) [DEFAULT]

- A collector can send a **top-up request** to all or selected members at any time, with an amount and a message. This is a notification only.
- Optional **low-fund alert** to collectors when `F` drops below a percentage of `B` (default 20%).

### 7.13 Cash control (light)

- Everyone sees the Fund, all Advances, and every recorded movement.
- A collector can enter a **cash count** at close. A difference from the ledger Fund is shown to all members as a discrepancy and needs a note. Optional. [DEFAULT]
- Optional **advance cap** (Owner setting): if a shortfall would exceed the cap, the expense is flagged "needs top-up first". [DEFAULT]

---

## 8. Invitations and Joining

1. Owner or Editor generates an **invite link** and a **QR code** [DEFAULT]. Until a domain exists the link is `zaywal://join/<token>` and the QR holds the same text. Details: `features/spaces/spec.md`.
2. Invites expire after 24 hours by default (configurable up to 7 days), optional max-uses, revocable. [DEFAULT]
3. A logged-in user sees the space name and member count with a Join button, and **nobody joins without tapping it**: opening a link or scanning a QR only shows this preview. A logged-out user logs in first. [DECIDED]
4. A new member joins with the **Editor** role [DECIDED].
5. Optional Owner setting "approve new members" (off by default). [DEFAULT]
6. Joining notifies all members.
7. A previously removed user may rejoin with a fresh invite. The old membership stays in history, nothing is merged or lost.
8. Invite tokens are random, unguessable, contain no personal data, and are rate-limited.
9. A new member cannot be added to expenses or attendance dated before their join date.

---

## 9. Leaving and Removing Members

### 9.1 Voluntary leave
- Any member may leave. The leave date is recorded. The Owner must transfer ownership first (10.3).
- The member becomes a **former member** with balances intact (7.10).

### 9.2 Removal by vote [DECIDED, changed 0.10]
The **Owner or an Editor** can start a removal request against any other member except the Owner (the Owner cannot be removed by a request, see 9.4). The Owner removes anyone without a vote (0.11). A Viewer cannot start one but can vote.

**Approval rule**
- **Voters** are every active member except the target. The requester counts as the first approval.
- The removal is approved when approvals are **more than half of the voters** (a strict majority). With 1 voter, that voter's approval suffices. With 2 voters, both must approve.
- **The Owner can block it:** one rejection by the Owner cancels the request (unless the Owner is the target).
- The target cannot vote on their own removal. They are notified and may comment.
- A request expires after **48 hours** [DEFAULT]. It is cancelled early if a majority becomes impossible, and the requester can cancel it.
- Only one active removal request per target at a time.

**On approval**
- Target becomes a former member with `left_at = approval time`, reason `REMOVED`.
- Target loses access to space data immediately but keeps a read-only view of their own final balance until it is cleared. [DEFAULT]
- All members are notified.

### 9.2a Requests screen [DECIDED 0.10]
Settings has a **Requests** list. Every member sees the open requests that need their vote or that they started: removal (9.2), space deletion (10.2) and ownership transfer (10.3). Each shows who asked, the target, what it is about, approvals so far against needed, time left, and the member's own vote. A member votes Approve or Reject, once, and can change an Approve to Reject until it completes. The requester can cancel. Finished requests (approved, rejected, expired, cancelled) stay visible for 30 days. A new open request notifies all voters (12) and cannot be muted.

**Only member [DECIDED 0.10]:** in a space with one active member, nobody else can vote, so no request needs approval and the action completes at once (for example the Owner deleting the space). The other checks still apply (10.2). Removal and ownership transfer need a second member, so they do not apply.

### 9.3 Former member accounting [DECIDED]
- A former member is charged shares through the **leave date, inclusive**, and nothing after.
- Their balance at the leave date is frozen and handled by 7.10 (owes, or credit stays).
- They stay listed in history, labelled "former".
- Open dues remain valid. A collector can record a payment from them later.

### 9.4 Owner leaving or removed [changed 2026-12-14]
- Owner voluntary leave: must transfer ownership first (`owner_must_transfer`).
- The Owner cannot be removed by a request. A removal request that targets the Owner is refused (`403 owner_role_locked`). Ownership moves only through an accepted ownership transfer. This closes a takeover where an Editor removes the Owner in a small Space.
- There is no collector (0.11), so there is no collector handover.
- If no active member remains, the space becomes dormant (10.4).

---

## 10. Space Lifecycle

### 10.1 States
`ACTIVE` > `ARCHIVED` (read-only) > `PENDING_DELETION` (30-day grace) > `DELETED` (purged).

### 10.2 Deletion rule [DECIDED, changed 0.10]
Only the **Space Owner** may request deletion, and **every other active member must approve** it. Deleting needs all of:
1. **Nothing unsettled:** no open dues, no outstanding Advances, and every member's remaining credit has been **paid out or explicitly closed out** by the Owner (recorded, all members notified), so the Fund is 0.
2. **No member activity in the last 15 days.** Activity means any create/edit/delete of an expense, attendance, top-up record, vote, or payout. Merely opening the app does not count. Opening, approving or rejecting this request does not count as activity.
3. **Approval by all other active members** within **7 days**. The Owner confirms in a dialog that names the Space (no typing needed) to start the request. One rejection or expiry cancels it and the Space stays. The Owner may cancel it.

The conditions in 1 and 2 are checked when the request is made and again when the last approval arrives. If either fails then, the request is cancelled with the exact reason. A space with only the Owner needs no approvals.

On the final approval: `PENDING_DELETION` for 30 days (restorable by the Owner), all members notified. After 30 days, data is purged, with an export (CSV/PDF) offered first. [DEFAULT]

**Suggested addition [DEFAULT]:** the Owner can **archive** at any time (read-only, hidden from the active list) without meeting these conditions.

### 10.3 Ownership transfer
The Owner picks an active member who must accept (a request in 9.2a, no one else votes, it expires after 7 days). Roles swap (previous Owner becomes Editor). Collector assignments are independent and unchanged. Audited and notified to all. The Owner can never lower their own role without a transfer (R-ROLE-5).

### 10.4 Dormant spaces
If every member has left, the space auto-archives and is purged after 90 days. [DEFAULT]

### 10.5 Space settings screen [DECIDED 0.8]
One place for everything about the Space itself, visible to every member, with actions shown by role (R-ROLE-3: the server enforces).
- **Info:** name, currency, timezone, member count, my role. Read-only for now.
- **Members:** each active member with display name, role and a Collector mark. **No email or other personal data is shown to other members** (14). A former member shows as "former".
- **Name (Owner):** rename the Space, no approval. 1 to 60 characters, all members notified. Currency and timezone cannot change.
- **Members:** each active member with display name, role and a Collector mark. **No email or other personal data is shown to other members** (14). A former member shows as "former". Tapping a member opens:
  - **Change role (Owner, for others):** Editor or Viewer, no approval (R-ROLE-5). A member can lower **their own** role the same way. The Owner's own row has no role control and explains why.
  - **Remove (Owner, Editor):** starts a removal request (9.2). It does not remove anyone directly. A confirmation names the member and says how many approvals are needed.
- **Invite (Owner, Editor):** create a link or QR (8).
- **Requests (every member):** the list in 9.2a, with a badge for requests waiting on me.
- **Leave (any member):** per 9.1. The Owner must transfer ownership first, so the Owner sees the reason instead of a button that fails.
- **Transfer ownership (Owner):** per 10.3.
- **Reset balance (Owner only):** per 6.3, with the figures that will be cleared shown first, a typed-name confirmation and an optional note.
- **Delete (Owner only):** per 10.2. The screen first asks the server whether deletion is allowed and shows **every blocking reason** in plain words (open dues, outstanding Advances, Fund not zero, activity in the last 15 days). Only when none apply, the Owner taps Delete and confirms in a dialog that names the Space, which **sends a deletion request** that all members approve in Requests. The Space is not deleted until the last approval.
- Later: collector changes, archive (3.2, 10.2).

---

## 11. Audit Trail and History

Every mutating action stores actor, timestamp, entity, action, and before/after values. Visible to all members in an activity feed.

Audited: expenses, attendance, top-ups received, advances and repayments, payouts, handovers, manual due adjustments, role and collector changes, invites, joins/leaves, removal requests and votes, balance reset, ownership transfer, archive/delete/restore.

Rules: append-only (nobody can edit or delete entries, including the Owner). Deleting an expense is a soft delete shown as "deleted by X".

---

## 12. Notifications

Push plus an in-app inbox. Users can mute per space, but **security-relevant events (removal request, ownership/collector change, deletion) cannot be muted**.

| Event | Recipients | Notes |
|---|---|---|
| Expense added | All other active members | Batched: several within 5 minutes from one author become one summary [DEFAULT] |
| Expense or attendance edited by someone else | Original author + affected members | Immediate |
| Member joined / left | All members | |
| Role changed | The member + Owner | |
| Removal requested | All non-target members, target gets a separate notice | Immediate, unmutable |
| Removal approved / rejected / expired | All members | |
| **Balance reset** | All members | Unmutable, shows the date, the figures and the note |
| **Cost status turned red** | All members | Total cost, amount over, and who covered it |
| **Top-up request** | Selected members | Sent by a collector, amount and message (7.12) |
| **Top-up recorded** | The paying member | Can dispute within 48 hours |
| Payment still outstanding | Member, then Owner | Default daily for 3 days |
| Advance created (Fund ran short) | All members | Amount and who covered it. Same event as the red status |
| Low fund alert | Collectors | Optional (7.12) |
| Manual change to someone's due | That member | Immediate, with reason |
| Payout / handover recorded | Affected members and collectors | |
| Cash discrepancy found | All members | Unmutable |
| Ownership or collector changed | All members | Unmutable |
| Space archived / deletion scheduled / restored | All members | Unmutable |

The actor never receives a notification for their own action.

---

## 13. Data Integrity and Concurrency

- **Offline entry** [DECIDED]: clients keep a local cache and may queue entries offline. Each queued entry carries a client-generated UUID `id` that is the idempotency key, so retries never duplicate: the server replays the original result for the same `id` and body from the same user, and answers `409 conflict` otherwise.
- **Local copy is a cache:** the server stays the authority. The cache is per user, wiped on logout and on account switch, and never holds tokens.
- **Never lose a user's entry silently:** a queued entry stays visible as Waiting until the server accepts it. If the server refuses it for a reason a retry cannot fix it shows as Failed with the reason, and the user chooses Retry or Discard. Logging out with unsent entries warns first.
- **Needs the server:** actions whose result is made by the server (invites, joining, balances, reset) are not queued. The app says they need internet.
Details: `features/offline/spec.md`.
- **Concurrent edits:** optimistic concurrency with a version number per record. A stale edit is rejected with the latest data.
- **Time:** store UTC, evaluate days in the **space timezone**.
- **Money:** integers in whole kyat, currency fixed per space. Never floating point.
- **Server authority:** shares, balances, dues and the Fund are computed on the server from the ledger and snapshotted at close. Clients may preview. Server assertions: `F >= 0`, `AO >= 0`, and `sum of balances = F - AO`.

---

## 14. Security and Privacy

- TLS everywhere. Sensitive data encrypted at rest. No secrets in client builds.
- Every request is authorised against role, collector status and membership state (a former member must not retain access).
- Invite tokens are high entropy, expiring, revocable and rate-limited.
- Receipt photos stored privately, served by short-lived signed URLs to space members only.
- Names, attendance and money records are personal data: define retention and a privacy notice before public launch.
- Removal and deletion are abuse-prone. The 2-person vote, 48-hour expiry, audit trail and target notification are the safeguards.
- **Cash custody is a single point of trust.** One or a few people hold the household's money. Mitigations: a visible ledger, recorded receipts for every top-up with a dispute window, a holdings report, optional cash counts and an advance cap. The app does not hold money and must not present balances as bank-grade guarantees.

---

## 15. Review List: Defaults I Added

1. The month is the unit, no billing cycles, no collection day, no closing (6.1).
2. Editors can edit others' expenses and attendance, with audit and notification (5.3).
3. Edit window: current and previous month, never before the last reset (6.4).
4. Invites expire in 24 hours, Owner and Editors can create them (8).
5. Optional "approve new members" setting (8).
6. Viewers can start and vote on removals (3.3).
7. (Replaced 2026-12-14) The Owner cannot be removed by a request (9.4).
8. Removed member keeps read-only access to their own final balance (9.2).
9. 30-day soft delete, plus "archive anytime" (10.2).
10. Account deletion blocked while dues or advances are open (4).
11. Notification batching of rapid expense entries (12).
12. Max 20 members, MMK default, whole-kyat integers (5.1, 13).
13. `SPECIFIC` allocation for special items (5.2).
14. If nobody is present on any day, split equally (7.2).
15. No fixed budget: costs are cut automatically from collected money, and the collector chooses a custom top-up amount each time (7.5).
16. Exact whole-kyat amounts, no rounding up (7.9).
17. Collector records top-ups, member can dispute for 48 hours, no confirmation required (7.6).
18. "I have paid" tap is a notice only (7.6).
19. Collector's own due nets against their Advance (7.6).
20. Holdings report and handover entries for multiple collectors (7.11).
21. Top-up requests at any time and low-fund alert at 20% of `B` (7.12).
22. Optional cash count, advance cap (7.13).
23. A leaving member's credit stays in the Fund, optional offline payout (7.10).
24. Space deletion needs a recorded payout or close-out of remaining credits (10.2).
25. Daily list shows every day, filter by period and payer, quick add per day (6.6).
26. Space settings screen: info, members without emails, invite, leave, delete with every blocking reason (10.5).
27. History: date range filter with Group by weeks, months or years, month rows open details (6.7).
28. Reset balance by the Owner starts the running balance from zero, forgives credits and debts, keeps history (6.3).

## 16. Open Questions

1. (Resolved) No refill: costs are cut from the money collected, red or green status shows the result (7.5).
2. (Resolved) Rounding: exact amounts, no rounding up (7.9).
3. Should the app show an **amber** warning before the money runs out (for example at 90% spent)? Not requested yet.
4. Should per-meal tracking (breakfast, lunch, dinner) exist later? v1 uses whole days.
5. Share the monthly summary as an image or PDF to Viber, Telegram or Zalo?
6. Show payout hints (KBZPay, Wave, MoMo) next to each collector?

---

## 17. Acceptance Scenarios (for QA on all platforms)

1. **Invite and join:** A creates a space, shares a QR. B scans while logged out, signs up, lands as Editor. All members get a join notice.
2. **Person-day split:** 4 members, 7 days, D absent on the last day, shared cost 100,000. Shares are 25,926 / 25,926 / 25,926 / 22,222, summing to exactly 100,000.
3. **Exact amounts:** 100,000 among 3 members gives 33,334 / 33,333 / 33,333 in the ledger, and that exact amount is what is asked. Dues contain no rounding.
4. **Fund shortfall:** `F = 80,000`, a FUND expense of 100,000. `F` becomes 0 and an Advance of 20,000 is created for the payer. `F` is never negative.
5. **Red status:** 100,000 collected, cost 120,000. The app shows red "over by 20,000". Pre-filled overages are 6,111 / 6,111 / 6,111 / 1,667 (worked example 1).
6. **Green status:** 100,000 collected, cost 80,000. The app shows green "20,000 left", no overage is pre-filled, nobody is refunded (worked example 2).
7. **Invariant:** after every operation, `sum of balances = F - AO`, `F >= 0`, `AO >= 0`.
8. **Collector self-netting:** the collector's own due is recorded and nets against their Advance, and the app shows the net.
9. **Top-up with open Advance:** a mid-week top-up repays the Advance first, then enters `F`. The member's `paid_in` grows by the full amount.
10. **Dispute window:** the member gets a "top-up recorded" notice and can dispute within 48 hours. No confirmation is required.
11. **Not-collector denied:** an Editor who is not a collector calls the record-top-up API and gets forbidden.
12. **Collector management:** the Owner adds a second collector, transfers cash by recorded handover, then removes themself as collector. Removal is blocked if the holding is not zero and unhanded.
13. **Edit by another member:** C edits A's expense. A is notified and the audit log shows before/after. `F` and Advances recompute from the full ledger.
14. **Locked period edit:** adding an expense, top-up or attendance dated before last month, before the last reset, or in the future is rejected (`period_locked` or `date_in_future`).
15. **New member:** joins mid-week, no deposit. They are charged only for days since joining, and their request is their overage like everyone else.
16. **Leave mid-week:** shares are charged through the leave date inclusive. A positive balance stays in the Fund as credit. A negative balance becomes an open due. `n` drops for later rounds.
17. **Removal vote, 4 members:** A requests removal of D (A counts as approval 1), B approves, D is removed immediately. D is excluded from later person-days but is still charged through the leave date. The target cannot vote.
18. **Removal expiry:** no second approval within 48 hours, the request expires and everyone is told.
19. **Top-up request:** a collector sends a request to 3 members with an amount. Only they are notified, and no balance changes.
20. **Delete blocked:** Owner tries to delete with open dues, an Advance, a non-zero Fund, or activity in the last 15 days. It is blocked with the exact reason. After close-out and 15 quiet days, deletion enters the 30-day grace period.
21. **Delete by non-owner:** an Editor calls the delete API directly and gets forbidden.
22. **Offline duplicate:** the same queued entry retried twice creates one record.
23. **Former member access:** a removed member cannot read new data via the API.
24. **Daily list and filter:** the current month lists every day up to today with its total, empty days show 0. Filtering by payer B shows only B's expenses and totals, and the status card and balances do not change.
25. **Settings, delete blocked:** the Owner opens Delete with an open Advance and activity today. The screen lists both reasons, the delete button stays off, and nothing is deleted. A non-Owner sees no Delete. The Owner sees no Leave button, only the reason to transfer ownership first.
26. **History totals:** with range 1 Nov to 14 Dec grouped by Months, the two month totals add up to the range total, and grouped by Weeks the week rows add up to the same total. A week spanning two months is one Weeks row and split by date in Months (R-HIST-4). Deleting an expense lowers its rows at once.
27. **Running balance:** top-ups 100,000 and spending 120,000 in November, then 30,000 of spending in December with no new top-up. The status is red "Over by 50,000" in December, the same overage carried, and December alone shows 30,000 spent.
28. **Reset:** the Owner resets with 20,000 left. The balance, paid in and shares start at zero, the 20,000 credit is forgiven (the confirmation said so), History still shows every earlier entry, and editing an entry dated before the reset is rejected `period_locked`.
29. **Role changes:** the Owner sets Aye from Editor to Viewer with no approval and Aye loses the add button. Aye cannot raise themself back. A Viewer cannot change anyone's role. An Editor lowers their own role to Viewer. The Owner's own row shows no role control.
30. **Removal by majority:** 5 members, A (Editor) requests removal of D. Voters are A, B, C, E (4). A counts as 1. B approves (2, not more than half of 4). C approves (3 is more than 2), D is removed. Had the Owner rejected, the request would be cancelled.
31. **Delete needs everyone:** with the delete checks clear, the Owner types the name and sends the request. 3 other members each get it in Requests. Two approve and one rejects: the Space stays and the request shows rejected. Repeating with all three approving moves the Space to deletion pending. An expired request leaves the Space untouched.
32. **Requests list:** a member with a waiting request sees a badge, opens Requests, sees who asked, approvals against needed and the time left, approves once, and sees their vote. The target of a removal sees the request but has no vote buttons.
33. **Rename and transfer:** the Owner renames the Space and all members see the new name. The Owner sends an ownership transfer to Aye. Aye accepts, Aye is Owner, the old Owner is an Editor and can now lower their own role.

---

## Change log

- **0.10:** Settings: rename (Owner), change another member's role (Owner, no approval), lower own role (any member, no approval), Owner cannot lower own role (R-ROLE-5). Removal by vote is now strict majority of voters with Owner block, started by Owner or Editor (9.2). Space deletion needs every other member's approval within 7 days (10.2). New Requests list (9.2a). Ownership transfer is a request the target accepts. Scenarios 29 to 33.
- **0.9:** Removed billing cycles, collection day and closing (section 6 rewritten). Running balance since the last reset (6.2), Owner-only Reset balance (6.3), edit window of the current and previous month (6.4), calendar months for the main screen, History filtered by a date range with Group by weeks, months or years (6.7). Per-person shares are worked out per calendar month (7.2). Scenarios 14, 24, 26 changed and 27, 28 added.
- **0.8:** Daily view and filters (6.6), History and reports by cycle, month and year (6.7, R-HIST-1 to 5), Space settings screen (10.5), scenarios 24 to 26.
- **0.7:** Offline-first rules in section 13 (cache, queued entries, id as idempotency key, failed entries, logout warning). Currencies for Spaces are MMK and USD only.
- **0.6:** Invite link form `zaywal://join/<token>` and preview-before-join rule in section 8.
- **0.5:** Email OTP (2-minute expiry) verifies the email at sign up and password reset. Login stays email + password.
- **0.4:** Removed the fixed weekly budget and refill. The collector chooses a custom top-up amount each time, costs are cut automatically from it, the UI shows red with the over amount or green with the amount left, and the pre-filled request is each member's own overage.
- **0.3:** Budget was an estimate and actual cost was split by person-days. Leftovers stay in the Fund (no refunds, no deposits). Tracking-only model, multiple collectors, exact whole-kyat amounts.
- **0.2:** Added Fund, Advances and weekly collection.
- **0.1:** Initial spec.
