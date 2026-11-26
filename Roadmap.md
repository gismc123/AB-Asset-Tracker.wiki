# Roadmap

What's planned, roughly in order. **Nothing here has a date**, and order
can change with feedback. The source of truth is
[docs/ROADMAP.md](https://github.com/gismc123/AB-Asset-Tracker/blob/main/docs/ROADMAP.md).

## Next

- **Currency and number formatting.** A currency and number format
  setting, following Actual's own setting where it can be read. The
  summary endpoint gains a `currency` field.
  ([issue #4](https://github.com/gismc123/AB-Asset-Tracker/issues/4))
- **Several loans on one asset.** A first mortgage and a home equity loan
  sharing one home, with combined equity and loan-to-value.
- **Payment split ready to copy into Actual.** After a month is matched,
  show the principal, interest, escrow, PMI and fee split exactly as
  Actual's split transaction needs it, with copy buttons. Still read-only.

## Later

- **Rate changes**: adjustable rates and renegotiated rates from a given
  payment on; later interest-only periods and balloon payments.
- **Other payment frequencies**: biweekly, semimonthly, weekly.
- **Day-count conventions**: 366-day leap years, 30/360, actual/360.
- **Mortgage insurance outside conventional U.S. loans**: FHA MIP, and a
  plain monthly amount with an end date.
- **Narrow screens**: a layout for Actual's mobile view.
- **Proposing loans for Actual itself**, with this add-on as the working
  prototype, starting with Actual's maintainers.

## Needs discussion

These conflict with a ground rule or need a design first, and won't start
without an issue and agreement:

- Writing the payment split into Actual (an opt-in that would break the
  read-only rule).
- Revolving credit.
- More than one budget per install.
- Per-dashboard summary tokens.
- Other languages.

## Not planned

- Bank or lender connections. Payments come from Actual and nowhere else.
- Forecasting refinances or future rates.

## Suggest something

Open a
[feature request](https://github.com/gismc123/AB-Asset-Tracker/issues/new/choose).
Say what kind of loan it is, how your lender handles it, and what you do
today instead. Please use made-up numbers.
