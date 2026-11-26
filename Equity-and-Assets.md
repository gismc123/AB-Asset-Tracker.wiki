# Equity and Assets

```
equity = asset value − what you owe
what you owe = balance + deferred amounts + past-due amounts
loan-to-value = what you owe ÷ asset value
```

## The asset's value

The value is the **latest one you've entered** on the value screen (an
appraisal, a tax assessment, a pricing guide, an online estimate), or the
**purchase price** until you enter one.

- A value of **0 is allowed**, for a car that was totaled or anything
  written off.
- Each value has a date and a source, and they form the value history.
- **The headline equity always uses the value you entered** (or the one
  read from Actual), never a projection.

![The Equity screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/equity.png)

## Value from an Actual account

If you already keep the asset's value in an account in Actual (usually off
budget, kept up to date by hand or by a helper tool):

1. On the value screen, click **Use an Actual account's balance**.
2. Pick the account.

Its balance becomes the asset's value, read each time you open the loan;
the screen says which source is in use.

Rules:

- **The values you entered stay as the fallback.** They're used if the
  account can't be read, was deleted, or has a **negative balance** (a debt
  account picked by mistake).
- **When Actual can't be read**, a balance read earlier is kept and
  flagged; with none, the entered values are used.
- Balances are read **at most every 30 seconds**, only for linked
  accounts.
- **The account is only read, never changed.**
- **Stop using it** goes back to the entered values.

![A value read from an Actual account](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/value-from-actual.png)

## Projected value

An asset can also have a **yearly trend**: a drop for vehicles (15% a year
is offered as a starting point) or a rise for a home.

- It's **only an estimate**, always labeled so.
- It shapes the **equity chart**, starting from the values you entered,
  and restarts from each new real value.
- It shows a *projected today* figure next to your latest value.
- It **never changes the headline equity**.
- It compounds by the day, with 365.25-day years.

Set it on the value screen, where you can also rename the asset and change
what it cost:

![The About the vehicle card](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/asset-editor.png)

### Example

A $36,000 hatchback with a 15% yearly drop. After one year with no value
entered, *projected today* is about $30,600. You look it up in a pricing
guide and enter $31,900: equity uses $31,900, and the curve restarts from
there.

## Milestones

| Asset kind | Milestones (equity as % of value) |
|---|---|
| Home | 20, 22, 25, 50, 75, 100 (20% and 22% are the PMI lines) |
| Vehicle and other | 0 (*worth more than you owe*), 25, 50, 75, 100 |

**Vehicles** usually lose value faster than the loan is paid down at
first, so equity can start below zero.

## Where your payments went

The table on the value screen covers this month, this quarter, the year,
the loan so far and the life of the loan. It has two modes:

- **Paid** counts reconciled payments by the date your bank paid them, the
  same way a year-end lender statement (such as Form 1098) counts
  interest.
- **Scheduled** counts every payment by its due date.

The *Life of loan* column always includes the payments still to come.

## Rules

- **One asset per loan, and one loan per asset.** A first mortgage and a
  home equity loan on the same home can't share it yet; track the second
  loan as a personal loan without an asset. (On the [roadmap](Roadmap).)
- **A mortgage always has a home.** Saving a mortgage's setup records it.
- **Personal and student loans** start without an asset; add one from the
  **Totals** screen.
- **Deleting a loan deletes its asset** too.

## Examples

**Mortgage.** Balance $317,828.00. A September online estimate puts the
home at $368,000. Equity = $368,000 − $317,828 = **$50,172**.
Loan-to-value = 86.4%.

**Car loan.** You owe $26,682.50. The car's value comes from an off-budget
account in Actual: $31,900. Equity = **$5,218**.

![The Vehicle screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/vehicle.png)
