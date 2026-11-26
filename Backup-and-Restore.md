# Backup and Restore

Click **Backup** at the end of the loan tabs (on a fresh install, use
*Restore a backup* under the welcome form).

## Download a backup

**Download backup** saves everything in the tracker as one file, named
like `ab-asset-tracker-backup-2026-10-28.json`:

- every loan (archived ones too) with its setup, category, reconciled
  months, skips, catch-up plans, extra payments, months imported from the
  lender's table, escrow entries and details;
- every asset with its value history;
- links to Actual accounts, kept as account ids.

## Restore

1. **Restore** loads a backup file.
2. You see what's in it (when it was made, which loans) **before anything
   changes**.
3. **Replace with this backup** swaps it in.

Rules:

- **Restoring replaces everything** in the tracker. It doesn't merge.
- **First a copy of the current database** is saved in `data/` as
  `asset-tracker.sqlite.backup-before-restore-<time>` (skipped when the
  tracker is still empty).
- **The whole file is checked first** (columns, constraints, references).
  A bad file changes nothing.
- **A backup from an older version restores into a newer one**; it's
  upgraded on the way in.
- **Loans keep their ids**, so a dashboard using `?loan=<id>` keeps working
  after you move to a new install.

## What a backup doesn't include

- **Your Actual budget.** Back it up in Actual: *Settings → Export data*.
- **Your `.env` settings and passwords.**

The file is plain JSON and holds what you typed under Details, such as
loan and policy numbers, so **keep it somewhere private**.

## Moving to a new machine

1. Download a backup.
2. [Install](Installation) the tracker on the new machine.
3. Open it, click *Restore a backup*, and pick the file.

## From the command line

For scripts or a nightly backup, run these from the `ab-asset-tracker`
folder while the tracker is running:

```sh
# Back up
docker compose exec -T -u node asset-tracker-backend node dist/server/backup-cli.js export > tracker-backup.json

# Restore (replaces everything, after saving a copy of the current database)
docker compose exec -T -u node asset-tracker-backend node dist/server/backup-cli.js import < tracker-backup.json
```

### Nightly backup with cron

Create the folder first (`mkdir backups`), then `crontab -e`:

```
15 2 * * * cd /path/to/ab-asset-tracker && docker compose exec -T -u node asset-tracker-backend node dist/server/backup-cli.js export > backups/tracker-$(date +\%F).json
```

To keep only the last 30:

```
30 2 * * * find /path/to/ab-asset-tracker/backups -name 'tracker-*.json' -mtime +30 -delete
```

## Copying the data folder instead

You can also copy the whole `data/` folder. Stop the backend first so the
database is quiet:

```sh
docker compose stop asset-tracker-backend
cp -r data /somewhere/safe/tracker-backup
docker compose start asset-tracker-backend
```

To restore that copy, stop the backend, replace `data/` with it, and start
it again.

## Undoing a restore

1. `docker compose stop asset-tracker-backend`
2. Move your database (`asset-tracker.sqlite`, plus any `-wal` and `-shm`
   files beside it) out of `data/`.
3. Copy the `.backup-before-restore-...` file in under the name
   `asset-tracker.sqlite`.
4. `docker compose start asset-tracker-backend`

Delete these copies once you're happy.
