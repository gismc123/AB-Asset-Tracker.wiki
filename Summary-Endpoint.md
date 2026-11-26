# Summary Endpoint

A read-only JSON endpoint for dashboards: a wall display, a home
automation panel, a MagicMirror module.

## Turn it on

It's **off** until you set a token:

```sh
openssl rand -hex 24
```

Put the output in `.env`, then apply it:

```ini
SUMMARY_TOKEN=paste-the-output-here
```

```sh
docker compose up -d
```

A token under 16 characters works but logs a warning.

## Call it

Send the token in the `Authorization` header:

```sh
# every loan that is set up and not archived
curl -k -H "Authorization: Bearer <SUMMARY_TOKEN>" "https://<this-machine>:5007/asset-tracker-api/v1/summary"

# one loan
curl -k -H "Authorization: Bearer <SUMMARY_TOKEN>" "https://<this-machine>:5007/asset-tracker-api/v1/summary?loan=2"
```

`-k` skips the certificate check for the add-on's self-signed certificate.
Drop it with a [real certificate](Certificates#use-a-real-certificate).

Loan ids are on the URL when a loan is open, and in the all-loans
response.

## All loans

```json
{ "version": 2, "asOf": "2025-10-12", "loans": [ { "id": 1, "nickname": "Mortgage", "...": "..." } ] }
```

Archived loans and loans not set up yet are left out.

## One loan

Example for the made-up car loan:

```json
{
  "version": 2,
  "id": 2,
  "nickname": "Hatchback",
  "type": "auto",
  "asOf": "2025-10-12",
  "paymentNumber": 6,
  "totalPayments": 60,
  "nextPayment": { "number": 7, "dueDate": "2025-10-10", "amount": 592.62, "daysUntil": -2 },
  "balance": 27439.32,
  "deferredBalance": 0,
  "pastDue": 0,
  "owed": 27439.32,
  "scheduledBalance": 27012.69,
  "percentPaid": 8.54,
  "asset": {
    "name": "Sample hatchback",
    "kind": "vehicle",
    "value": 32500,
    "valueAsOf": "2025-09-15",
    "valueSource": "Pricing guide",
    "valueEntered": true,
    "projectedValue": 32111.89
  },
  "equity": 5060.68,
  "equityPercent": 15.57,
  "payoff": { "amount": 27605.31, "source": "estimate", "asOf": "2025-10-12" },
  "payoffDate": "2030-03-10",
  "pmi": null
}
```

## Fields

| Field | Meaning |
|---|---|
| `version` | The contract version, currently `2`. |
| `id`, `nickname` | The loan. |
| `type` | `mortgage`, `auto`, `personal` or `student`. |
| `asOf` | Today, in the backend's `TZ`. |
| `paymentNumber` | The last **reconciled** payment. |
| `totalPayments` | Payments on the schedule. |
| `nextPayment` | `number`, `dueDate`, `amount`, `daysUntil` (negative when its due date has passed and it isn't reconciled yet). |
| `balance` | After the last reconciled payment, less any [extra payment](Extra-Payments) of its own already made since. |
| `deferredBalance`, `pastDue` | From [skipped payments](Skipping-a-Payment). |
| `owed` | `balance` + `deferredBalance` + `pastDue`. |
| `scheduledBalance` | What the schedule expects by today. |
| `percentPaid` | Of the original amount. |
| `asset` | `name`, `kind` (`home`, `vehicle`, `other`), `value`, `valueAsOf`, `valueSource`, `valueEntered`, `projectedValue`. `null` for a loan without an asset. |
| `equity`, `equityPercent` | The asset's latest value minus `owed`. `null` without an asset. |
| `payoff` | `amount`, `source` (`quote` while your lender's payoff quote is good, else `estimate`), `asOf` (the quote's good-through date, or today). |
| `payoffDate` | The last payment's due date. |
| `pmi` | `null` unless the loan has PMI. See below. |

Money is in **dollars** and dates are `YYYY-MM-DD`.

### `pmi`

For a mortgage with PMI: `active`, `monthly`, `dropDate`,
`paymentsUntilDrop`, `daysUntilDrop`, `requestRemovalDate`,
`automaticRemovalDate` and `removalRule`. With `removalRule`
`"untilRemoved"` and no removal recorded, `dropDate`, `paymentsUntilDrop`
and `daysUntilDrop` are `null`: PMI stays until it's removed.

### Value from an Actual account

When the asset's value comes from a linked Actual account, `valueSource`
is `"Actual account"` and `valueAsOf` is the day its balance was read. The
account's name isn't included. If Actual can't be read, the last balance
read (or the latest value entered in the tracker) is used, so the endpoint
keeps answering.

## Rules

- **Read-only.** It never changes anything.
- **Its token opens nothing else.** It can't be used for the rest of the
  API.
- **Loan details** (servicer, account numbers, notes) are never included.
- **One shared token** for every dashboard. To change it, edit
  `SUMMARY_TOKEN` and run `docker compose up -d`.
- **It's a public contract.** Fields may be added; none is renamed or
  removed without bumping `version`.
- **The `?token=<SUMMARY_TOKEN>` query form is deprecated.** It still
  works, but query strings end up in logs and browser history. Those
  responses carry a `Deprecation: true` header, and the backend logs a
  warning once. Use the header.

## Behind a Cloudflare Tunnel

The endpoint is reachable on the public name too once `SUMMARY_TOKEN` is
set, so use a long random token. A dashboard at home should call the
add-on on your network instead (`http://192.0.2.10:5007/...` with
`PROXY_TLS=off`); Cloudflare Access would block it on the public name.

## Example: Home Assistant REST sensor

```yaml
sensor:
  - platform: rest
    name: Mortgage equity
    resource: https://192.0.2.10:5007/asset-tracker-api/v1/summary?loan=1
    headers:
      Authorization: !secret asset_tracker_bearer   # "Bearer <SUMMARY_TOKEN>"
    verify_ssl: false
    value_template: "{{ value_json.equity }}"
    unit_of_measurement: "$"
    json_attributes:
      - owed
      - percentPaid
      - payoffDate
      - nextPayment
    scan_interval: 3600
```

## Example: a shell one-liner with `jq`

```sh
curl -sk -H "Authorization: Bearer $SUMMARY_TOKEN" \
  https://192.0.2.10:5007/asset-tracker-api/v1/summary \
  | jq -r '.loans[] | "\(.nickname): owe \(.owed), equity \(.equity // "n/a")"'
```
