# Loans Already Under Way

If you've been paying on the loan for years, you don't have to reconcile
every month since it started.

## How to set it up

On the Setup screen (or while adding the loan):

1. Enter the **original** terms from your loan documents, as in
   [Adding a Loan](Adding-a-Loan). Use **today's** monthly escrow, and
   **today's** PMI (0 if it's gone).
2. Tick **Already paying on this loan?** and enter, from a recent
   statement:
   - the **due date of your last payment**, and
   - the **principal balance after it** (the unpaid principal, **not** the
     payoff amount).

![The Already paying on this loan? card](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/setup-underway.png)

## What happens

- Every payment up to that one is marked **Before tracking**: it counts as
  made, with the original schedule's amounts, and has nothing to
  reconcile.
- **Reconcile starts with the next payment.**
- The payment number, percent paid, equity and life-of-loan totals stay
  measured from the **original** loan.

## Extra principal you paid before

You don't need to know when you paid extra principal. Whatever the
original schedule doesn't explain is recorded as **extra before tracking**.

### Example

A $320,000, 6.5%, 30-year mortgage. Your statement says payment 36 was due
2028-03-01 and the principal balance after it is $300,000.00. The original
schedule would have the balance at $308,535.08 after payment 36. The
tracker records the difference, $8,535.08, as *extra before tracking*,
and the schedule from payment 37 on starts from $300,000.00.

## Rules and caveats

- **Interest on payments before tracking comes from the original
  schedule**, so it's an estimate (a little high if you paid extra back
  then). Life-of-loan interest totals carry that estimate.
- **If your balance comes out *higher* than the original schedule** by more
  than a few dollars, check the rate, term and payment. A loan
  modification or an adjustable rate can't be modeled this way.
- **Extra payments dated on or before the starting point are refused**:
  the statement balance already includes them.
- **Escrow** (mortgages): the escrow ledger starts empty. Add your escrow
  balance from the same statement as a **Deposit** on the Escrow screen.
- **After a refinance or a renegotiated rate**, archive the old loan and
  add the new one as its own loan, already under way if you set it up
  late.
