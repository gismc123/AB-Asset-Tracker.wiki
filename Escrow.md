# Escrow

For **mortgages with escrow on** (taxes and insurance collected with the
payment). Other loan types have no escrow, and escrow entries are refused
on a loan with escrow off.

![The Escrow screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/escrow.png)

## How the ledger fills

- **Collections are automatic.** Escrow from each reconciled payment is
  added to the ledger.
- **Bills are entered by you.** The bills escrow pays never pass through
  your bank, so record them from your servicer's statements.

## Entry kinds

| Kind | Direction | Use it for |
|---|---|---|
| Property tax | out | Tax bills paid from escrow |
| Homeowners insurance | out | The yearly premium |
| Flood insurance | out | If you carry it |
| HOA dues | out | If your servicer pays them |
| Other bill | out | Anything else paid from escrow |
| Surplus refund | out | A refund check the servicer sent you after an analysis |
| Deposit | in | The initial escrow deposit at closing, a shortage payment, or the starting balance of a [loan already under way](Loans-Already-Under-Way) |

## Yearly cushion

```
cushion = monthly escrow today × 12 − bills paid in the last 12 months
```

(refunds excluded). A **negative cushion** usually means your payment will
go up at the next escrow analysis.

### Example

Escrow is $412.50 a month, so a year of collections is $4,950.00. In the
last 12 months escrow paid $3,480.00 of property tax and $1,710.00 of
homeowners insurance, $5,190.00 in all. The cushion is **−$240.00**:
expect the escrow analysis to raise the payment by about $20 a month.

When it does, the next payment comes in higher. Answer **Escrow changed**
on Reconcile, and the new amount applies from that month on.

## Also on the screen

- The running escrow balance and a chart.
- Totals by year.
- Whether a year of collections covers a year of bills.
