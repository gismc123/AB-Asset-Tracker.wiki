# Recalculating Reconciled Months

A reconciled month keeps the amounts it was locked with, so changing the
setup later (the rate, a fee, the term, the interest method) only changes
months still to come. **Locks never change silently.**

## When you're offered it

When the current setup, or a newer version of the tracker's math, would
split reconciled months differently, the **Overview**, **Reconcile** and
**Setup** screens say so, with what your balance would be after
recalculating.

- **Review** lists each month's interest, principal and balance, now and
  recalculated.
- **Recalculate** locks the new amounts.

## Rules

- **What you paid stays what your bank shows.** Only how each payment
  splits between interest and principal is worked out again, in order,
  each month from the balance the one before leaves.
- **If the setup now expects a different payment than you made**, the
  difference goes to principal (extra principal when more, a negative
  offset when less), as your lender would apply it. The review says so for
  each month.
- If that difference was really **escrow or PMI**, undo that month's match
  instead and match it again to answer what it was.
- **Only interest, principal, total, escrow, PMI and the fee** decide
  whether a lock changed. A shorter term at the same rate doesn't change
  what a past payment paid, so it isn't offered.
- **All or nothing.** If any month can't be recalculated (a payment that no
  longer covers the interest, or a month no longer on the schedule),
  nothing is saved.
- **There's no undo button.** Make a [backup](Backup-and-Restore) first if
  you might want to go back. Changing the setup back and recalculating
  again restores the amounts in practice.

## Example

You set up a car loan with *monthly* interest and reconciled six months.
Your statement shows the interest changes with the day you pay, so you
switch the loan to *daily simple interest* under Setup.

- The six locked months still show monthly-interest splits, so the
  tracker's balance is a few dollars off the lender's.
- Setup now shows a notice with the balance after recalculating.
- **Review** shows each month: payment 3 was paid 4 days early, so its
  interest drops and its principal rises by the same amount.
- **Recalculate** locks the six months with daily-interest splits, and the
  balance now matches the statement.

## After an update

Some releases make the math more exact. Release notes say when to expect
the notice. For example, v0.2.1 changed how a skipped month on a
daily-interest loan is handled, so loans with such a skip need one
**Recalculate** click after updating.
