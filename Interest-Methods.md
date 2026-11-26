# Interest Methods

Each loan uses one of two methods, chosen under **Setup**. The default is
monthly for every loan type.

## Monthly (the default)

How most mortgages are serviced. Each month's interest is:

```
interest = balance × yearly rate ÷ 12
```

rounded to the cent. The day you pay doesn't matter, as long as the
payment is on time.

### Example

$320,000 at 6.5%, P&I payment $2,022.62:

| Payment | Interest | Principal | Balance after |
|---|---|---|---|
| 1 | 320,000.00 × 0.065 ÷ 12 = **1,733.33** | 2,022.62 − 1,733.33 = **289.29** | 319,710.71 |
| 2 | 319,710.71 × 0.065 ÷ 12 = **1,731.77** | **290.85** | 319,419.86 |
| 3 | **1,730.19** | **292.43** | 319,127.43 |

## Daily simple interest

Common for car, personal and student loans. Each payment's interest is:

```
interest = balance × yearly rate ÷ 365 × days since the previous payment
```

From the loan open date for the first payment.

Rules:

- **Once a payment is matched to a bank transaction, the date your bank
  paid it is used** (paid or flagged months). Paying a few days early means
  less interest and more principal that month; paying late, the opposite.
- **Extra principal sent with a payment** lowers the balance from that day.
- **An [extra payment](Extra-Payments) of its own** lowers it from the day
  it was paid: a $2,000 extra on the 10th cuts interest on $2,000 for the
  rest of the period only.
- **Within a period with extras**, balance-days are summed and rounded
  once.
- **A 365-day year is used, including in leap years.**
- **The scheduled last payment settles whatever is left**, so it can
  differ from the others.
- **A skipped month** (*interest is added*) doesn't add the interest to the
  balance; it keeps building and the next payment pays it first. See
  [Skipping a Payment](Skipping-a-Payment).

### Example

$30,000 at 6.9%, opened March 10, first payment April 10 (31 days),
payment $592.62. The per diem is 30,000 × 0.069 ÷ 365 = $5.6712.

| Paid | Days | Interest | Principal |
|---|---|---|---|
| April 10 (on time) | 31 | 30,000 × 0.069 ÷ 365 × 31 = **175.81** | 592.62 − 175.81 = **416.81** |
| April 7 (3 days early) | 28 | **158.79** | **433.83** |

Paying 3 days early moved $17.02 from interest to principal.

## Which one is my loan?

- Your loan agreement says **"simple interest"** or describes interest
  **accruing daily**: daily.
- Your statements' interest **changes when you pay early or late**: daily.
- Most U.S. mortgages: monthly.
- Not sure? Start with monthly and compare a few statements. Switching
  later offers to [recalculate](Recalculating-Reconciled-Months) the months
  you've already reconciled.

## Still a few cents off?

- Check the rate is the **note rate**, not the APR.
- Check the first payment date and the loan open date.
- Type your statement's exact P&I into *Monthly payment (P&I)*.
- Use a **penny offset** for a one-off cent.
- Lenders using 366-day leap years or 360-day years differ by a few cents
  a month; import their [amortization table](Importing-a-Lender-Table).

## Payoff today

On the payoff card and in the summary: your lender's payoff quote while
it's good, otherwise an estimate: what you owe plus simple interest per day
since interest was last paid (the day the last payment was made on a
daily-interest loan, the last due date on a monthly one). **Ask your lender
for an exact quote before paying a loan off**, and enter it under Setup.
