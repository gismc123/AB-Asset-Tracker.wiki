# Cross-Check with Actual

If you keep the loan's balance in an account in Actual too (an off-budget
loan account you split each payment into), the tracker can check the two
agree.

## Set it up

1. Open the loan's **Setup** screen.
2. In **Cross-check with Actual**, pick the account.

![The Cross-check with Actual card](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/balance-check-setup.png)

The Overview then says whether the balance **matches** that account, or by
how much it **differs**. **Stop comparing** turns it off.

## Rules

- **Off until you pick an account.** Nothing else reads it.
- **The account is only read**, never changed. The tracker can't and won't
  fix a difference; it shows the likeliest reason.
- **Compared without the sign.** Actual shows a loan account as a negative
  balance; the tracker shows what's owed as a positive one.
- **Principal balance is compared**, not what's owed with deferred or
  past-due amounts, because a loan account in Actual normally follows
  principal.
- One account per loan.

## Example

The sample mortgage's balance after payment 4 (and a $1,000 extra) is
$317,828.00. The *Mortgage balance* account in Actual shows −$317,828.00:
**matches**.

Next month you reconcile payment 5 in the tracker but haven't split its
principal into the loan account in Actual yet. The Overview says the
balance **differs by $301.05** (payment 5's principal), and that a payment
reconciled here but not yet split in Actual is the usual cause.

## Typical causes of a difference

| Difference | Usual cause |
|---|---|
| About one month's principal | A payment reconciled here but not yet split in Actual, or the other way round |
| The size of an extra payment | An extra recorded in one place only |
| A few cents, growing | The split in Actual uses different numbers from the lender; copy the split from the tracker's Schedule |
| A large, odd amount | Wrong account picked, or a starting balance entered differently |
