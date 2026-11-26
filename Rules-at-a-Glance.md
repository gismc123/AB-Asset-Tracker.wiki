# Rules at a Glance

Every rule the tracker follows, in one place. Each links to the page that
explains it.

## Ground rules

| Rule | What it means for you |
|---|---|
| **Read-only toward Actual** | The tracker never creates, changes or deletes anything in your budget. It reads categories, transactions and (only for accounts you link) account balances. Payment splits in Actual stay yours to enter. |
| **Actual is never modified** | Actual runs from its stock image. The proxy only adds one script tag to its pages. |
| **Money is exact** | Everything is stored in whole cents, so the schedule matches your statement to the penny. |
| **Nothing leaves your network** | The tracker talks only to your own Actual server. No analytics, no outside connections. |
| **Your Actual login is the only login** | Every API request is checked against your Actual server. Anyone who can log in to Actual sees every loan. |
| **One budget per install** | One Sync ID. A second budget needs a second install in another folder, with another `PROXY_PORT`. |

## Schedule

| Rule | Page |
|---|---|
| The schedule generates itself from the setup and rolls forward month by month. | [Adding a Loan](Adding-a-Loan) |
| Monthly payments only; fixed rates only. | [Known Limitations](Known-Limitations) |
| P&I comes from the standard formula unless you type the statement's amount. | [Adding a Loan](Adding-a-Loan) |
| A due day of 29 to 31 moves to the last day of short months. | [Adding a Loan](Adding-a-Loan) |
| The loan open date must be on or before the first payment. | [Adding a Loan](Adding-a-Loan) |
| The final payment absorbs leftover rounding. | [Adding a Loan](Adding-a-Loan#tips) |
| Monthly interest = balance × rate ÷ 12. Daily = balance × rate ÷ 365 × days. | [Interest Methods](Interest-Methods) |
| Daily interest uses the date your bank paid, once matched. | [Interest Methods](Interest-Methods#daily-simple-interest) |
| Daily interest uses 365 days, in leap years too. | [Interest Methods](Interest-Methods) |

## Reconciling

| Rule | Page |
|---|---|
| Candidates come from the loan's one category, 25 days before to 20 days after the due date (60 either side when widened). | [Monthly Reconciliation](Monthly-Reconciliation) |
| Deposits into the loan's own account are listed too, after payments. | [Monthly Reconciliation](Monthly-Reconciliation) |
| One bank transaction per regular payment; a transaction can be used once per loan. | [Monthly Reconciliation](Monthly-Reconciliation#rules) |
| A rounding offset or penny offset is at most $1.00. | [Monthly Reconciliation](Monthly-Reconciliation#penny-offset) |
| Escrow and PMI answers exist only for mortgages that have them. | [Monthly Reconciliation](Monthly-Reconciliation) |
| Reconciled months are locked; later months recalculate from them. | [Monthly Reconciliation](Monthly-Reconciliation#rules) |
| Undo removes the match **and** any schedule change it made. | [Monthly Reconciliation](Monthly-Reconciliation) |
| Locks never change silently; you choose to recalculate, all or nothing, with no undo. | [Recalculating Reconciled Months](Recalculating-Reconciled-Months) |

## Extra payments

| Rule | Page |
|---|---|
| Each extra applies on its own date. | [Extra Payments](Extra-Payments#rules) |
| Monthly loan: after the payment due on or before its date. Daily loan: interest stops that day. | [Extra Payments](Extra-Payments#rules) |
| Extras never change a locked month; they sit on top. | [Extra Payments](Extra-Payments#rules) |
| Extras that would overpay, or that predate a loan's starting point, are refused. | [Extra Payments](Extra-Payments#rules) |
| A skipped month takes no extras; they carry to the next payment made. | [Extra Payments](Extra-Payments#rules) |
| What if saves nothing unless you click **Keep it**; a lump sum is never saved. | [What If](What-If) |

## Skips

| Rule | Page |
|---|---|
| Three kinds: caught up later, interest added, deferred to payoff. | [Skipping a Payment](Skipping-a-Payment) |
| On a daily loan, *interest added* doesn't add it to the balance; the next payment pays it first. | [Skipping a Payment](Skipping-a-Payment#daily-interest-and-skips-example) |
| A skipped month counts as done once its due date passes. | [Skipping a Payment](Skipping-a-Payment#rules) |
| Past-due and deferred amounts count as owed in equity. | [Equity and Assets](Equity-and-Assets) |
| Without a catch-up plan, past-due waits for the final payment. | [Skipping a Payment](Skipping-a-Payment#catching-up) |

## Fees

| Rule | Page |
|---|---|
| One-off fees and the down payment never change the balance, except a fee *added to the balance*. | [Fees and Effective Rate](Fees-and-Effective-Rate) |
| A fee added to the balance needs a date after opening, keeps the payment, and lengthens the loan. | [Fees and Effective Rate](Fees-and-Effective-Rate#one-off-fees) |
| One yearly fee per loan, with payments 1, 13, 25 and so on. | [Fees and Effective Rate](Fees-and-Effective-Rate#yearly-fee) |
| The effective rate leaves out PMI, escrow and extra principal and is always an estimate. | [Fees and Effective Rate](Fees-and-Effective-Rate#effective-rate) |

## Mortgages

| Rule | Page |
|---|---|
| PMI: request at 80%, automatic at 78% of the original schedule, ends at the midpoint (conventional U.S. loans). | [PMI](PMI) |
| *Keep PMI until I record it removed* ignores all three. | [PMI](PMI) |
| A PMI removal must start after the last reconciled month. | [PMI](PMI#recording-that-pmi-came-off) |
| Escrow collections are automatic; bills are entered by hand. | [Escrow](Escrow) |
| Cushion = monthly escrow × 12 − bills in the last 12 months. | [Escrow](Escrow#yearly-cushion) |

## Equity

| Rule | Page |
|---|---|
| Equity = latest value − (balance + deferred + past due). | [Equity and Assets](Equity-and-Assets) |
| Headline equity never uses a projection. | [Equity and Assets](Equity-and-Assets#projected-value) |
| A linked Actual account's value falls back to entered values when unreadable or negative. | [Equity and Assets](Equity-and-Assets#value-from-an-actual-account) |
| One asset per loan, one loan per asset. | [Equity and Assets](Equity-and-Assets#rules) |
| Cross-check compares principal, without the sign. | [Cross-Check with Actual](Cross-Check-with-Actual) |

## Data

| Rule | Page |
|---|---|
| A copy of the database is saved before any layout change and before any restore. | [Updating and Uninstalling](Updating-and-Uninstalling), [Backup and Restore](Backup-and-Restore) |
| Restore replaces everything; it never merges. Loan ids are kept. | [Backup and Restore](Backup-and-Restore) |
| Backups don't include your Actual budget or `.env`. | [Backup and Restore](Backup-and-Restore) |
| Details are never sent to Actual or included in the summary. | [Loan Types and Screens](Loan-Types-and-Screens#details-screen-privacy) |
| The summary endpoint is off until `SUMMARY_TOKEN` is set, and its token opens nothing else. | [Summary Endpoint](Summary-Endpoint) |

## Rules for contributors

See [Contributing and Development](Contributing-and-Development#ground-rules):
read-only toward Actual, integer cents, a pure engine with tests, made-up
numbers only, migrations for every database change, and the summary
endpoint as a public contract.
