# Skipping a Payment

If your lender approves skipping a payment (a hardship grace period, a
skip-a-payment offer, forbearance, or a deferral), open that month in
**Reconcile**, expand **Skipping this payment?**, and pick how your lender
handles it.

![The Skipping this payment? panel](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/reconcile-skip.png)

**Lenders differ, so check your approval letter** before picking.

## The three choices

| Choice | API mode | What the schedule does | Typical for |
|---|---|---|---|
| **Missed now, caught up later** | `catchUp` | The whole missed payment (including PMI and escrow on a mortgage) becomes *past due*. Nothing is forgiven, no interest is added, and the loan's length doesn't change. | Hardship grace periods |
| **Interest is added to the balance** | `capitalize` | Nothing is paid that month. On a **monthly-interest** loan the month's interest is added to what you owe, the same payment continues, and the loan runs a little longer. On a **daily-interest** loan the interest isn't added: it keeps building from your last payment, and your next payment pays it first. | Skip-a-payment offers |
| **Payment is deferred to payoff** | `defer` | Nothing is paid that month. The missed principal and interest go into a separate, interest-free balance due in one lump sum at payoff (or when the asset is sold). | After forbearance |

## Catching up

For a *missed now, caught up later* month, set a **catch-up plan** on the
same screen:

- **starting with** a later payment, and
- **spread over** a number of payments (1 pays it all at once).

Consecutive missed months share one plan. Until you set one, the past-due
amount is held until the final payment. You can change or remove the plan
any time.

### Example

The sample car loan's payment is $592.62. You miss payments 8 and 9
(missed now, caught up later), so $1,185.24 is past due. Set a plan
*starting with* payment 12, *spread over* 6 payments: payments 12 to 17
each expect $592.62 + $197.54 = **$790.16**.

## Rules

- **A skipped month has no bank transaction**, so it counts as done once
  its due date passes.
- **Equity counts deferred and past-due amounts as still owed.**
- **A yearly fee** that falls on a skipped month moves to the next payment
  made (unless it's charged separately; then it stays on its payment).
- **Extras in a skipped month** carry to the next payment made.
- **Undo skip** removes a skip.

## Daily interest and skips (example)

Car loan, 6.9%, balance $25,000, payments on the 10th, July skipped as
*interest is added*.

- July 10: nothing paid. The skipped row shows the interest built up so far
  (about $146.51 for 31 days) without changing the balance.
- August 10: the payment's interest is one stretch from June 10 to August
  10, 61 days, rounded once: $25,000 × 6.9% ÷ 365 × 61 = **$288.29**. The
  payment pays that first, the rest goes to principal.

That's how simple-interest lenders work. Adding July's interest to the
balance would charge interest on interest and drift from the lender by
cents.

If several skipped months in a row build up more interest than the next
payment, the rest is added to the balance; see
[Known Limitations](Known-Limitations#loans).
