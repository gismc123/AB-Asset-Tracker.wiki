# PMI

Private mortgage insurance, for **mortgages only**. Turn it off under Setup
if your loan has none.

> **Confirm your own loan's terms.** The first three rules below assume a
> **conventional** U.S. loan, where PMI follows the Homeowners Protection
> Act. FHA (MIP), VA, USDA and lender-paid PMI follow different rules. For
> insurance that lasts the life of the loan, use *Keep PMI until I record
> it removed*.

## The three dates

All measured against the **original home value** (usually the lower of
the purchase price and the appraisal):

| Date | Rule | Can extra principal move it? |
|---|---|---|
| **80%** | You may **ask** the servicer to cancel PMI. | Yes, extras get you there sooner. |
| **78% on the original schedule** | PMI must end **automatically**, as long as you're current. | No. It follows the original schedule. |
| **Midpoint of the term** | PMI must end regardless (e.g. payment 180 of 360). | No. |

The **PMI countdown** on the Overview shows all three dates and how many
payments sooner extra principal gets you to 80%.

## When the schedule drops PMI

Chosen under Setup:

| Setting | API value | Schedule removes PMI after... |
|---|---|---|
| **Automatic at 78% (recommended)** | `auto78Scheduled` | the payment where the original schedule reaches 78%. |
| Automatic at 78% of my real balance | `auto78Actual` | your real balance (with extras) reaches 78%. Only if your servicer confirms they do this. |
| I will request removal at 80% | `request80` | your real balance reaches 80%. Pick this once you plan to send the request. |
| Keep PMI until I record it removed | `untilRemoved` | nothing: PMI stays on every payment, past 80%, 78% and the midpoint, until you record that it was removed. |

With the first three settings, PMI never stays on the schedule past the
78% automatic date or the midpoint.

Plenty of real loans don't work that way: the servicer is slow to drop it,
you weren't current when the date came, or the insurance lasts the life of
the loan. Pick **Keep PMI until I record it removed** for those. The
countdown then shows what you pay each month instead of a drop date, plus
a reminder once you've passed 80% and can ask for cancellation.

## Recording that PMI came off

On the Overview, under the PMI countdown: *PMI removed? First payment
without it*, then **Record removal**.

- Works with **every** setting, so it also covers PMI removed early on a
  new appraisal.
- **Undo** takes it back.
- **The removal has to start after the last reconciled month.** A month
  you've already reconciled keeps the PMI it really paid.
- At most one removal record per loan (a new one replaces the old).

You can also let reconciling find it: when a payment comes in short by the
PMI amount (or still includes PMI after the schedule dropped it), answer
**PMI changed** for that month.

## Example

The sample mortgage: $320,000 at 6.5% for 30 years, original home value
$355,000, PMI $148 a month.

- 80% of $355,000 = **$284,000**. On the original schedule the balance
  reaches it at payment **96**.
- 78% of $355,000 = **$276,900**. The original schedule reaches it at
  payment **110**: PMI comes off automatically after that (*Automatic at
  78%*).
- The midpoint is payment **180**.
- After four payments and a $1,000 extra, the countdown shows PMI coming
  off in June 2034, 106 payments from now. With *I will request removal at
  80%*, extras would move that date earlier.

If your lender used an appraisal of $350,000 instead, change *Original home
value (for PMI)* under Setup: every PMI date moves.
