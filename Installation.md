# Installation

About 10 minutes. You only do this once.

## Before you start

You need:

- [ ] A Linux, macOS or Windows machine (a Raspberry Pi works) with
      **Docker** and the **Compose plugin**. Check with `docker compose version`.
- [ ] **git**. Check with `git --version`.
- [ ] Your **Actual server password**, the one on Actual's login screen.
- [ ] Your budget's **Sync ID**: in Actual, *Settings → Show advanced
      settings → Sync ID*. (On a fresh install you get it in step 6.)

## Pick your setup

| | Setup | Pick it if | Compose file |
|---|---|---|---|
| **A** | **Existing Actual** | You already run Actual on this machine, for example from its own Docker container on port 5006. Most people. Your Actual container isn't touched. | `compose.existing-actual.yml` |
| **B** | **Fresh install** | You don't run Actual yet. This starts Actual and the add-on together. | `docker-compose.yml` |

Reach Actual through a **Cloudflare Tunnel** or your own HTTPS reverse
proxy? Pick A or B as usual, and read
[Cloudflare Tunnel and Reverse Proxies](Cloudflare-Tunnel-and-Reverse-Proxies)
before step 3.

## Step 1: Download

```sh
git clone https://github.com/gismc123/AB-Asset-Tracker.git ab-asset-tracker
cd ab-asset-tracker
```

> **Folder name matters.** Docker Compose names the containers after the
> folder. Two clones with the same folder name would replace each other's
> containers. For a second install (a second budget, a test), use a
> different folder name and a different `PROXY_PORT`.

## Step 2: Create your settings file

```sh
cp .env.example .env
mkdir -p data certs
```

`.env` is gitignored, so your password never ends up in the repository.

## Step 3: Fill in `.env`

Open `.env` in any editor (for example `nano .env`) and set these lines.
Leave everything else as it is.

### Setup A (existing Actual)

For an Actual on the same machine on port 5006:

```ini
COMPOSE_FILE=compose.existing-actual.yml
ACTUAL_SERVER_URL=https://actual:5006
ACTUAL_UPSTREAM=https://actual:5006
ACTUAL_PASSWORD=your-actual-server-password
ACTUAL_SYNC_ID=your-budget-sync-id
TZ=Europe/Berlin
```

- Write `http://` instead of `https://` in both URLs if your Actual uses
  plain HTTP.
- Keep the host name `actual`: inside the containers it means "this
  machine" (the compose file maps it to the host).
- If Actual runs on another machine, use its address instead, for example
  `https://192.0.2.10:5006`.
- If Actual uses a self-signed certificate, see
  [Certificates: Actual uses a self-signed certificate](Certificates#actual-uses-a-self-signed-certificate).

### Setup B (fresh install)

```ini
COMPOSE_FILE=docker-compose.yml
ACTUAL_SERVER_URL=http://actual:5006
ACTUAL_UPSTREAM=http://actual:5006
TZ=Europe/Berlin
```

Leave `ACTUAL_PASSWORD` and `ACTUAL_SYNC_ID` empty for now; you fill them
in at step 6. Also create the folder for Actual's data:

```sh
mkdir -p actual-data
```

### About `TZ` and `COMPOSE_FILE`

- `TZ` is your timezone as a
  [tz database name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones),
  for example `America/Denver` or `Europe/Berlin`. It decides what "today"
  is for the schedule. An invalid name stops the backend with a clear
  message.
- `COMPOSE_FILE` tells Docker Compose which setup you chose, so every
  command from here on is plain `docker compose`, with no `-f` flag.

All settings are listed in the [Configuration Reference](Configuration-Reference).

## Step 4: Start it

```sh
docker compose up -d
```

The first start builds two small images, which takes a few minutes (longer
on a Raspberry Pi). Later starts take seconds.

## Step 5: Open it

Open **`https://<this-machine>:5007`** in your browser. That's port
**5007**, the add-on's port, not Actual's 5006.

Your browser warns about the certificate the first time, because the
add-on made its own. Accept it to continue, or
[use a real certificate](Certificates#use-a-real-certificate).

Behind a Cloudflare Tunnel or your own HTTPS proxy, open your public name
instead (for example `https://budget.example.com`), once the tunnel points
at port 5007.

Log in to Actual as usual. **Loans** appears in the sidebar (for setup B,
once you've finished step 6).

## Step 6 (setup B only): Create your budget, then connect the tracker

1. In the page from step 5, set your Actual password and create (or
   import) your budget, as on any new Actual server.
2. Copy the Sync ID (*Settings → Show advanced settings → Sync ID*).
3. Put the password and Sync ID in `.env`:
   ```ini
   ACTUAL_PASSWORD=the-password-you-just-set
   ACTUAL_SYNC_ID=the-sync-id-you-copied
   ```
4. Run `docker compose up -d` again.

Until then, `asset-tracker-backend` keeps restarting and its log says
`Missing required setting(s): ACTUAL_PASSWORD, ACTUAL_SYNC_ID`. That's
expected; it starts properly once both are filled in.

## Step 7: Check it worked

```sh
docker compose ps
docker compose logs asset-tracker-backend | grep asset-tracker
```

- `docker compose ps` should show `asset-tracker-backend` as *healthy* and
  `asset-tracker-proxy` as *running*.
- The log should end with
  `[asset-tracker] connected to Actual and loaded the budget`.

If it doesn't, the log line above it says what's wrong; see
[Troubleshooting](Troubleshooting).

> After a reboot the backend may start before Actual is listening. That's
> fine: it keeps retrying in the background for about 15 minutes, and each
> loan screen checks again when it loads.

## Step 8: Add your first loan

Click **Loans** in Actual's sidebar. The welcome screen asks what kind of
loan to add, then shows only the fields that kind needs.

![The first-run welcome screen](https://raw.githubusercontent.com/gismc123/AB-Asset-Tracker/main/docs/screenshots/first-run.png)

Have your loan paperwork or a recent statement at hand, and continue with
[Adding a Loan](Adding-a-Loan). Already paying on it for a while? See
[Loans Already Under Way](Loans-Already-Under-Way).

## What's running

| Container | What it does |
|---|---|
| `asset-tracker-proxy` | nginx on port 5007. Passes everything to Actual and adds one script tag to Actual's pages. |
| `asset-tracker-backend` | Node. Reads your budget through the official Actual API and keeps the tracker's own data in `data/asset-tracker.sqlite`. |
| `actual` (setup B only) | The stock Actual server image. |

## Next

- [Updating and Uninstalling](Updating-and-Uninstalling)
- [Backup and Restore](Backup-and-Restore): set up a nightly backup now.
