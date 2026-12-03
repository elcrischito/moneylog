# Final independent acceptance test (UAT) — MoneyLog

| | |
|---|---|
| Issue | #79 |
| Tester | Yohann Moscato (team EN-002), independent user |
| Version under test | the commit shown by `/api/health` on the deployed app |
| Guided page | https://claude.ai/artifact/QVfqcRZdKfy2kPu5sJZqth (writes the result comment for #79) |
| Written | 3 Dec 2026, before the test |

Reuses the Lab 6 cases where relevant (UAT-F1 = Lab 6 UAT-01 journey; UAT-F6 = Lab 6 UAT-03 access) and adds the Sprint 2–3 journeys and the approved change CR-01. Accounts: alice, bob, admin (passwords sent privately). Synthetic data only; descriptions start with `FINAL`.

## Part 1 · User Alice (sign in as alice@moneylog.test)

### UAT-F1 — Sprint 1 journey still works (re-test of Lab 6 UAT-01)

*Requirements:* F-05, F-03, F-07, F-08 · persistence

1. Open Dashboard and note the Credit card debt amount (call it D).
2. New transaction → Make a payment. Paid from KTC Credit Card, Total `1500`, Description `FINAL dinner`. Line 1 Dining `900`, + Add line, Line 2 Groceries `600`. Save transaction.
3. Open Dashboard and press F5.

**Expected:** "Transaction saved." and the row in History. After F5 the Credit card debt is D + 1,500.00.

### UAT-F2 — A wallet cannot go below zero (approved change CR-01)

*Requirements:* BR-15 v2 · rule rejection and boundary

1. New transaction → Receive money. Received into Wallet, Total `100`, Description `FINAL cash`, Line 1 Salary `100`. Save. Note the Wallet balance on Dashboard (call it W).
2. Make a payment from Wallet of W + 0.01 (for example W = 100.00 → `100.01`), Line 1 Dining with the same amount. Save.
3. Change the total and the line to exactly W. Save.

**Expected:** Step 2 is refused with a red message "… available; this would leave -0.01. A wallet cannot go below 0.00." Nothing is saved. Step 3 is saved and the Wallet shows ฿0.00.

### UAT-F3 — Manage accounts

*Requirements:* F-09 (AC-09-1, AC-09-3, AC-09-5)

1. Accounts → Add account: Name `FINAL Kasikorn`, Type Cash and bank, Subtype Bank. Add account.
2. Add again with Name `final kasikorn` (lower case), same type.
3. Click Deactivate FINAL Kasikorn. Then open New transaction and look at Paid from.

**Expected:** Step 1: the account is listed at ฿0.00. Step 2: "You already have an account with this name." Step 3: it moves to Inactive accounts and is not offered in Paid from.

### UAT-F4 — Find, favorite, edit, duplicate and delete

*Requirements:* F-12, F-14, F-11, F-15

1. History → Text `FINAL dinner` → Apply. Click the star ☆ of that row, tick Favorites only, Apply.
2. On that row click Edit: Total `1200`, Line 1 `700`, Line 2 `500`. Save.
3. Click Duplicate on it, then Save transaction. Then Delete the new copy and confirm.

**Expected:** Step 1: only that row, star ★ filled. Step 2: "Transaction updated." and ฿1,200.00. Step 3: "Duplicated from …" banner, the copy is saved with today's date, then "Transaction deleted." and the copy is gone; the original stays.

### UAT-F5 — Loans, spending and reports

*Requirements:* F-10, F-13, F-16

1. Open Loans.
2. Open Spending (this month).
3. Open Reports.

**Expected:** Loans: KTC Credit Card is listed with its amount owed and a status (Open / Settled / Overpaid). Spending: Dining and Groceries appear with amounts and % shares. Reports: one row per month, the current month marked "(to today)", with income, expense, net and net position.

## Part 2 · Access (sign out first)

### UAT-F6 — Other user's data and the Administrator are blocked

*Requirements:* BR-01, BR-02 · backend access

1. Still as Alice, open the Edit page of `FINAL dinner` and copy its address from the address bar. Sign out.
2. Signed out, open `/api/accounts` after the app address.
3. Sign in as bob@moneylog.test and paste Alice's Edit address. Sign out.
4. Sign in as admin@moneylog.test. Look at the menu, then type `/transactions` after the app address.

**Expected:** Step 2: {"error":{"code":"UNAUTHENTICATED",…"You must be signed in.\

### UAT-F7 — Create a user and change a password

*Requirements:* F-17 · admin only, password rule

1. Still as admin, Create user: Full name `FINAL Tester`, an e-mail like `final.tester1@moneylog.test`, initial password `short`. Then a password of your choice with 10+ characters, letters and a digit.
2. Sign out and sign in as this new user. Open Accounts.
3. Open Password: current password `wrongpass99`, a new password twice. Click Change password.

**Expected:** Step 1: "short" is refused (10 to 72 characters…), then "User … created." Step 2: 11 starter accounts at ฿0.00. Step 3: "The current password is not correct."

## Result record

The tester posts the table in Issue #79: ID, PASS / FAIL / N/A, actual result, severity if FAIL, decision. Each FAIL becomes a defect Issue (severity, affected behaviour); after a fix the affected case is re-tested on the new version and recorded in #79.
