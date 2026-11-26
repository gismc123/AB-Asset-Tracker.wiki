# Release History

Full notes for each version are on the
[Releases page](https://github.com/gismc123/AB-Asset-Tracker/releases).
Before any update, download a backup (see
[Updating and Uninstalling](Updating-and-Uninstalling)).

| Version | Released | Database change | After updating |
|---|---|---|---|
| [v0.2.3](https://github.com/gismc123/AB-Asset-Tracker/releases/tag/v0.2.3) | 2026-11-26 | no | nothing |
| [v0.2.2](https://github.com/gismc123/AB-Asset-Tracker/releases/tag/v0.2.2) | 2026-11-02 | no | nothing |
| [v0.2.1](https://github.com/gismc123/AB-Asset-Tracker/releases/tag/v0.2.1) | 2026-11-01 | no | **Recalculate** loans with a month skipped as *interest is added* on daily interest |
| [v0.2.0](https://github.com/gismc123/AB-Asset-Tracker/releases/tag/v0.2.0) | 2026-10-30 | yes (backup copy saved automatically) | nothing |
| [v0.1.0](https://github.com/gismc123/AB-Asset-Tracker/releases/tag/v0.1.0) | 2026-10-28 | first release | |

All are built and tested against Actual 26.10.0 and `@actual-app/api`
26.10.0. The [summary endpoint](Summary-Endpoint) has been version 2 since
v0.1.0.

## v0.2.3

- **Account names in the sidebar keep their look while a loan is open.**
  Opening Loans from an account page no longer gives that account (and
  *All accounts*) the larger menu font, or makes *Loans* small.
- **No more false "Can't read from Actual right now" after a restart.** The
  tracker keeps trying in the background after it starts, and checks again
  each time a loan screen loads.

## v0.2.2

- **Payments booked as deposits show up on Reconcile**, marked *deposit*,
  after the payments.
- **Clearer lender table columns**: *Payment number* and *Payment amount*,
  with a note on which columns are required.

## v0.2.1

- **Fixed:** a skipped month on a daily-interest loan no longer charges
  interest on interest.
- **Fixed:** the payoff estimate on a daily-interest loan counts interest
  from the day the last payment was made.
- **New:** [recalculate reconciled months](Recalculating-Reconciled-Months).
- **New:** a clearer [What if](What-If) screen.

## v0.2.0

- **Student loans** as their own type.
- **Extra payments on their own date**, any number per month.
- **What if** calculator.
- **Daily interest counts the days of an extra payment.**
- **More kinds of fees**: dated, paid separately, added to the balance, and
  a yearly fee charged separately.
- **Effective rate** on the Overview.
- **Import your lender's amortization table** from CSV.
- **Asset value from an Actual account.**
- **Balance cross-check** against a loan account in Actual.

## v0.1.0

The first release: several loans in three types (mortgage, auto,
personal), Loans in Actual's sidebar, the add-loan wizard, monthly
reconciliation, PMI rules, assets and equity, monthly or daily interest,
fees and payoff, backup and restore, the read-only summary endpoint, and
support for Cloudflare Tunnels and reverse proxies.
