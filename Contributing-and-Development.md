# Contributing and Development

Bug reports, fixes and small features are all welcome. For anything large
(a new loan type, a new screen, a change to the database or the summary
endpoint), please **open an issue first** so we can agree on the shape
before you spend time on it.

## Ground rules

| Rule | Why |
|---|---|
| **Read-only toward Actual.** Nothing may create, change or delete anything in a budget. `src/server/actual.ts` is the only file that talks to `@actual-app/api`, and its interface has no write methods. Keep it that way. | People trust it with their budget. |
| **Money is integer cents** everywhere: in the engine, the database and the API. Convert to dollars only for display and in the public summary. | Floating-point dollars drift by cents. |
| **The engine stays pure.** `src/engine` has no dependencies and no I/O. Every behavior change there comes with a unit test. | The math must be provable to the cent. |
| **Made-up numbers only.** Tests, fixtures, screenshots, examples and issues must never contain real loan numbers, account numbers, names, addresses, sync IDs, passwords or tokens. | It's a public repository. |
| **Never commit** `.env`, `data/`, `certs/` or `actual-data/`. They're in `.gitignore`; don't force-add them. | Secrets and personal data. |
| **Database changes are migrations.** Add a new numbered entry to `src/server/migrations.ts`; never edit one that has shipped. Migrations must be idempotent, and a test should prove existing data comes through unchanged. | Upgrades must never lose or change data. |
| **The summary endpoint is a public contract.** Add fields freely, but never rename or remove one without bumping its `version`. | Dashboards depend on it. |
| **Locks are facts.** A reconciled month never changes without the user choosing to recalculate. | It's what the user agreed with their bank. |

## Getting set up

You need Node 22.12+, or only Docker: `./scripts/npm.sh` runs every npm
command inside the official Node image (handy on a Raspberry Pi).

```sh
npm install
npm test             # unit and backend tests (no real Actual needed)
npm run typecheck
npm run build        # dist/server and dist/ui
```

Docker only:

```sh
./scripts/npm.sh install
./scripts/npm.sh test
./scripts/npm.sh run build
```

## Preview the screens without Actual

After a build, open `dist/ui/preview.html` in a browser. It runs the real
components against an in-memory mock with four made-up loans and a mock
sidebar. Add:

| Query | Shows |
|---|---|
| `?theme=dark` | The dark theme |
| `?empty` | The first-run screen |
| `?privacy` | Privacy mode |
| `?loan=2` | A specific loan |

Screenshots in `docs/screenshots` are made from this page with Playwright
at 1360 px wide.

## Tests

- **No real Actual server or data.** Backend tests run against an
  in-memory database and a fake Actual source (`src/server/testing.ts`).
- **Migration tests** load databases in older schemas (`test/fixtures`)
  and check every loan still matches its numbers exactly.
- **Worked-by-hand tests** pin daily interest, extras, skips and fees to
  the cent.

## Trying it against Actual

Point `.env` at a **test** Actual server with a throwaway budget, set
`COMPOSE_FILE` for your setup, then `docker compose up -d`.

To test a fresh clone next to a working install, clone into a
**differently named folder** (the same folder name means the same Compose
project, which replaces the running containers) and use another
`PROXY_PORT`, for example 5017.

## Making a change

1. Branch from `main`.
2. Keep commits small and focused, with a message that says what changed
   and why.
3. Run `npm test`, `npm run typecheck` and `npm run build` before you push.
   CI runs the same checks, and builds both Docker images, on every pull
   request.
4. If the change is visible, include a screenshot from the preview page.
5. Update the docs when behavior, settings or the API change: the README,
   and the pages in `docs/`.

Write user-facing text in plain, short sentences. Avoid jargon where an
everyday word works, and say what the user should do next when something
goes wrong.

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

See also [How It Works](How-It-Works), the [API Reference](API-Reference),
and the decision log in
[docs/DECISIONS.md](https://github.com/gismc123/AB-Asset-Tracker/blob/main/docs/DECISIONS.md).

## Reporting bugs

Use the **Bug report** issue template. The most useful details are your
Actual version, which setup you use (existing Actual or bundled), the
steps to reproduce, and any `[asset-tracker]` line from the browser
console. Please remove anything personal from logs and screenshots first.

## Security

Found a way to read loan data without an Actual login, or to make the
tracker write to a budget? Don't open a public issue; see
[Security and Privacy](Security-and-Privacy).
