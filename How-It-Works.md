# How It Works

```
 browser ──HTTPS──▶  asset-tracker-proxy (nginx) ──▶  Actual (stock image, untouched)
   (or a Cloudflare Tunnel / reverse proxy in front, with PROXY_TLS=off)
                         │
                         ├── /asset-tracker-addon/*  ─┐
                         └── /asset-tracker-api/*    ─┴─▶ asset-tracker-backend (Node) ──read-only──▶ Actual API
```

## 1. The proxy passes everything through

Every request goes to Actual as-is. The only change: on Actual's HTML
pages it adds one line just before `</head>`:

```html
<script src="/asset-tracker-addon/inject.js" defer></script>
```

The script is served from the same address as Actual, which Actual's own
security policy already allows.

The proxy also:

- serves HTTPS with its own or your certificate (`PROXY_TLS=on`), or plain
  HTTP for a tunnel (`PROXY_TLS=off`);
- passes `Host`, `X-Real-IP`, `X-Forwarded-For` and `X-Forwarded-Proto`
  to Actual, and keeps WebSockets working;
- asks Actual for uncompressed pages (so it can add the tag) and gzips
  responses itself.

## 2. The script finds the sidebar defensively

It looks for Actual's sidebar links by their addresses (`/schedules`,
then `/reports`, then `/budget`), copies one so the new item matches
Actual's look and theme, and inserts **Loans** right after it, with the
list of loans below. React redraws the sidebar often, so a watcher puts
them back when they disappear.

While Loans is open, Actual's own current link loses its highlight through
inline styles only, so account links keep their font and size, and
everything goes back when you leave.

## 3. The screens open beside the sidebar

Clicking Loans opens the screens inside Actual's window, in an isolated
layer (a *shadow root*), so Actual's styles and the tracker's can't
interfere. The address gets `#loans` added: Back closes the screens,
Forward reopens them, and a reload or bookmark opens them again. Clicking
any other sidebar item takes you back to Actual.

## 4. It fails quietly

If Actual's page changes so much that no sidebar link can be found, the
script adds nothing and logs one line to the browser console. Actual keeps
working exactly as before.

## 5. Who can see the data

The backend only answers requests that carry a valid Actual login. The
script reads the session token Actual's web app already keeps in your
browser, and the backend checks it with your Actual server
(`/account/validate`).

## 6. The backend reads, never writes

- It uses the official
  [`@actual-app/api`](https://actualbudget.org/docs/api/) to download a
  copy of your budget into `data/actual-cache/` and read categories,
  transactions, and balances of accounts you link.
- `src/server/actual.ts` is the only file that talks to the API, and its
  interface has no write methods.
- The tracker's own data (loans, setup, matches, assets) lives in
  `data/asset-tracker.sqlite`.
- At startup it connects in the background and keeps retrying for about
  15 minutes (5, 10, 15 seconds apart, up to a minute). After that, each
  request retries, and a loan screen waits up to 4 seconds for a fresh
  connection before reporting a problem.

## 7. The engine does the math

`src/engine` is pure TypeScript with no dependencies and no I/O. It builds
the schedule from the setup, applies locks, extras, skips, fees, PMI,
escrow and imported lender months, and works out equity, totals, what-if
and the effective rate. Everything is integer cents.

## Code layout

```
src/engine/      Amortization, interest, fees, extra payments, skips, PMI, reconciliation,
                 equity, assets, escrow, period totals, what-if, effective rate, lender's table
src/server/      Backend: config, read-only Actual adapter, SQLite store and migrations,
                 services, HTTP API, backup CLI
src/ui/          Loan screens (React), sidebar list, API client, styles, preview
src/inject/      The one script the proxy injects into Actual's page
proxy/           nginx image: TLS, pass-through, one-line injection
test/fixtures/   Databases in older schemas, for the migration tests
examples/        Made-up sample loans (cents)
scripts/         UI build, Docker-only npm wrapper
docs/            Screenshots, decisions, known limitations, roadmap
```

Design decisions and the reason for each are in
[docs/DECISIONS.md](https://github.com/gismc123/AB-Asset-Tracker/blob/main/docs/DECISIONS.md).
