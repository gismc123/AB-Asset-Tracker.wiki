# Known Limitations

What AB Asset Tracker doesn't do, or does only approximately. Most are open
to contributions. What's planned is in the [Roadmap](Roadmap).

## Loans

- **Monthly payments only.** Biweekly, weekly or semimonthly schedules
  aren't modeled.
- **Fixed rates only.** Adjustable-rate loans, interest-only periods,
  balloon payments and loan modifications can't be modeled. A renegotiated
  rate has to be set up as a new loan that's already under way.
- **Daily interest uses a 365-day year**, including in leap years. Lenders
  that count 366 days in a leap year, or 360-day years, differ by a few
  cents a month; use a penny offset or import their table.
- **An extra payment made in a month skipped as *missed now, caught up
  later* or *deferred to payoff* waits for the next payment made.** On a
  daily-interest loan it then counts from the start of that next interest
  period, so the schedule charges a few days more interest on it than your
  lender does. (A month skipped as *interest is added* on a daily-interest
  loan counts it from its own date.)
- **Several skipped months in a row on a daily-interest loan:** if the
  interest that built up is more than the next payment, the rest is added
  to the balance. Some lenders keep it as unpaid interest instead; the
  balance then differs by the interest on that amount, usually cents.
- **The payoff estimate is an estimate.** Your lender's payoff quote has
  the final word; enter it under Setup.
- **One yearly fee per loan**, charged with the first payment of each loan
  year, not by calendar year or quarter. A charge your lender adds to the
  rate ("rate plus 1% a year") matches better added to the interest rate.
- **Lender tables from CSV only.** Save a PDF table as CSV from a
  spreadsheet first. The table's balance column is a check, not copied.
- **No revolving credit.** Credit cards, lines of credit (including
  HELOCs) and 0% "pay in X months" plans can't be tracked.

## Mortgages

- **PMI dates follow U.S. conventional-loan rules.** FHA MIP, VA, USDA and
  lender-paid PMI have no rules of their own; use *Keep PMI until I record
  it removed* and a recorded removal.
- **PMI removal is a payment, not a date.** A premium refund or a partial
  last month isn't modeled.
- **Escrow is for mortgages only**, and its ledger starts empty for a loan
  that was already under way.

## Assets and equity

- **One asset per loan, and one loan per asset.** Combined equity across a
  first mortgage and a home equity loan isn't calculated.
- **Projected values are rough curves** (a fixed yearly percent), always
  labeled estimates.

## Actual integration

- **Read-only by design.** No transactions, schedules or categories are
  created in Actual, and your loan accounts in Actual aren't updated.
- **One budget (one Sync ID) per install.**
- **Every Actual user sees every loan.** No users or permissions of its
  own.
- **Desktop browser layout only.** No mobile layout, and the Actual desktop
  app isn't supported (untested).
- **The sidebar item depends on Actual's page markup.** A big Actual update
  can hide it until the add-on is updated; Actual keeps working.
- **One bank transaction per regular payment**, unless it's one split
  transaction in Actual. Extras on their own can be any number.
- **Dollar formatting** (`$1,234.56`) whatever your budget's currency.
- **English only.**

## Summary endpoint

- **One shared token** for every dashboard; no per-client tokens or
  scopes.

The full list lives in
[docs/KNOWN_LIMITATIONS.md](https://github.com/gismc123/AB-Asset-Tracker/blob/main/docs/KNOWN_LIMITATIONS.md).
