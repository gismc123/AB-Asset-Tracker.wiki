# Compatibility

| Component | Tested with |
|---|---|
| Actual server | `actualbudget/actual-server` **26.10.0** |
| `@actual-app/api` | **26.10.0** (pinned in `package.json`) |
| Node.js (backend image) | 22 (`node:22-bookworm-slim`) |
| nginx (proxy image) | 1.27 (`nginx:1.27-alpine`) |
| Browsers | Current Chrome, Firefox and Safari (desktop layout) |
| Hardware | ARM64 (developed and tested on a Raspberry Pi); CI builds the images on x86-64 |

## Not supported

- **The Actual desktop app** (untested). It shows its own built-in copy of
  Actual, which never passes through the add-on, so it has no Loans tab.
- **Actual's mobile layout** (phones, narrow windows). It has no sidebar.
- **Hosted Actual services** where you can't run your own containers.

## Keep the API package in step with Actual

Keep `@actual-app/api` on the same version as your Actual server. If a
newer Actual gives *"out-of-sync"*, migration or version errors in the
backend log:

1. Find your Actual's version at the bottom of Actual's login screen.
2. Set `@actual-app/api` in `package.json` to that version.
3. Install and rebuild. Without Node on the machine, use the Docker
   wrapper:
   ```sh
   ./scripts/npm.sh install
   docker compose up -d
   ```

## When Actual changes its page

The sidebar item depends on Actual's page markup. The script looks for
Actual's sidebar links by their addresses (`/schedules`, then `/reports`,
then `/budget`). If a big Actual update changes them so much that none can
be found, Loans doesn't appear, and the browser console shows one
`[asset-tracker] Could not find a sidebar link to attach to` line. Actual
keeps working either way. Please
[open an issue](https://github.com/gismc123/AB-Asset-Tracker/issues) with
your Actual version.
