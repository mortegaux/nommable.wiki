# Getting Started

Nommable is a self-hosted recipe manager that runs as a single container. This page covers installing it, setting the required secrets, and completing the first-run setup wizard that creates your admin account.

## Before you start

You need:

- Docker and Docker Compose installed on the machine that will host Nommable.
- A folder on that machine to hold your Nommable files (the repository checkout, or just the Compose file).
- A way to open the app in a browser — on the host itself, or over your network / reverse proxy.

One container holds everything: the app, the SQLite database at `/data/nommable.db`, and uploaded images under `/data/uploads`. All of that lives on one persistent Docker volume (`nommable_data`), so your data survives container restarts and updates.

## Set your secrets

Secrets are never stored in `docker-compose.yml`. They come from a `.env` file (local Compose) or from stack environment variables (Portainer).

1. Copy the example file:
   ```bash
   cp .env.example .env
   ```
2. Edit `.env` and set at least these two values. Generate each with `openssl rand -hex 32`:
   - `BETTER_AUTH_SECRET` — session signing secret. Must be at least 32 characters. Pick a long random string.
   - `ENCRYPTION_KEY` — encrypts stored AI keys and SMTP passwords. Must be exactly 64 hex characters (32 bytes).
3. Optionally set:
   - `HOST_PORT` — host port the app listens on (default `8992`).
   - `CORS_ORIGIN` — your public URL, e.g. `https://nommable.example.com` (default `http://localhost:8992`). Set this to your real URL in production.
   - `ADMIN_USERNAME` / `ADMIN_PASSWORD` — these only take effect if you also set `SEED_ADMIN_ON_BOOT=true`, which creates the admin account automatically at boot. Without that flag, the setup wizard below creates the admin account, and these two values are ignored.

The app refuses to start in production without `BETTER_AUTH_SECRET` and `ENCRYPTION_KEY`, and refuses a default `ADMIN_PASSWORD` when `SEED_ADMIN_ON_BOOT=true`.

## Option A: Docker Compose

```bash
docker compose up -d
```

Then open http://localhost:8992 (or `http://<host>:<HOST_PORT>` if you changed the port). The API lives at `/api`, and the first-run wizard is at `/setup`.

To stop or restart later: `docker compose down` / `docker compose up -d`.

## Option B: Portainer

1. In Portainer, go to **Stacks** → **Add stack** and name it `nommable`.
2. Build method: **Repository**.
   - Repository URL: `https://github.com/mortegaux/nommable`
   - Repository reference: `main`
   - Compose path: `docker-compose.yml`
3. In **Environment variables**, set at minimum:
   - `BETTER_AUTH_SECRET` — long random string (32+ characters)
   - `ENCRYPTION_KEY` — exactly 64 hex characters
   - `ADMIN_PASSWORD` — a strong password (only used with `SEED_ADMIN_ON_BOOT=true`; otherwise the wizard creates the admin)
   - `CORS_ORIGIN` — your public URL, e.g. `https://nommable.example.com`
4. **Deploy the stack**.
5. Open the app and complete the setup wizard below.

## Option C: Railway

Railway uses `railway.json` (Dockerfile build, health check on `/health`). Attach a volume mounted at `/data` for persistent storage, and set `BETTER_AUTH_SECRET` and `ENCRYPTION_KEY` as environment variables.

1. In the Railway dashboard, create a **New Project** and choose **Deploy from GitHub repo**. Pick the Nommable repository (connect your GitHub account if prompted). `railway.json` already selects the Dockerfile build and the `/health` health check, so no build settings are needed.
2. When prompted, choose **Add Variables** and add at minimum `BETTER_AUTH_SECRET` and `ENCRYPTION_KEY` (plus `CORS_ORIGIN` for your public URL). You can also add variables later from the service's **Variables** tab.
3. Attach persistent storage: open the service's **Settings** tab → **Volumes** → **Add Volume**, with mount path `/data`.
4. Click **Deploy**. Railway builds from the Dockerfile and deploys; pushes to the linked branch redeploy automatically.

## Option D: Render

