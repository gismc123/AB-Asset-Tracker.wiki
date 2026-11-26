# Security and Privacy

AB Asset Tracker holds loan numbers, balances and other private details.
This page says what it does with them and how to report a problem.

## Privacy

- **Nothing leaves your network.** The tracker talks only to your own
  Actual server. It has no analytics and makes no other outside
  connections.
- **Your data stays on your machine**, in `data/asset-tracker.sqlite`.
  Nothing is stored in Actual.
- **Details** (account, policy, VIN and certificate numbers, notes) are
  stored only in the add-on's database, never sent to Actual, never
  included in the summary endpoint, and masked on screen until you click
  into them.
- **Privacy mode** in Actual hides every dollar amount on the loan screens
  and in the sidebar list.
- **Backup files are plain JSON** and include your Details. Keep them
  somewhere private.

## Who can see your loans

- **Anyone who can log in to your Actual server through the proxy port.**
  Every request is checked against Actual's own login.
- With Actual's **multi-user (OpenID) login**, every user sees and can
  change every loan, whichever budgets they can open in Actual. The
  tracker has no users or permissions of its own.
- The **summary endpoint**, when on, answers anyone with the token. It's
  read-only and its token opens nothing else.

## Hardening checklist

- [ ] Use a long random `SUMMARY_TOKEN` (`openssl rand -hex 24`), or leave
      it empty.
- [ ] Send the summary token in the `Authorization` header, not `?token=`.
- [ ] Behind a Cloudflare Tunnel on the same machine, set
      `PROXY_PORT=127.0.0.1:5007` so only `cloudflared` reaches the port.
- [ ] Consider Cloudflare Access in front of the public name.
- [ ] Never commit `.env`, `data/`, `certs/` or `actual-data/`.
- [ ] Keep up to date: security fixes go into the latest release only.

## Reporting a vulnerability

**Please don't open a public issue.** Report it privately: open the
[Security tab](https://github.com/gismc123/AB-Asset-Tracker/security) of
the repository and click **Report a vulnerability**. Only the maintainer
can see the report.

Useful to include:

- what an attacker can do, and what they need first (network access to the
  proxy port, an Actual login, a summary token);
- the steps to reproduce, against a test Actual server with made-up data;
- the tracker version (or commit) and your Actual server version.

Please leave out real loan numbers, passwords, tokens and sync IDs.

This is a one-person project, so a reply can take a few days. Once a fix is
out, the report can be published with credit to you, if you'd like.

### What counts

- Reading or changing tracker data without a valid Actual login.
- Anything that makes the tracker write to an Actual budget.
- The summary token giving access to more than the read-only summary.
- Settings from `.env` (the Actual password, the summary token) leaking
  through the API, logs or the browser.

### What doesn't

- Anything that needs a valid Actual login: anyone who can log in to
  Actual can see and change every loan, by design.
- Problems in Actual Budget itself. Report those to the
  [Actual project](https://github.com/actualbudget/actual/security).
