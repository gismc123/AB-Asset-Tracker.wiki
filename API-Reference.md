# API Reference

The backend's HTTP API, used by the Loans screens. Most people never call
it directly; for dashboards use the [Summary Endpoint](Summary-Endpoint).

> This API is internal to the UI and can change between releases. Only the
> summary endpoint is a public contract.

## Basics

- Everything is under `/asset-tracker-api`, on the add-on's port.
- **Authentication:** all routes except `health` and `v1/summary` need the
  `x-actual-token` header of a logged-in Actual session. The backend checks
  it with your Actual server (`/account/validate`).
- **Money is in cents** (integers). Dates are `YYYY-MM-DD`.
- Request bodies are JSON, limited to 100 KB (restore accepts up to 50 MB,
  parsed after the login check).
- A failed connection to Actual is a `503`, retried on the next request.
  Conflicts (an action that can't apply, e.g. escrow on a loan without it)
  are `409`.

## Routes

| Method & path | Purpose |
|---|---|
| `GET /health` | Liveness, and whether Actual is connected (no error text; that's in the loan state) |
| `GET /v1/summary[?loan=<id>]` | Read-only dashboard summary (own token) |
| `GET /categories` | Actual's category groups |
| `GET /accounts` | Actual's accounts (id, name, off budget, closed), to link one |
| `GET /loans` | Every loan with what it owes, its equity and next payment |
| `POST /loans` | `{ nickname, type, setup?, asset?, categoryId? }`: add a loan (`type`: mortgage, auto, personal or student) |
| `PATCH /loans/:loanId` | `{ nickname?, type?, archived? }` |
| `POST /loans/:loanId/archive`, `/unarchive` | Hide or show a loan |
| `DELETE /loans/:loanId?confirm=<nickname>[&keepAsset=1]` | Delete a loan and its records (its asset too, unless `keepAsset`) |
| `GET /loans/:loanId/state` | Setup, schedule with statuses, summary, equity, periods, escrow, asset, details, `recalculation` |
| `PUT /loans/:loanId/setup` | Save the loan setup |
| `PUT /loans/:loanId/settings` | `{ categoryId, balanceAccountId? }`: the loan's Actual category, and an Actual account to cross-check the balance with (only changed when sent) |
| `GET /loans/:loanId/months/:n/candidates?categoryId=&wide=1` | Transactions near payment *n*'s due date |
| `POST /loans/:loanId/months/:n/match` | `{ transactionId }` → paid, or flagged with suggestions |
| `POST /loans/:loanId/months/:n/resolve` | `{ resolution: rounding\|escrow\|pmi\|extraPrincipal, standing? }` |
| `POST /loans/:loanId/months/:n/unmatch` | Undo a match and the adjustments it created |
| `POST /loans/:loanId/recalculate` | Work out every reconciled month again with today's setup and lock the new amounts (409 when a month can't be) |
| `PUT /loans/:loanId/months/:n/offset` | `{ amount }`, manual penny offset (±100) |
| `POST /loans/:loanId/months/:n/skip` | `{ mode: catchUp\|capitalize\|defer }` |
| `POST /loans/:loanId/months/:n/unskip` | Undo a skip |
| `PUT /loans/:loanId/months/:n/catch-up` | `{ fromPayment, months }`: plan to pay back missed payment *n* |
| `DELETE /loans/:loanId/months/:n/catch-up` | Remove that plan |
| `POST /loans/:loanId/extra-payments` | `{ transactionId, payment, categoryId? }` or `{ date, amount, note? }`: extra principal paid on its own |
| `DELETE /loans/:loanId/extra-payments/:id` | Remove one extra payment |
| `POST /loans/:loanId/what-if` | `{ monthlyExtra?, lumpSum?: { date, amount }, dates? }`: compare with the real schedule. Saves nothing |
| `POST /loans/:loanId/standing-extra` | `{ amount }`: pay this much more from the next unpaid payment on |
| `DELETE /loans/:loanId/standing-extra/:id` | Remove a standing extra set that way |
| `POST /loans/:loanId/bank-schedule/preview` | `{ rows }`: what importing the lender's table would do. Saves nothing |
| `PUT /loans/:loanId/bank-schedule` | `{ rows }`: save months from the lender's table (replaces the same months) |
| `DELETE /loans/:loanId/bank-schedule[/:n]` | Remove one imported month, or all |
| `PUT /loans/:loanId/pmi/removal` | `{ fromPayment }`: PMI stopped from this payment on (replaces an earlier record) |
| `DELETE /loans/:loanId/pmi/removal` | Remove that record |
| `POST /loans/:loanId/escrow/entries` | `{ date, kind, amount, note }`: an escrow bill or deposit |
| `DELETE /loans/:loanId/escrow/entries/:id` | Remove an escrow entry |
| `PUT /loans/:loanId/details` | `{ fields, custom }`: save loan details |
| `GET /assets` | Every asset with its values |
| `POST /assets` | `{ name, kind, originalValue, valueTrend?, trendRatePercent?, acquiredDate?, actualAccountId?, loanId? }` |
| `PATCH /assets/:assetId` | Change any of those fields |
| `DELETE /assets/:assetId` | Remove an asset and its values |
| `POST /assets/:assetId/values` | `{ date, value, source }`: add a value |
| `DELETE /assets/:assetId/values/:valueId` | Remove a value |
| `GET /backup` | Everything in the tracker as a backup file (JSON attachment) |
| `POST /restore?confirm=replace` | Body: a backup file. Replaces everything, after saving a copy of the database |

## Enumerations

| Field | Values |
|---|---|
| Loan `type` | `mortgage`, `auto`, `personal`, `student` |
| `interestMethod` | `monthly`, `daily` |
| `pmiRemovalRule` | `auto78Scheduled`, `auto78Actual`, `request80`, `untilRemoved` |
| Skip `mode` | `catchUp`, `capitalize`, `defer` |
| `resolution` | `rounding`, `escrow`, `pmi`, `extraPrincipal` |
| Asset `kind` | `home`, `vehicle`, `other` |
| `valueTrend` | `manual`, `depreciating`, `appreciating` |
| Escrow `kind` | `propertyTax`, `homeownersInsurance`, `floodInsurance`, `hoa`, `otherDisbursement`, `refund`, `deposit` |

## Example: add a car loan

The body below is
[`examples/sample-car-loan.json`](https://github.com/gismc123/AB-Asset-Tracker/blob/main/examples/sample-car-loan.json)
(made-up numbers, money in cents):

```json
{
  "nickname": "Hatchback",
  "type": "auto",
  "setup": {
    "originalAmount": 3000000,
    "annualRatePercent": 6.9,
    "termYears": 5,
    "termMonths": 60,
    "openDate": "2025-03-10",
    "firstPaymentDate": "2025-04-10",
    "paymentDay": 10,
    "piPaymentOverride": null,
    "originalHomeValue": 0,
    "pmiMonthly": 0,
    "pmiStartDate": null,
    "pmiRemovalRule": "auto78Scheduled",
    "escrowMonthly": 0,
    "extraPrincipal": 0,
    "modules": { "pmi": false, "escrow": false },
    "interestMethod": "daily",
    "downPayment": 600000,
    "fees": [{ "label": "Processing fee", "amount": 29900, "financed": false }]
  },
  "asset": {
    "name": "Sample hatchback",
    "kind": "vehicle",
    "originalValue": 3600000,
    "valueTrend": "depreciating",
    "trendRatePercent": 15,
    "acquiredDate": "2025-03-10"
  }
}
```

The token comes from a logged-in Actual session in your browser, which is
why the UI, not a script, is the normal way in. Scripts should use the
[summary endpoint](Summary-Endpoint) or the
[backup command line](Backup-and-Restore#from-the-command-line).
