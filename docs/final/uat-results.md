# Final independent acceptance test — results

| | |
|---|---|
| Issue | #79 (result comment by GitHub user `Maxboox`, 2026-12-11 17:48 UTC = 12 Dec 2026 00:48 Bangkok) |
| Testers | **Maxime Darwiche & Ramy Fahs** (team *Paris*, CPE 334) — independent: they did not build MoneyLog |
| Tester change | the Lab 6 partner (Yohann Moscato, EN-002) could not test before the deadline (recorded on #79) |
| Version under test | `e21b79cedfcd39395e39b0590aa6e079eb6c99ea` (deployed, read by the testers from `/api/health`) |
| Cases | `docs/final/uat-final.md` (UAT-F1 … UAT-F7), written 3 Dec 2026 before the test |
| Decision | **ACCEPTED** |

| ID | Result | Actual result (testers' words) |
|---|---|---|
| UAT-F1 | PASS | Saved, debt D=0 + 1500 = 1500.00 |
| UAT-F2 | PASS | Refused with red message for 100.01; saved for 100, Wallet=0.00 |
| UAT-F3 | PASS | Account at 0.00, duplicate refused, deactivated and hidden from Paid from |
| UAT-F4 | PASS | Filtered, starred, updated to 1200, duplicated, deleted (original kept) |
| UAT-F5 | PASS | Loans list KTC, Spending shows Dining & Groceries, Reports mark current month |
| UAT-F6 | PASS | API unauth, Bob "not found", Admin restricted to Users/Password |
| UAT-F7 | PASS | Short pwd refused, user created, 11 accounts at 0.00, wrong current pwd refused |

No FAIL, so no defect was opened and no re-test was needed after this run. Earlier independent results: Lab 6 (EN-002, Yohann Moscato) — 45/45 ACCEPTED on `81d4c6d` after the #47 fix and re-test.

The final release that follows only adds this document and the final UAT cases to `main`; application code is identical to the tested version (see the final delivery report).
