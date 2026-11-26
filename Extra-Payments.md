# Extra Payments

There are three ways extra principal reaches the tracker:

| Kind | How you record it |
|---|---|
| **Inside the regular payment** (one transaction, more than scheduled) | Match it, then answer **Extra principal** when the month is flagged. See [Monthly Reconciliation](Monthly-Reconciliation). |
| **Standing extra** (the same amount more every month) | *Standing extra principal* under Setup, *keep paying this every month* when answering a flagged month, or **Keep it** on [What If](What-If). |
| **On its own** (a separate transaction) | **Extra principal paid on its own** on the Reconcile screen, described below. |

## Extra principal paid on its own

On the Reconcile screen, under **Extra principal paid on its own**, a month
can have its one regular payment plus **any number of extras**:

- **Add one from Actual** lists unused payments in the loan's category near
  that month; click one.
- **Enter one by hand** takes a date and an amount, for an extra paid from
  another account or category.

![Reconcile with extra payments](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/reconcile-extras.png)

Each extra has its own **✕**, on the Reconcile screen and under its month on
the Schedule (where **+** next to a month's extra column adds one).
Removing one leaves the others and every reconciled month as they were.

## Rules

- **Each extra applies on its own date.**
  - **Monthly-interest loan:** it comes off the balance after the payment
    due on or before that date, so the **next** payment's interest is
    lower.
  - **Daily-interest loan:** interest on that amount stops the **day it was
    paid**.
- **An extra dated after this month's due date shows with the next
  month**, and the screen says so.
- **Later interest, the payoff date and the PMI dates follow the real
  balance** after each extra.
- **Reconciled months keep their locked amounts.** An extra is applied on
  top of the regular payment, never mixed into it.
- **An extra in a month that isn't reconciled yet still lowers today's
  balance, equity and payoff.** The money has left.
- **An extra that would overpay the loan is refused.**
- **Extras dated on or before the starting point** of a
  [loan already under way](Loans-Already-Under-Way) are refused; the
  statement balance already includes them.
- **A skipped month takes no extras**; they carry to the next payment made.
  See [Known Limitations](Known-Limitations#loans) for the daily-interest
  side effect.
- **A bank transaction can be used once**, as a regular match or as one
  extra.

## Examples

### Monthly-interest mortgage

Payments are due on the 1st. On June 18 you send $1,000 extra on its own.

- It comes off after the June 1 payment.
- The July 1 payment's interest is worked out on a balance $1,000 lower:
  $1,000 × 6.5% ÷ 12 = **$5.42 less interest** in July, and the same
  $5.42 goes to principal instead.
- Every later month follows, and the loan ends sooner.

### Daily-interest car loan

Payments are due on the 10th; the rate is 6.9%. You pay $2,000 extra on
the 20th, 10 days into a 30-day period.

- Interest on the $2,000 stops on the 20th: you save
  $2,000 × 6.9% ÷ 365 × 20 days = **about $7.56** in that period, not a
  whole month's worth.
- Within a period with extras, balance-days are summed and rounded once,
  so the result matches a lender's simple-interest math to the cent.

## Seeing the effect first

Use [What If](What-If) to see the payoff date and interest saved before you
send the money. A lump sum tried there is never saved; when you really
make it, record it here.