Render uses `render.yaml`. It automatically provisions a 5 GB persistent disk at `/data` and generates `BETTER_AUTH_SECRET` and `ENCRYPTION_KEY` for you.

1. In the Render dashboard, click **New → Blueprint** and connect the Nommable repository (connect your Git provider account if prompted). Render reads `render.yaml` at the repo root.
2. Give the Blueprint a name, pick the branch (usually `main`), and review the resources Render will create: one `nommable` web service plus its disk.
3. Click **Deploy Blueprint**. The `render.yaml` already provisions the 5 GB disk mounted at `/data` and generates `BETTER_AUTH_SECRET` and `ENCRYPTION_KEY` for you — nothing to fill in for those.

## The first-run setup wizard

The wizard at `/setup` appears only when no admin account exists yet. If an admin already exists, opening `/setup` redirects to the home page — sign in with that account instead.

The wizard has five steps, shown across the top as **Admin Account**, **Email / SMTP**, **Library Mode**, **AI Features**, and **Done**. You can go back a step with the **← Back** button on steps 2–4.

### Step 1 — Create Admin Account

This is the primary administrator account for your server.

- **Username** — at least 3 characters. Defaults to `admin`.
- **Password** — at least 8 characters.
- **Confirm Password** — must match.

Click **Continue →**.

### Step 2 — Email / SMTP Settings (Optional)

Used for emailing user invitations. If you skip it, you can still invite people by copying invite links directly, and you can configure email later in Settings.

- Fill in **SMTP Host**, **Port** (default `587`), **SMTP Username**, **SMTP Password**, and **From Email Address**.
- Check **Use implicit SSL/TLS (Port 465)** only if your mail server uses implicit TLS on port 465.
- Click **Save & Continue →**, or **Skip for now** to leave email unconfigured. Leaving the host blank also counts as skipping.

### Step 3 — Library Sharing Mode

Choose whether everyone on this server shares one kitchen library or keeps separate private libraries. You can change this later in Settings → Data Management.

- **Shared Household Library** — everyone shares recipes, meal plans, shopping lists, and pantry items. Best for families and households. When you pick this, checkboxes let you choose which parts are shared: **Recipes & Tags**, **Collections & Favorites**, **Meal Plans & Templates**, **Shopping Lists**, **Pantry Inventory**, and **Batch Cooking Plans**. If **Recipes & Tags** is shared, you can also check **Show who added or created each recipe**.
- **Per-User Private Library** — every user has their own isolated recipes, meal plans, shopping lists, and pantry.

Click **Continue →**.

### Step 4 — AI Features (Optional)

Nommable works fully without AI. If you leave this off, click **Complete Setup →** and you are done.

To turn AI on, choose **Yes** for **Enable AI features?** and enter:

- **Gemini API Key** — your Google Gemini key. It is encrypted at rest.
- **Image Generation Provider** — pick a Google image model (`Google Gemini 2.0 Flash`, an Imagen 3 option, or **Disabled (No AI image generation)**).
- **Image Provider API Key** — optional. Leave blank to reuse the Gemini key above, or enter a dedicated key.

Click **Complete Setup →**.

### Step 5 — Done

The final screen confirms your choices: admin account, email/SMTP status, library mode, and AI status. Click **Go to dashboard →** to enter the app — you are already signed in as the new admin, and land on the Recipes page.

## After setup

- Invite other users from Settings (admin only) — see [Users and Sharing](https://github.com/mortegaux/nommable/wiki/Users-and-Sharing).
- Add AI provider keys or switch providers in Settings → AI Settings — see [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup).
- Back up your data regularly — see [Backup and Restore](https://github.com/mortegaux/nommable/wiki/Backup-and-Restore).

## See also

- [Updating](https://github.com/mortegaux/nommable/wiki/Updating)
- [Backup and Restore](https://github.com/mortegaux/nommable/wiki/Backup-and-Restore)
- [AI Setup](https://github.com/mortegaux/nommable/wiki/AI-Setup)
- [Users and Sharing](https://github.com/mortegaux/nommable/wiki/Users-and-Sharing)