# AB Asset Tracker Wiki

AB Asset Tracker adds a **Loans** section to a self-hosted
[Actual Budget](https://actualbudget.org) server. It follows each of your
loans (mortgages, car loans, personal loans, student loans) and what they
paid for: payment number, principal vs. interest, payoff date, and equity,
meaning what the home or vehicle is worth minus what you still owe. Each
month you match the payment that synced into Actual, and the schedule stays
in step with your lender.

It's an add-on that sits in front of Actual. **Actual itself is never
modified and the tracker never writes to your budget.** It is a community
project, not affiliated with or endorsed by the Actual Budget project.

![The Overview screen of a sample mortgage](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/overview.png)

> All numbers in this wiki and its screenshots are made up.

Current version: **v0.2.3** (see [Release History](Release-History)).

---

## Start here

| I want to... | Read |
|---|---|
| Know if it fits my setup | [Requirements](#requirements) below, then [Known Limitations](Known-Limitations) |
| Install it | [Installation](Installation) |
| Use it behind Cloudflare or my own HTTPS proxy | [Cloudflare Tunnel and Reverse Proxies](Cloudflare-Tunnel-and-Reverse-Proxies) |
| Add my first loan | [Adding a Loan](Adding-a-Loan) |
| Add a loan I've been paying on for years | [Loans Already Under Way](Loans-Already-Under-Way) |
| Do the monthly routine | [Monthly Reconciliation](Monthly-Reconciliation) |
| Learn the rules the tracker follows | [Rules at a Glance](Rules-at-a-Glance) |
| Fix something | [Troubleshooting](Troubleshooting) and the [FAQ](FAQ) |
| Build a dashboard | [Summary Endpoint](Summary-Endpoint) |
| Contribute | [Contributing and Development](Contributing-and-Development) |

## Requirements

- **A self-hosted Actual server**: one you run yourself, on a machine where
  you can also run Docker containers. A hosted Actual service where you
  can't add containers won't work.
- **Docker with the Compose plugin, and git**, on that machine (Linux,
  macOS or Windows; a Raspberry Pi works).
- **Actual in a web browser, opened through the add-on's port** (5007 by
  default) instead of Actual's own port (5006).
- **A desktop-sized browser window.** Actual's mobile layout has no
  sidebar, so Loans is hidden there.

The Actual **desktop app is not supported** (untested): it shows its own
built-in copy of Actual that never passes through the add-on.

## What you get

- **Four loan types**: mortgage, auto loan, personal loan, student loan.
  See [Loan Types and Screens](Loan-Types-and-Screens).
- **A schedule that generates itself** and stays in step with your lender
  as you [reconcile](Monthly-Reconciliation) each month.
- **Exact money**: everything is stored in whole cents, so it matches
  your statement to the penny.
- **Monthly or daily simple interest**, per loan. See
  [Interest Methods](Interest-Methods).
- **Extra payments**, inside the regular payment or on their own date. See
  [Extra Payments](Extra-Payments).
- **Skipped payments** three ways (caught up later, interest added,
  deferred to payoff). See [Skipping a Payment](Skipping-a-Payment).
- **Fees** (one-off and yearly) and an **effective rate**. See
  [Fees and Effective Rate](Fees-and-Effective-Rate).
- **PMI** countdown and removal rules, and an **escrow** ledger, for
  mortgages. See [PMI](PMI) and [Escrow](Escrow).
- **Equity** against a home, vehicle or other asset, with values typed in
  or read from an Actual account. See [Equity and Assets](Equity-and-Assets).
- **What if**: try a higher payment or a lump sum without saving. See
  [What If](What-If).
- **Import your lender's amortization table** from CSV. See
  [Importing a Lender Table](Importing-a-Lender-Table).
- **Cross-check** the balance against a loan account in Actual. See
  [Cross-Check with Actual](Cross-Check-with-Actual).
- **Backup and restore** in one JSON file. See
  [Backup and Restore](Backup-and-Restore).
- **A read-only JSON summary** for dashboards. See
  [Summary Endpoint](Summary-Endpoint).
- Follows Actual's **light and dark theme** and **privacy mode**.

## How it fits together

```
 browser ──HTTPS──▶  asset-tracker-proxy (nginx) ──▶  Actual (stock image, untouched)
                         │
                         ├── /asset-tracker-addon/*  ─┐
                         └── /asset-tracker-api/*    ─┴─▶ asset-tracker-backend (Node) ──read-only──▶ Actual API
```

The details are in [How It Works](How-It-Works).

## Getting help

- Search the [FAQ](FAQ) and [Troubleshooting](Troubleshooting).
- Open an [issue](https://github.com/gismc123/AB-Asset-Tracker/issues/new/choose)
  with your Actual version, your setup (A or B), the steps, and any
  `[asset-tracker]` line from the browser console. Please use made-up
  numbers.
- Security problems: report them privately, see
  [Security and Privacy](Security-and-Privacy).

## Support the project

AB Asset Tracker is free and open source, and nothing is locked behind a
payment. If it saves you time each month, you can chip in on
[Patreon](https://patreon.com/IvanS1123), star the repository, or report
bugs and ideas.
