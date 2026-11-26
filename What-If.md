# What If

The **What if** screen answers "when would I be done if I paid more?"
**without changing anything.** It starts with what you pay now, and as it
stands, when the loan is paid off and how much interest is still to pay.

![What if for a sample mortgage](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/what-if.png)

## Inputs

- **Pay more every month**: type an amount or click one: *Round up to* an
  even payment, or a few dollars more. It shows what you'd pay each month.
- **Or pay a lump sum once** (optional): an amount and the day you'd pay
  it.

## The answer

One line, such as *Paid off in Nov 2029, 3 months sooner, and you'd pay
$207 less interest*, over a table:

| | As it stands | With the extra |
|---|---|---|
| Monthly payment | | |
| Payoff month | | |
| Payments left | | |
| Interest still to pay | | |

A chart shows both balances. What you'd owe (and your equity) on
particular dates is folded away under the chart; the dates default to 1, 5
and 10 years from today and can be changed.

**Interest still to pay** counts from the first payment the extra would go
with, so interest you've already paid doesn't make the saving look small.

## Rules

- **It starts from the loan as it really stands**, with every payment,
  extra and skip you've recorded and every locked month.
- **The monthly extra applies from the next payment not yet matched or
  skipped.** The lump sum is treated as an extra payment on its own date.
- **It uses the same engine code** as a real standing extra and a real
  extra payment, so "try it" and "make it real" give the same payoff to the
  cent.
- **Equity on a future date** uses the asset's projected curve when it has
  one, otherwise its value today. The same value is used on both plans, so
  the difference is only what's owed.

## Keeping it

Nothing is saved unless you click **Keep it: add $X a month to my
schedule**. From the next unpaid payment on, the schedule then expects that
much more with each payment, on top of any standing extra already in place.

- Extras added this way are listed on the same screen with a **Remove**
  button.
- Reconciled months keep what they paid.
- **A lump sum is never saved.** When you really make it, add it as an
  [extra payment](Extra-Payments).

## Example

The sample mortgage ($320,000 at 6.5% for 30 years) with **$200 more a
month** and **$5,000 once in March 2026**: paid off in October 2047, 7
years and 2 months sooner, with **$116,045 less interest**.
