# Worked Examples

Three made-up loans from setup to a few months in, showing what you enter
and what the tracker does. All numbers are made up.

## 1. A mortgage with PMI, escrow and an extra payment

**Setup**

| | |
|---|---|
| Loan | $320,000 at 6.5%, 30 years, monthly interest |
| First payment | April 1, 2025 |
| Home | Purchase price $355,000 (also the original value for PMI) |
| PMI | $148.00 a month, *Automatic at 78% (recommended)* |
| Escrow | $412.50 a month |

The tracker works out P&I of **$2,022.62**, so the total payment is
**$2,583.12**.

**Payments 1 to 3** (April, May, June) sync into Actual at exactly
$2,583.12. Each one you
click on Reconcile flips straight to **Paid**:

| Payment | Interest | Principal | Balance after |
|---|---|---|---|
| 1 | 1,733.33 | 289.29 | 319,710.71 |
| 2 | 1,731.77 | 290.85 | 319,419.86 |
| 3 | 1,730.19 | 292.43 | 319,127.43 |

**An extra payment.** On June 18 you sent $1,000 straight to principal as
a separate transfer. On Reconcile, under *Extra principal paid on its own*,
click **Add one from Actual** and pick it. It applies after the June 1
payment (payment 3), so payment 4's interest is $5.42 lower: $1,723.19
instead of $1,728.61.

**Payment 4** (July 1) reconciles as usual: $299.43 of principal. The
balance is now $319,127.43 − $1,000.00 − $299.43 = **$317,828.00**.

**Value.** A September online estimate puts the home at $368,000. Add it on
the Equity screen: equity is $368,000 − $317,828 = **$50,172**.

**PMI.** The countdown says PMI comes off in June 2034 (after payment 110,
when the original schedule reaches 78% of $355,000), 106 payments from
now. 80% (when you could ask) comes sooner with extras.

**Cross-check.** You keep an off-budget *Mortgage balance* account in
Actual, and you split each payment's principal into it. Under Setup, link
it: the Overview says the balance **matches**.

**Escrow analysis.** In January the payment comes in at $2,618.12. Reconcile
flags it $35.00 over and highlights **Escrow changed**. Pick it, and escrow
is $447.50 from January on.

## 2. A car loan with daily interest and a skip

**Setup**

| | |
|---|---|
| Loan | $30,000 at 6.9%, 60 payments, **daily simple interest** |
| Opened / first payment | March 10, 2025 / April 10, 2025 |
| Vehicle | $36,000, 15% yearly drop, $6,000 down |
| Fees | $299 processing fee, paid at opening |

P&I is **$592.62**.

**Paying early.** Payment 1 was due April 10 and paid April 7. Once you
match it, the tracker uses April 7: 28 days of interest ($158.79) instead
of 31 ($175.81), so **$17.02 more goes to principal**.

**A skip-a-payment offer.** Your lender lets you skip July. On Reconcile,
open July, expand **Skipping this payment?** and pick **Interest is added
to the balance**. Because the loan uses daily interest, the tracker doesn't
add July's interest to the balance: it keeps building, and August's payment
pays interest from your June payment date to August first.

**Vehicle value.** You keep an off-budget *Hatchback value* account in
Actual and update it from a pricing guide. On the Vehicle screen click
**Use an Actual account's balance** and pick it. Its $31,900 becomes the
value; the projected curve shapes the chart only.

## 3. A personal loan you've been paying for a year

**From the loan papers**: $12,000 at 9.5%, 36 payments, monthly interest,
first payment January 15, 2025, yearly fee 0.5% of the balance charged
separately.

**From a recent statement**: payment 12 was due December 15, 2025, and the
principal balance after it is $8,100.00.

**Setup**: enter the original terms, tick **Already paying on this loan?**,
and enter December 15, 2025 and $8,100.00.

**Result**:

- Payments 1 to 12 show **Before tracking**. Nothing to reconcile.
- Whatever the original schedule doesn't explain (if the original
  schedule expected a higher balance than $8,100.00) is recorded as
  **extra before tracking**.
- Reconcile opens on payment 13. Payment 13 also carries the yearly fee,
  starred on the Schedule, charged separately, so the payment you
  reconcile is still the regular amount.
- The Overview shows *13 of 36* after you reconcile it, and percent paid
  is measured from the original $12,000.

## Try it without Actual

After a build (see [Contributing and Development](Contributing-and-Development)),
`dist/ui/preview.html` shows every screen with four made-up loans like
these, with no Actual server needed.
