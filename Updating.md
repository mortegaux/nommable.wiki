# Updating

Nommable never updates itself. The System tab tells you when a new release is available, and you apply the update through your deployment method — Portainer, Railway, Render, or Docker Compose.

## Check for updates

The System tab is admin-only.

1. Sign in as an admin.
2. Open your user menu (your avatar / username, top-right) and choose **Settings**.
3. Choose the **System** tab.

The page is read-only diagnostics. It never downloads or applies anything automatically.

What it shows:

- **Version** — **Installed: vX.Y.Z** and, when a newer release exists, **Available: vX.Y.Z**, plus a badge:
  - **Update available** — a newer release exists.
  - **Up to date** — you are on the latest release.
  - **Couldn't check for updates** — the check could not reach GitHub (offline or rate-limited). The rest of the page still works; try again later.
- **Check again** — re-runs the update check.
- **Release notes** — the notes for the available release, with a link to the release page, shown when an update is available.
- **Health & Storage** — **Uptime**, **Database size**, **Uploads size**, **Migrations** (e.g. `Up to date (1/1)` or `N pending` — restart the container to apply pending migrations), **Last backup**, and **Last restore** (shown once a restore has happened).

If an update is available, follow the steps for your deployment below, then come back to the System tab and confirm the installed version changed.

## Portainer

1. In Portainer, open the stack → **Update the stack** → enable **Re-pull image and redeploy** → **Update**.
2. Repeat the update once more. Portainer may use a cached build on the first redeploy after a push, so **redeploy twice and verify**.

If you deployed by pointing Portainer at a container image instead of building from the repository (see the release process in `docs/releases.md`), point the stack at the new image tag — `ghcr.io/mortegaux/nommable:latest` to track the newest tested release, or a pinned version such as `ghcr.io/mortegaux/nommable:v1.2.0` for a fixed release — then redeploy twice and verify.

To roll back, deploy the previous version tag explicitly, e.g. `ghcr.io/mortegaux/nommable:v1.1.0`.

## Railway / Render

Redeploy the service from your Railway or Render dashboard so it picks up the new release, then verify the installed version on the System tab.

**Railway:** if your service is connected to the Nommable repo, pushing a new release to the linked branch redeploys automatically (Railway deploys on every push to the linked branch). To force a redeploy without new code, run `railway redeploy` from the CLI, or trigger a redeploy from the service's Deployments view in the dashboard.

**Render:** Render auto-deploys on every push to the linked branch by default. To deploy manually, open the service's **Deploys** page in the Render dashboard → **Manual Deploy** dropdown → **Deploy latest commit** (or **Clear build cache & deploy** for a clean build).

## Docker Compose

If your Compose setup builds from the repository checkout:

```bash
git pull
docker compose up -d --build
```

If your Compose setup runs a published image instead of building from source, pull the new image first:

```bash
docker compose pull
docker compose up -d
```

Then open the app, sign in, and check Settings → System to confirm the installed version.

## See also

- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)
- [Backup and Restore](https://github.com/mortegaux/nommable/wiki/Backup-and-Restore)