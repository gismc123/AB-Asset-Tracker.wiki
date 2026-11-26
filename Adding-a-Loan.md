# Adding a Loan

Open **Loans** and click **+ Add loan** (with no loans yet, the welcome
screen starts there). Pick the type:

![The Add a loan screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/add-loan-type.png)

Then fill in only what that type needs. Have the loan's paperwork (the
note or contract) or a recent statement at hand.

![Adding a car loan](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/add-loan.png)

## Fields every loan has

| Field | Notes |
|---|---|
| Nickname | How it shows in the picker and the sidebar. |
| Original loan amount | The amount borrowed. |
| Interest rate | The **note rate** as an annual percent, e.g. `6.5`. **Not the APR**, which includes fees. |
| Term | Years for a mortgage; number of monthly payments for other loans. |
| Loan open date | Closing or contract date. **Must be on or before the first payment.** |
| First payment date | From the note or the first statement. |
| Payment due day | Day of the month. 29 to 31 move to the last day of short months. |
| Monthly payment (P&I) | Left blank, it's calculated with the standard formula. If your statement differs by a cent, type the statement's exact amount here. |
| Interest | Monthly (most mortgages) or daily simple interest (many car, personal and student loans). See [Interest Methods](Interest-Methods). |
| Standing extra principal | Added to every payment, 0 if none. |
| Already paying on this loan? | For a loan you've been paying on for a while. See [Loans Already Under Way](Loans-Already-Under-Way). |

## What the loan paid for (the asset)

| Field | Notes |
|---|---|
| Name | e.g. *Home*, *2024 hatchback*. |
| Purchase price | Equity starts from this until you enter a newer value. |
| Value over time | *Only the values I enter*, or a projected yearly drop or rise (an estimate, used for the chart). Vehicles are offered 15% a year as a starting point. |

Personal and student loans start without an asset. Add one later from
their **Totals** screen.

## Mortgage only

| Field | Notes |
|---|---|
| PMI on/off, monthly PMI, PMI start date | A blank start date means PMI starts with the first payment. |
| Original home value (for PMI) | Starts as the purchase price. Lenders usually use the **lower of the purchase price and the appraisal**, so check yours and change it under Setup if needed. It moves every PMI date. |
| When to drop PMI | See [PMI](PMI). |
| Escrow on/off, monthly escrow | Taxes and insurance collected with the payment. |

<details>
<summary>The Setup screen of a mortgage</summary>

![A mortgage's Setup screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/setup-mortgage.png)

</details>

## Optional, any loan: fees and payoff quote

Under **Fees and payoff quote**: down payment, one-off fees, a yearly fee
and a payoff quote. Each is explained in
[Fees and Effective Rate](Fees-and-Effective-Rate).

## After saving

1. Open **Reconcile** and pick the **Actual category** this loan's payments
   are booked to. New loans have no category until you pick one, on
   purpose: guessing could match the wrong payments.
2. Optional: link a **cross-check** account under Setup
   ([Cross-Check with Actual](Cross-Check-with-Actual)).
3. Optional: read the asset's value from an Actual account
   ([Equity and Assets](Equity-and-Assets#value-from-an-actual-account)).

## Example: a 30-year mortgage

| Field | Value |
|---|---|
| Nickname | Mortgage |
| Original loan amount | 320,000 |
| Interest rate | 6.5 |
| Term | 30 years |
| Loan open date | 2025-02-14 |
| First payment date | 2025-04-01 |
| Payment due day | 1 |
| Monthly payment (P&I) | blank (calculated: **$2,022.62**) |
| Interest | Monthly |
| Asset | Home, purchase price 355,000 |
| PMI | on, $148.00 a month, *Automatic at 78% (recommended)* |
| Escrow | on, $412.50 a month |

The total monthly payment is $2,022.62 + $148.00 + $412.50 = **$2,583.12**.

## Example: a car loan with daily interest

| Field | Value |
|---|---|
| Nickname | Hatchback |
| Original loan amount | 30,000 |
| Interest rate | 6.9 |
| Term | 60 payments |
| Loan open date | 2025-03-10 |
| First payment date | 2025-04-10 |
| Payment due day | 10 |
| Monthly payment | blank (calculated: **$592.62**) |
| Interest | Daily simple interest |
| Asset | Sample hatchback, 36,000, projected drop 15% a year |
| Down payment | 6,000 |
| One-off fee | Processing fee, $299, paid at opening |

The same loan as an API body is in the repository's
[`examples/sample-car-loan.json`](https://github.com/gismc123/AB-Asset-Tracker/blob/main/examples/sample-car-loan.json).

## Tips

- **The final payment** absorbs the few cents of rounding left at the end
  of the term, the way lenders do it, so it can differ slightly.
- **Statement payment a cent off?** Type the statement's exact P&I into
  *Monthly payment (P&I)*.
- **Not sure about daily vs. monthly?** Start with monthly. If your
  statements' interest changes when you pay early or late, switch to daily.
