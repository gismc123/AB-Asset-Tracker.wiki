# Fees and Effective Rate

Fees are optional, on any loan type, under **Setup → Fees and payoff
quote**.

![The Extras, fees and payoff card](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/setup-fees.png)

## Down payment

Shown with how your equity was built, and counted in the cost of the
loan. It never changes the balance.

## One-off fees

Processing, origination, credit insurance, a late charge: anything charged
once. For each, say **how it was charged**:

| How it was charged | Effect on the payment | Effect on the balance | Where it shows |
|---|---|---|---|
| **Paid at opening** | none | none | Totals and the effective rate |
| **In the amount borrowed** (financed) | none | none (already in the original amount) | Totals and the effective rate |
| **Paid separately on** a date | none | none | The Schedule month it falls in, starred, and the totals |
| **Added to the balance on** a date | none (the payment stays the same) | Raises what you owe from that date; interest accrues on it and the loan runs a little longer | The Schedule month it falls in, starred, and the totals |

Rules:

- **A fee added to the balance needs a date after the loan was opened.**
  One added at opening is part of the amount borrowed: use *in the amount
  borrowed* instead.
- **Dated fees use the same placement as extra payments.** On a monthly
  loan they apply after the payment due on or before their date; on a daily
  loan the interest period is split at the date.
- **Lenders that re-amortize** after adding a fee (raising the payment
  instead of lengthening the loan) can be matched with the P&I override.

## Yearly fee

One per loan: a **percent of the original amount or of the remaining
balance**, charged with the **first payment of each loan year** (payments
1, 13, 25 and so on). Either:

- **In the monthly payment**: the bank amount includes it, so the payment
  you reconcile that month is higher.
- **Charged separately**: shown on the Schedule, starred, but the payment
  you reconcile leaves it out.

Rules:

- A yearly fee **in the payment** that falls on a skipped month moves to
  the next payment made.
- A yearly fee **charged separately** stays on payments 1, 13, 25 even when
  that month is skipped or reconciled.
- Reconciled months keep whatever they were locked with.
- It follows the **loan year**, not the calendar year.

### Example

A $12,000 personal loan with a yearly fee of **0.5% of the balance**,
charged separately. With payment 13, the balance is $8,240.00, so the fee
is $41.20. It shows starred in the Fee column of payment 13; the payment
you reconcile is still the regular amount.

<details>
<summary>Schedule with fees</summary>

![A personal loan's schedule with a Fee column](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/schedule-personal.png)

</details>

A star marks a fee that **isn't part of that month's payment** (charged
separately or added to the balance); hover over it for the details.

## Payoff quote

An amount from your lender and its good-through date. Used for *payoff
today* instead of the estimate until it expires.

## Effective rate

Under the balance chart on the Overview, next to the note rate, is the
loan's **effective yearly rate with its fees**, labeled an estimate.

It's the rate, compounded monthly, at which **what you received** equals
**what you pay back on the original schedule**:

- **Received** = the amount borrowed, minus fees paid at opening and fees
  financed into it.
- **Paid back** = principal and interest, yearly fees and later one-off
  fees. A fee added to the balance counts through the extra payments it
  causes.
- **Left out**: PMI, escrow (insurance and taxes), extra principal (a
  choice) and skips (events).

It's the effective annual rate (EAR), not a regulatory APR. *How is this
worked out?* lists what went into it.

![The effective rate and its explanation](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/effective-rate.png)

### Example

The sample car loan from the screenshots: $30,000 at 6.9% for 60 months,
daily interest, with a $299 processing fee and a $25 late charge among its
fees. The Overview reads
*Rate 6.90%, effective about 7.62% a year, estimate*.
