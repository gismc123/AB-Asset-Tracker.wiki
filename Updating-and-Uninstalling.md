# Updating and Uninstalling

## Update the add-on

1. **Back up first.** Open **Loans**, click **Backup**, and **Download
   backup**. (Or use the [command line](Backup-and-Restore#from-the-command-line).)
2. From the `ab-asset-tracker` folder:
   ```sh
   git pull
   docker compose up -d --remove-orphans
   ```

That rebuilds whatever changed and restarts only the add-on (and, for setup
B, Actual if its image changed). `--remove-orphans` cleans up containers
left over from an older layout.

3. Hard-reload Actual in the browser (Ctrl+Shift+R / Cmd+Shift+R), so the
   new script loads.
4. Read the release notes. Some releases ask you to click **Recalculate**
   on a loan, when the math became more exact (see
   [Recalculating Reconciled Months](Recalculating-Reconciled-Months)).

### When an update changes the database

When an update changes the database layout, the tracker first saves a copy
of the old database next to it, named
`asset-tracker.sqlite.backup-v<N>-<time>`, and logs where it is. Nothing
you've reconciled changes. Delete the copy once you're happy.

### Go back to an earlier version

```sh
git checkout v0.2.2
docker compose up -d --remove-orphans
```

Going back across a release that changed the database layout needs the
`backup-v<N>` copy or a backup file from before the update. Return to the
latest with `git checkout main && git pull`.

### Pin a version

To stay on a release instead of following `main`:

```sh
git fetch --tags
git checkout v0.2.3
docker compose up -d --remove-orphans
```

## Updating Actual

- **Setup A:** update Actual the way you always have. The add-on doesn't
  need anything.
- **Setup B:**
  ```sh
  docker compose pull actual && docker compose up -d actual
  ```

After a big Actual release, reload the page once and check that Loans is
still in the sidebar. If the backend log shows *out-of-sync* or version
errors, see [Compatibility](Compatibility).

## Uninstall

From the `ab-asset-tracker` folder:

```sh
docker compose down --rmi local
```

That removes the add-on's containers and images. Your Actual server and
budget aren't affected. For setup B, Actual's own container stops too, and
its data stays in `actual-data/`.

- Keep `data/` if you might come back; otherwise delete the folder.
- With setup A, keep using Actual on its own port (5006) as before.
- If you pointed a Cloudflare Tunnel or reverse proxy at port 5007, point
  it back at Actual's port.
