# Backup and Restore

Backups are admin-only and live under **Settings → Data Management → Backup & Restore**. To get there: sign in as an admin, open your user menu (avatar / username, top-right) → **Settings** → **Data Management** tab, then find the **Backup & Restore** section.

A backup is one `.zip` file containing everything Nommable needs to rebuild your data:

- `manifest.json` — format version, app version, created-at time, entity counts, and schema version.
- `database.db` — a consistent snapshot of the database (taken with a proper database backup, never a raw copy of the live file).
- `uploads/` — the full uploads tree (recipe photos and other uploaded files).

## Download a backup

1. In **Backup & Restore**, click **Download backup**.
2. Save the file somewhere safe — outside the server if you can (your computer, a cloud drive, or another backup location). The filename looks like `nommable-backup-<timestamp>.zip`.
3. You will see "Backup downloaded — store it somewhere safe."

Back up regularly, and especially before updating or making big changes. The **System** tab (Settings → System) shows the **Last backup** time so you can check how fresh your latest backup is.

## Restore from a backup

Restoring **replaces all current data** — recipes, pantry, plans, lists, and users — with the backup's contents. Read the preview carefully before confirming.

1. In **Backup & Restore**, under **Restore from a backup file**, click **Choose backup file…** and pick a `.zip` backup (restore files must be `.zip`).
2. Click **Upload & preview**. The file is validated, but **nothing is changed yet**.
3. Read the preview. It shows the backup's date and app version ("Backup from <date> (app vX.Y.Z) — this is what will be restored") and counts: **Recipes**, **Images**, **Users**, **Meal plans**, **Shopping lists**, **Pantry items**, **Batch plans**, and **Upload files**.
4. If validation fails, you will see "Backup validation failed: …" and the restore stops there — your current data is untouched. Common reasons: a backup from a newer app version (rejected for schema compatibility), counts that don't match the backup database, or an archive that isn't a valid Nommable backup.
5. If the preview looks right, check the confirmation box: **"I understand this replaces all current data (recipes, pantry, plans, lists, users) with the backup. A safety backup of the current data is written first."**
6. Click **Confirm restore**. The button shows **Applying…**, then **Restarting server…**.

### What happens on confirm

1. The server first writes a **safety backup** of your current data to `/data/backups/safety-<timestamp>.zip`, so the pre-restore state is recoverable.
2. It swaps in the restored database and uploads, then restarts on the restored data.
3. The page shows "Restore applied — waiting for the server to restart on the restored data…" and polls until the server answers again (up to about 2 minutes).
4. When the server is back, you will see "Restore complete — the server is back on the restored data." Click **Reload the page** to continue.

If the server hasn't come back after about 2 minutes, the page tells you to check the container status in Portainer — the restore may still be applying.

## Limits and safety checks

- Restore uploads are capped at **1 GiB** and must be a single `.zip` file.
- Backups are validated before anything is applied: manifest version and shape, schema compatibility (a backup from a newer app version is rejected), manifest counts vs. the backup database, and archive-entry rules (only `manifest.json`, `database.db`, and `uploads/*` entries are allowed).
- Restore is admin-only, and requires the preview + confirmation checkbox — there is no one-click restore.
- The **System** tab shows the **Last backup** and **Last restore** times.

## See also

- [Updating](https://github.com/mortegaux/nommable/wiki/Updating)
- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)