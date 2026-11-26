# Monthly Reconciliation

Once a month, after your bank has synced the payment into Actual, you
match it to the schedule. This is what keeps the tracker in step with your
lender.

## The routine

1. Open the loan and go to **Reconcile**. It opens the **first unpaid
   month**.
2. The first time, **pick the category** this loan's payments are booked
   to in Actual. It's remembered per loan.
3. The screen lists transactions in that category from **25 days before to
   20 days after** the due date, exact matches first. (A wider search looks
   60 days either side.) **Click the right one.**

   A payment booked as a **deposit** (money into the loan's own account in
   Actual, with the loan's category) is listed too, marked *deposit*,
   after the payments.

   ![Reconcile, before matching](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/reconcile-match.png)

4. **If the amount matches the schedule,** the month flips to **Paid**, its
   real amounts are locked, and you're done.
5. **If it differs,** the month is **Flagged** and you're asked what the
   difference is:

   | Answer | When it's offered | What changes |
   |---|---|---|
   | **Rounding offset** | Difference of $1.00 or less | The cents go to this month's principal only. |
   | **Extra principal** | You paid more | The extra goes to the balance this month. Tick *keep paying this every month* to make it a standing extra. Later interest and the payoff date recalculate. |
   | **Escrow changed** | Mortgages with escrow | New escrow amount from this month on, typically after your yearly escrow analysis. |
   | **PMI changed** | Mortgages with PMI | New PMI amount from this month on. If the servicer stopped charging PMI, this records it at $0. |

   ![Reconcile, after matching, flagged $250 over](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/reconcile.png)

   The answer that fits best is highlighted, and answers that can't explain
   the difference are disabled. Afterwards the month is marked **Paid**.

6. Made a mistake? **Undo reconciliation** on a paid month (or **Unmatch**
   on a flagged one) removes the match **and** any schedule change it made.

## Worked example

The sample mortgage's payment is $2,583.12 ($2,022.62 P&I + $148.00 PMI +
$412.50 escrow). In July, $2,833.12 syncs into Actual.

- The difference is +$250.00, too big for a rounding offset.
- *Extra principal* is highlighted. Pick it: $250.00 goes to the balance
  in July, and every later month's interest is a little lower.
- Tick *keep paying this every month* if you'll send $250 more each month
  from now on.

Next January the payment comes in at $2,618.12, $35.00 more. Your servicer
sent an escrow analysis raising escrow to $447.50. Answer **Escrow
changed**: escrow is $447.50 from January on, and principal is unchanged.

## Rules

- **One bank transaction per regular payment.** A regular payment made in
  two transactions can't be matched, unless it's one split transaction in
  Actual whose loan lines use the same category.
- **A bank transaction can be used once per loan**, as a regular match or as
  one [extra payment](Extra-Payments).
- **Amounts are compared without their sign**, so payments and deposits
  both work. Only a zero amount is refused.
- **Reconciled months are locked.** Their real amounts are frozen, and later
  months recalculate from them. Changing the setup later changes only
  months still to come, until you
  [recalculate](Recalculating-Reconciled-Months).
- **On a daily-interest loan, the date your bank paid is used** for
  interest once a payment is matched (paid or flagged). Paying a few days
  early means less interest and more principal that month.
- **Months don't have to be reconciled in order.** The Schedule screen
  shows every month's status; click any row to reconcile it.
- **The tracker never changes the transaction in Actual.** It only reads
  it.

## Penny offset

Rarely, a lender's interest split differs by a cent without the total
changing. Each unreconciled month has a small **Penny offset** field
(under the transaction list) for that. It's limited to **±$1.00**. If
it's a cent every month, import your
[lender's table](Importing-a-Lender-Table) instead.

## Booking the payment in Actual

The tracker only looks at the one category you pick:

- Keep the whole loan payment in **one category** in Actual (one
  transaction, or a split whose loan lines all use the same category).
- A payment spread over several categories (principal, interest, escrow in
  different categories) won't match.
- If you keep a loan account in Actual, you still enter its
  principal/interest split yourself. The tracker can
  [cross-check](Cross-Check-with-Actual) that the balance agrees.

## Skipped months and extras

- Lender approved a skip? See [Skipping a Payment](Skipping-a-Payment).
- Paid extra principal as its own transaction? See
  [Extra Payments](Extra-Payments).
