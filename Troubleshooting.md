# Troubleshooting

Work down the list. None of these steps touch your budget.

## First, gather the facts

```sh
docker compose ps
docker compose logs asset-tracker-backend | grep asset-tracker
docker compose logs asset-tracker-proxy | tail -20
```

And in the browser: F12 → Console, look for `[asset-tracker]` lines.

## Containers

**`Bind for 0.0.0.0:5007 failed: port is already allocated`**
Something else is already using port 5007, often the add-on's own
containers from the other setup (A or B).
1. Make sure `.env` has the right `COMPOSE_FILE` for your setup, then run
   `docker compose up -d --remove-orphans`.
2. Still failing? See what holds the port:
   `docker ps --format '{{.Names}}\t{{.Ports}}' | grep 5007`. Stop that
   container, or set a different `PROXY_PORT` in `.env`.

**A second Actual container appeared (`...-actual-1`).**
`docker compose` ran setup B's file while you use setup A. Set
`COMPOSE_FILE=compose.existing-actual.yml` in `.env` and run
`docker compose up -d --remove-orphans`; the extra container is removed.
Your real Actual isn't affected. You can delete an empty `actual-data/`
folder.

**The backend keeps restarting.**
Check the backend log:

| Log says | Fix |
|---|---|
| *Missing required setting(s): ...* | Fill in the named settings in `.env`. On a fresh install (setup B) this is expected until step 6. |
| *... is not a known timezone* | Use a tz database name, e.g. `Europe/Berlin`. |
| *PORT must be ...* | Fix `BACKEND_PORT`. |
| *Authentication failed* | Check `ACTUAL_PASSWORD` and `ACTUAL_SERVER_URL`. |
| `self-signed certificate`, `unable to verify` | See [Certificates](Certificates#actual-uses-a-self-signed-certificate). |
| *out-of-sync*, migration or version errors | Your Actual is newer than the API package; see [Compatibility](Compatibility). |

## The Loans tab

**Loans is missing from the sidebar.**
1. Make sure you're on the proxy port (`:5007`), not Actual's (`:5006`).
   Through a Cloudflare Tunnel or reverse proxy, check that it points at
   port 5007.
2. Hard-reload the page (Ctrl+Shift+R / Cmd+Shift+R). Actual caches its
   page, and the first load after an update can be the old copy.
3. Make the window wider: Actual's mobile layout has no sidebar.
4. Open the browser console and look for `[asset-tracker]`:
   - *"Could not find a sidebar link to attach to"*: Actual changed its
     page layout. Actual itself is fine. Please
     [open an issue](https://github.com/gismc123/AB-Asset-Tracker/issues)
     with your Actual version and that line.
   - No `[asset-tracker]` lines at all: the script wasn't added. Check
     that the proxy is running (`docker compose ps`) and that
     `https://<this-machine>:5007/asset-tracker-addon/inject.js` loads.
5. Behind Cloudflare with **Rocket Loader** on: turn it off for this
   hostname.

**"Log in to Actual to see your loans."**
Log out of Actual and back in through the proxy port. The tracker uses the
same login.

**"Can't read from Actual right now"** on the loan screens.
The backend can't reach Actual. Check the backend log.
- `Authentication failed: network-failure`: the backend couldn't reach
  Actual at all. Check that Actual is running and that
  `ACTUAL_SERVER_URL` works from the backend container:
  ```sh
  docker compose exec asset-tracker-backend node -e "fetch(process.env.ACTUAL_SERVER_URL).then(r=>console.log(r.status)).catch(e=>console.log(e.message))"
  ```
- Right after a reboot, wait a minute: the backend keeps retrying, and each
  loan screen checks again when it loads, so the message only stays while
  Actual really can't be reached.
- Deleting `data/actual-cache/` and restarting the backend forces a fresh
  download of the budget; your loan data isn't affected.

## Cloudflare and reverse proxies

**`502 Bad Gateway` from Cloudflare.**
`cloudflared` can't reach the add-on.
- The tunnel's service type must match `PROXY_TLS`: `HTTP` with
  `PROXY_TLS=off`, `HTTPS` with **No TLS Verify** with `PROXY_TLS=on`.
- With `PROXY_PORT=127.0.0.1:5007`, `cloudflared` has to run on this same
  machine and use `localhost`. If it runs in Docker without host
  networking, or on another machine, set `PROXY_PORT=5007` and use this
  machine's network address.

**Actual says it needs HTTPS, or the page stays blank, on `http://<this-machine>:5007`.**
With `PROXY_TLS=off` the add-on serves plain HTTP, and Actual doesn't run
on plain `http://` addresses other than `localhost`. Open it through your
Cloudflare name, or set `PROXY_TLS=on` to use it at home too.

**Actual shows a 502 page through the proxy.**
Actual is down or still starting. Check `docker ps` and Actual's own logs.
Going straight to Actual's port tells you whether the problem is Actual or
the proxy.

## Numbers

**The numbers don't match my statement.**
Compare one month on the Schedule screen.
1. The rate is the **note rate**, not the APR.
2. The **interest method** matches your loan
   ([Interest Methods](Interest-Methods#which-one-is-my-loan)).
3. The **first payment date** and **loan open date** are right.
4. A one-cent split difference: use the P&I override or a penny offset.
5. Still off by cents every month: import the
   [lender's table](Importing-a-Lender-Table).
6. Changed the setup after reconciling? Locked months keep their old
   split until you [recalculate](Recalculating-Reconciled-Months).

**No transactions listed on Reconcile.**
- Pick the right **category** (the one the payment is booked to in Actual).
- Make sure Actual has synced the payment.
- Widen the search (60 days either side of the due date).
- A payment split across several categories won't match; keep the loan
  lines in one category.

**The cross-check says my balance differs.**
Usually a payment reconciled here but not split in Actual yet, or the
other way round. See [Cross-Check with Actual](Cross-Check-with-Actual).

**A banner says reconciled months would change.**
The setup or the math changed since they were locked. Review and decide;
see [Recalculating Reconciled Months](Recalculating-Reconciled-Months).

## Still stuck?

[Open an issue](https://github.com/gismc123/AB-Asset-Tracker/issues/new/choose)
with your Actual version, your setup (A or B), the steps, and any
`[asset-tracker]` line from the console and backend log. Remove anything
personal and use made-up numbers.
