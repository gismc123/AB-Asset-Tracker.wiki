# Loan Types and Screens

**Loans** sits in Actual's sidebar under the regular items, with each loan
listed beneath it the way Actual lists accounts: equity is the headline
number, and what you owe is underneath. Click a loan to open it.

<img src="https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/sidebar.png" alt="The Loans list in Actual's sidebar" width="240" />
<img src="https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/sidebar-dark.png" alt="The same list in the dark theme" width="240" />

## The four loan types

Every loan is one of four types. **The type only decides which parts are
switched on; the math underneath is the same amortizing loan.**

| Type | API value | Optional parts | Equity is measured against | Its value screen | Term entered in |
|---|---|---|---|---|---|
| **Mortgage** | `mortgage` | PMI, escrow (both on by default, each can be turned off) | The home | **Equity** | Years |
| **Auto loan** | `auto` | none | The vehicle, with an optional depreciation curve | **Vehicle** | Months |
| **Personal loan** | `personal` | none | Nothing by default; you can add an asset | **Totals** (or **Asset**) | Months |
| **Student loan** | `student` | none | Nothing by default; you can add an asset | **Totals** (or **Asset**) | Months (default 120) |

Rules that follow from the type:

- **PMI and escrow are mortgage-only.** Other types can't turn them on, and
  Reconcile never offers *Escrow changed* or *PMI changed* for them.
- **Any other fixed-rate loan with monthly payments** (boat, RV,
  equipment) works as a *personal loan*. Add an asset if it bought
  something with a resale value.
- **Interest defaults to monthly** for every type. Pick daily simple
  interest under Setup if your agreement says so (see
  [Interest Methods](Interest-Methods)).

## The screens

| Screen | What you see |
|---|---|
| **Overview** | Payment number (e.g. *4 of 360*), balance, percent paid, equity, a balance chart with the [effective rate](Fees-and-Effective-Rate#effective-rate), and either the [PMI countdown](PMI) (mortgages with PMI) or a payoff card: payments left, payoff today, total interest and fees. With a [cross-check](Cross-Check-with-Actual) set up, whether the balance matches your Actual account. |
| **Equity / Vehicle / Asset / Totals** | The asset's value, what you owe, equity and loan-to-value; how the equity was built; equity over time and milestones; the asset's value history; and a table of principal, interest, fees, PMI and escrow for this month, this quarter, the year, the loan so far and the life of the loan. A loan without an asset shows just the table and a button to add one. See [Equity and Assets](Equity-and-Assets). |
| **Escrow** | Mortgages with escrow only. Escrow from each payment, the bills paid from it, a running balance, totals by year, and the yearly cushion. See [Escrow](Escrow). |
| **Reconcile** | One month at a time: match the bank transaction, answer why an amount is off, add [extra payments](Extra-Payments), or [skip](Skipping-a-Payment) the month. See [Monthly Reconciliation](Monthly-Reconciliation). |
| **Schedule** | Every payment: due date, principal, interest, extra principal, PMI, escrow and fees where the loan has them, total, balance, and status. Extras show under their month, and months from [your lender's table](Importing-a-Lender-Table) have a *bank table* badge. Click any row to reconcile it. |
| **What if** | Try a higher monthly payment or a lump sum without saving anything. See [What If](What-If). |
| **Details** | Reference details that fit the loan type: servicer, account number, lender, insurance; for a mortgage the property, tax parcel and PMI certificate; for a vehicle the VIN and plate. Plus notes and custom fields. |
| **Setup** | The loan terms you enter once, with a live preview, plus rename, archive and delete. |
| **Backup** | At the end of the tabs. Download or restore everything. See [Backup and Restore](Backup-and-Restore). |

## Schedule statuses

| Status | Meaning |
|---|---|
| *scheduled* | Not reconciled yet. Amounts are the tracker's calculation. |
| *flagged* | Matched to a bank transaction whose amount differs from the schedule, waiting for you to say why. |
| *paid* | Reconciled. Its real amounts are **locked**. |
| *skipped* | You recorded a skip approved by your lender. Counts as done once its due date passes. |
| *before tracking* | Before the starting point of a [loan already under way](Loans-Already-Under-Way). Counts as made, with nothing to reconcile. |

## Details screen privacy

What you enter under **Details** is stored only in the add-on's database.
It's never sent to Actual and never included in the
[summary endpoint](Summary-Endpoint). Account, policy, VIN and certificate
numbers stay masked until you click into them.

<details>
<summary>Details for a mortgage and for a car loan</summary>

![A mortgage's Details screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/details-mortgage.png)

![A car loan's Details screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/details-vehicle.png)

</details>

## Theme and privacy mode

The screens follow Actual's light and dark theme and **privacy mode**:
with privacy mode on (the eye icon in Actual's top bar), every dollar
amount on the loan screens and in the sidebar list turns into Actual's
privacy squiggle until you hover over it.

![The Overview with privacy mode on](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/privacy.png)

## Archive and delete

Paid off, sold or refinanced? Under **Setup**, in the *This loan* card:

- **Archive** hides the loan from the picker, the sidebar and the summary
  while keeping its history. You can unarchive it any time.
- **Delete** removes it and everything recorded for it, including its
  asset. You type its name to confirm. It can't be undone.

![The This loan card under Setup](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/loan-settings.png)
