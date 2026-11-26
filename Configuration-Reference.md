# Configuration Reference

All settings live in `.env` in the `ab-asset-tracker` folder.
`.env.example` documents each one. `.env` is gitignored, so it never ends
up in the repository.

The backend checks its settings at startup and **stops with a message
naming anything missing or invalid**. After changing `.env`, run:

```sh
docker compose up -d
```

## Settings

| Setting | Required | Default | What it is |
|---|---|---|---|
| `COMPOSE_FILE` | **yes** | `compose.existing-actual.yml` | Which setup: `compose.existing-actual.yml` (A, existing Actual) or `docker-compose.yml` (B, fresh install). |
| `ACTUAL_SERVER_URL` | **yes** | none | How the backend reaches Actual **from inside Docker**. |
| `ACTUAL_UPSTREAM` | **yes** | none | Where the proxy sends normal Actual traffic. Almost always the same as `ACTUAL_SERVER_URL`. |
| `ACTUAL_PASSWORD` | **yes** | none | Your Actual server password. |
| `ACTUAL_SYNC_ID` | **yes** | none | Which budget to read (*Settings → Show advanced settings → Sync ID*). |
| `ACTUAL_BUDGET_PASSWORD` | no | empty | Only if the budget uses end-to-end encryption. |
| `ACTUAL_CA_CERT` | no | empty | Path *inside the backend container* to Actual's certificate, if it's self-signed. See [Certificates](Certificates#actual-uses-a-self-signed-certificate). |
| `PROXY_PORT` | no | `5007` | The port you open in the browser. Prefix an address to listen only there, e.g. `127.0.0.1:5007`. |
| `PROXY_TLS` | no | `on` | `off` serves plain HTTP, for a [Cloudflare Tunnel or reverse proxy](Cloudflare-Tunnel-and-Reverse-Proxies) that handles HTTPS. |
| `ACTUAL_CERT_DIR` | no | `./certs` | Host folder with the proxy's certificate and key (and Actual's CA cert, if any). Mounted at `/certs`. |
| `TLS_CERT_FILE` / `TLS_KEY_FILE` | no | `tls.crt` / `tls.key` | File names of the proxy's certificate and key inside `ACTUAL_CERT_DIR`. |
| `ACTUAL_DATA_DIR` | no | `./actual-data` | Setup B only: where Actual stores its data. |
| `ACTUAL_IMAGE` | no | `docker.io/actualbudget/actual-server:latest` | Setup B only: which Actual image to run. Pin a tag (e.g. `docker.io/actualbudget/actual-server:26.10.0`) to update on your own schedule. |
| `BACKEND_PORT` | no | `3100` | Port the backend listens on inside the Docker network. Only change it if 3100 clashes; the proxy follows automatically. |
| `SUMMARY_TOKEN` | no | empty (off) | Turns on the [read-only summary endpoint](Summary-Endpoint). Use a long random value, e.g. `openssl rand -hex 24`. Under 16 characters logs a warning. |
| `TZ` | no | `Etc/UTC` | Your timezone as a tz database name, used to decide what "today" is. |

There are intentionally **no defaults for the Actual connection**: the
backend refuses to start if `ACTUAL_SERVER_URL` or `ACTUAL_PASSWORD` is
empty. While you're trying the tracker out, point them at a test Actual.

## Example `.env` files

### Setup A, Actual on this machine over HTTPS with its own self-signed certificate

```ini
COMPOSE_FILE=compose.existing-actual.yml
ACTUAL_SERVER_URL=https://actual:5006
ACTUAL_UPSTREAM=https://actual:5006
ACTUAL_PASSWORD=your-actual-server-password
ACTUAL_SYNC_ID=your-budget-sync-id
ACTUAL_CA_CERT=/certs/actual-ca.crt
TZ=America/Denver
```

### Setup A, Actual on another machine, behind a Cloudflare Tunnel on this machine

```ini
COMPOSE_FILE=compose.existing-actual.yml
ACTUAL_SERVER_URL=http://192.0.2.10:5006
ACTUAL_UPSTREAM=http://192.0.2.10:5006
ACTUAL_PASSWORD=your-actual-server-password
ACTUAL_SYNC_ID=your-budget-sync-id
PROXY_TLS=off
PROXY_PORT=127.0.0.1:5007
TZ=Europe/Berlin
```

### Setup B, pinned Actual version, dashboard enabled, a real certificate

```ini
COMPOSE_FILE=docker-compose.yml
ACTUAL_SERVER_URL=http://actual:5006
ACTUAL_UPSTREAM=http://actual:5006
ACTUAL_PASSWORD=the-password-you-set
ACTUAL_SYNC_ID=the-sync-id-you-copied
ACTUAL_IMAGE=docker.io/actualbudget/actual-server:26.10.0
TLS_CERT_FILE=fullchain.pem
TLS_KEY_FILE=privkey.pem
SUMMARY_TOKEN=paste-the-output-of-openssl-rand-hex-24
TZ=Etc/UTC
```

## Files in `data/`

| File | What it is |
|---|---|
| `asset-tracker.sqlite` | Loans, setup, reconciliation, assets. **Back this up.** |
| `*.sqlite.backup-v<N>-<time>` | A copy made automatically before an update changed the database layout. Safe to delete once you're happy. |
| `*.sqlite.backup-before-restore-<time>` | The data a restore replaced, saved just before it. Safe to delete once you're happy. |
| `actual-cache/` | A local copy of the budget the tracker downloads from Actual. Safe to delete; it's downloaded again. |

## Folders never to commit

`.env`, `data/`, `certs/` and `actual-data/` are all in `.gitignore`.
Never force-add them.

## Compose files

| File | Used by | Contains |
|---|---|---|
| `compose.existing-actual.yml` | Setup A | The add-on services, with the host name `actual` mapped to this machine |
| `docker-compose.yml` | Setup B | Stock Actual plus the add-on services |
| `compose.addon.yml` | Both | The two add-on services, included by the files above |

The add-on services use `pull_policy: build`, so `docker compose up -d`
after `git pull` rebuilds what changed and never tries to pull them from a
registry.
