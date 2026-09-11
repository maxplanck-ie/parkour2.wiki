This page describes a **non-Docker, production-ish** installation on a bare-metal server (or VM). It is written for people with **basic Python knowledge**, but who may be new to Django, databases/ORMs, and frontend frameworks.

If your main concern is “Docker runs as root”, consider alternatives first:

- Rootless containers: https://rootlesscontaine.rs/#examples-of-rootless-containers
- Podman: https://podman.io/
- nerdctl: https://github.com/containerd/nerdctl

**Also, if you already have root access to a VM set by your IT department, just install Docker on it and go ahead with our [Recommended](https://github.com/maxplanck-ie/parkour2/wiki/Installation) guide.**

If you still want *no containers at all*, continue below.

## Table of contents

- [What you are installing (mental model)](#what-you-are-installing-mental-model)
- [Before you start (important)](#before-you-start-important)
- [Pre-requisites](#pre-requisites)
  - [Server requirements](#server-requirements)
  - [Software requirements](#software-requirements)
- [Step-by-step installation (from empty server to working UI)](#step-by-step-installation-from-empty-server-to-working-ui)
  - [Step 1 — Get the code](#step-1--get-the-code)
    - [Choose a stable version (recommended)](#choose-a-stable-version-recommended)
  - [Step 2 — Backend setup (Python / Django)](#step-2--backend-setup-python--django)
    - [2.1 Create and activate a Python environment (venv)](#21-create-and-activate-a-python-environment-venv)
    - [2.2 Install backend dependencies](#22-install-backend-dependencies)
  - [Step 3 — Configure the backend (simple SQLite mode)](#step-3--configure-the-backend-simple-sqlite-mode)
    - [3.1 Select production settings](#31-select-production-settings)
    - [3.2 Use SQLite (keep it simple)](#32-use-sqlite-keep-it-simple)
  - [Step 4 — Initialize the database (migrations)](#step-4--initialize-the-database-migrations)
  - [Step 5 — Load initial data (fixtures) so the UI isn’t empty](#step-5--load-initial-data-fixtures-so-the-ui-isnt-empty)
  - [Step 6 — Create an admin account (so you can log in)](#step-6--create-an-admin-account-so-you-can-log-in)
  - [Step 7 — Run the backend (Gunicorn)](#step-7--run-the-backend-gunicorn)
  - [Step 8 — Frontend setup (Vue + Vite)](#step-8--frontend-setup-vue--vite)
    - [8.1 Open a second terminal](#81-open-a-second-terminal)
    - [8.2 Start the frontend (recommended “simple” approach)](#82-start-the-frontend-recommended-simple-approach)
    - [8.3 Alternative: “production-like” build + simple static server](#83-alternative-production-like-build--simple-static-server)
  - [Step 9 — Connect frontend ↔ backend (API URL)](#step-9--connect-frontend-↔-backend-api-url)
  - [Step 10 — End-to-end test: from empty install to a working UI](#step-10--end-to-end-test-from-empty-install-to-a-working-ui)
    - [10.1 Log in via the frontend](#101-log-in-via-the-frontend)
    - [10.2 Confirm initial content exists](#102-confirm-initial-content-exists)
  - [Step 11 — Use the Django admin panel (see fixtures “from the backend”)](#step-11--use-the-django-admin-panel-see-fixtures-from-the-backend)
- [Troubleshooting (common mistakes)](#troubleshooting-common-mistakes)
- [Next steps (recommended)](#next-steps-recommended)
- [Optional: migrate from SQLite to PostgreSQL](#optional-migrate-from-sqlite-to-postgresql)
  - [Step 12 - Install PostgreSQL](#step-12---install-postgresql)
  - [Step 13 - Create a PostgreSQL user and database](#step-13---create-a-postgresql-user-and-database)
  - [Step 14 - Stop the backend before migration](#step-14---stop-the-backend-before-migration)
  - [Step 15 - Export data from SQLite](#step-15---export-data-from-sqlite)
  - [Step 16 - Point Django to PostgreSQL](#step-16---point-django-to-postgresql)
  - [Step 17 - Run migrations on PostgreSQL](#step-17---run-migrations-on-postgresql)
  - [Step 18 - Import previous data into PostgreSQL](#step-18---import-previous-data-into-postgresql)
  - [Step 19 - Restart the app and use PostgreSQL](#step-19---restart-the-app-and-use-postgresql)
  - [Step 20 - Verify Django is using PostgreSQL](#step-20---verify-django-is-using-postgresql)
- [PostgreSQL switch troubleshooting](#postgresql-switch-troubleshooting)
- [PostgreSQL snapshots with rsnapshot](#postgresql-snapshots-with-rsnapshot)

---

## What you are installing (mental model)

Parkour2 is a web application made of two main parts:

1. **Backend (Django)** — Python application that provides the API, authentication, and business logic.
2. **Frontend (Vue + Vite)** — the web UI you open in your browser.

To run this in a “production-ish” way, you typically also use:

- **Gunicorn** to run the backend as a robust service process.
- (Recommended) A **reverse proxy** (Nginx/Caddy) for HTTPS and a single public entrypoint.

This guide keeps things **simple** by using **SQLite** (a single-file database stored on disk). SQLite is great for trying Parkour2 or for small installations. For serious production use, consider migrating to PostgreSQL later.

---

## Before you start (important)

> [!WARNING]
> Do **not** run the app as `root`. Create a dedicated Linux user (e.g. `parkour`) and run the backend under that user.

> [!NOTE]
> This guide is “production-ish”, but still not a full sysadmin manual. For a real server you should also think about:
> firewalling, OS updates, secrets management, monitoring, log rotation, and tested backups.

---

## Pre-requisites

### Server requirements
- A Linux machine (bare-metal or VM)
- Enough disk space to store:
  - repository + Python virtualenv
  - the **SQLite DB file**
  - uploaded files (if you enable uploads)
    - this includes Django’s media/upload directory, which is separate from the database
- Ability to open ports:
  - **8000** (backend) for first tests
  - **5174** (frontend, recommended default in this guide)
  - For real public HTTPS later: **80/443** (reverse proxy)

### Software requirements
- **Git**
- **Python 3.13**
- Python virtual environments (**venv**)
- **Node.js + npm** (frontend uses Vite)
- (Recommended later) reverse proxy such as **Nginx** or **Caddy**

---

## Step-by-step installation (from empty server to working UI)

### Step 1 — Get the code

Login as the user that will run the app (example: `parkour`), then:

```bash
git clone --depth=1 git@github.com:maxplanck-ie/parkour2.git
cd parkour2
```

#### Choose a stable version (recommended)
The default development branch is `develop`. For a stable-ish deployment, prefer a tagged release.

To switch to the latest tag:

```bash
git checkout \
  $(git describe --abbrev=0 --tags --match "[0-9]*" $(git rev-list --tags --max-count=1))
```

---

### Step 2 — Backend setup (Python / Django)

#### 2.1 Create and activate a Python environment (venv)

From the repository root:

```bash
python3 -m venv env_app
source ./env_app/bin/activate
```

#### 2.2 Install backend dependencies

From the repository root (venv active):

```bash
pip install -r backend/requirements/3.13/base.txt
```

> [!NOTE]
> If this fails due to missing system libraries (building wheels), you may need to install build tooling from your distro (compiler, headers, etc.). The exact package names differ between Debian/Ubuntu/RHEL/Arch.

---

### Step 3 — Configure the backend (simple SQLite mode)

Parkour2 reads configuration from environment variables.

#### 3.1 Select production settings

Your production settings file is:

- `backend/config/settings/prod.py`

Export:

```bash
export DJANGO_SETTINGS_MODULE="config.settings.prod"
```

#### 3.2 Use SQLite (keep it simple)

To keep this guide simple, we **do not** set `DATABASE_URL`.
That means the backend will use its defaults (SQLite).

> [!NOTE]
> SQLite means: your database is stored in a local file on disk. You don’t need to install PostgreSQL.

---

### Step 4 — Initialize the database (migrations)

Change into the backend directory:

```bash
cd backend
```

Run migrations:

```bash
python manage.py migrate --traceback
```

What this does:
- Creates the SQLite database file (if needed)
- Creates all database tables required by Parkour2

---

### Step 5 — Load initial data (fixtures) if you want a starter dataset

Load “starter” data:

```bash
python manage.py load_initial_data
```

Why this matters:
- This is optional. Parkour2 can run from an empty database and be populated manually through Django admin, via fixtures, or via a combination of both.
- Without fixtures, the UI may look empty (no baseline entities configured).
- Fixtures provide a starter dataset so you can see the app working sooner.
- Fixtures are provided as editable JSON files and can be customized manually, or converted to YAML if you prefer.
- You can also create and edit initial entities directly through Django admin instead of loading fixtures.

More background:
- Django fixtures docs: https://docs.djangoproject.com/en/latest/howto/initial-data
- Parkour2 wiki page: “Initial-data”

> [!NOTE]
> Fixtures can overwrite items with the same primary keys (IDs). In a real installation, plan fixture usage carefully.
> If you use YAML fixtures, Django can load `.yaml`/`.yml` files as well when PyYAML is installed.

---

### Step 6 — Create an admin account (so you can log in)

Create a superuser (administrator login):

```bash
python manage.py createsuperuser
```

You will be asked for:
- email/username (depending on the project configuration)
- password (twice)

Write this down safely.

---

### Step 7 — Run the backend (Gunicorn)

Run the backend using the same directive as the backend Dockerfile.

From `backend/` (venv still active):

```bash
gunicorn config.wsgi:application --bind=0.0.0.0:8000
```

Now the backend should be reachable at:

- `http://SERVER-IP:8000/`

> [!NOTE]
> If you are running on the same machine, test with:
> `http://127.0.0.1:8000/`

> [!WARNING]
> For real production exposure, do not leave Gunicorn directly on the internet. Put a reverse proxy (Nginx/Caddy) in front and enable HTTPS.

Keep this terminal running.

---

### Step 8 — Frontend setup (Vue + Vite)

The frontend lives in `frontend/` and uses Vite. Your `package.json` contains scripts like:

- `start-dev`: `npm install && npm run dev -- --port 5174`
- `start-prod`: `npm install && vite build && npx serve -s dist -l 5173`

#### 8.1 Open a second terminal

Keep the backend terminal running, and open a **second** terminal for the frontend.

From the repository root:

```bash
cd frontend
```

#### 8.2 Start the frontend (recommended “simple” approach)

This is the easiest “works immediately” approach:

```bash
npm run start-dev
```

This will:
- install Node dependencies
- start the Vite dev server
- bind to port **5174**

Now the frontend should be reachable at:

- `http://SERVER-IP:5174/`

> [!NOTE]
> If you run the frontend on the server and access it remotely, make sure the port is open in the firewall/security group.

#### 8.3 Alternative: “production-like” build + simple static server

If you want something closer to production behavior (still simple):

```bash
npm run start-prod
```

This will:
- install Node dependencies
- build the frontend into `dist/`
- serve the built files on port **5173**

Open:

- `http://SERVER-IP:5173/`

> [!WARNING]
> `npx serve` is fine for quick trials. For real production, serve `dist/` via Nginx/Caddy.

---

### Step 9 — Connect frontend ↔ backend (API URL)

The frontend must be able to talk to the backend.

- Backend: `http://SERVER-IP:8000`
- Frontend: `http://SERVER-IP:5174` (or `:5173`)

If the UI loads but login fails / data never appears, it usually means:
- the frontend is pointing at the wrong backend URL, or
- a proxy/environment variable is missing.

Look for frontend configuration files such as:
- `frontend/.env`, `frontend/.env.production`, `frontend/.env.local`, `frontend/.env.example`
- `frontend/vite.config.*`

If you find `VITE_*` variables, set them so the API points to:

- `http://SERVER-IP:8000`

(Exact variable names differ per project.)

---

### Step 10 — End-to-end test: from empty install to a working UI

At this point you have:

- SQLite DB initialized (migrations)
- fixtures loaded
- a superuser account created
- backend running on port 8000
- frontend running on port 5174 (or 5173)

#### 10.1 Log in via the frontend
- Open the frontend URL in your browser.
- Log in using the account you created with `createsuperuser`.

#### 10.2 Confirm initial content exists
Because you ran:

- `python manage.py load_initial_data`

you should see some baseline entities/options pre-populated in the UI.

If the UI looks empty:
- confirm the fixtures command completed successfully
- confirm the frontend is talking to the same backend instance/database

---

### Step 11 — Use the Django admin panel (see fixtures “from the backend”)

The Django admin is a built-in management interface. You can use it to create or edit the initial dataset directly, either instead of fixtures or after loading fixtures for further customization.

#### 11.1 Open Django admin
Open:

- `http://SERVER-IP:8000/admin/`

#### 11.2 Log in
Use the same superuser credentials created earlier.

#### 11.3 What you should see
In the admin panel you can:
- browse the models (tables) backing the app
- see the objects created by fixtures
- add/edit/delete data directly (be careful!)

This gives you another perspective on what the frontend is showing.

---

## Troubleshooting (common mistakes)

- **`ModuleNotFoundError: config`**
  - Run Gunicorn from inside `backend/` (or ensure Python path includes it).
- **Frontend loads but can’t log in / no data**
  - The frontend is not pointing to the backend URL, or CORS/proxy settings are wrong.
- **You loaded fixtures but nothing changed**
  - You may be running a different backend instance or using a different SQLite DB file.
- **Port not reachable**
  - Firewall/security group is blocking it.

---

## Next steps (recommended)

Once you confirm everything works:

1. Run the backend via **systemd** (start on boot, restart on crash, central logs)
2. For the frontend, prefer a production approach:
   - `npm run build` (or `npm run start-prod`) and serve static files via Nginx/Caddy
3. Put everything behind HTTPS (TLS) and expose only ports 80/443 publicly
4. Migrate from SQLite to PostgreSQL. See below.

---

## Optional: migrate from SQLite to PostgreSQL

If your installation grows beyond a tiny test setup, you can move from SQLite to PostgreSQL.
The backend already supports `DATABASE_URL`, and backend requirements include `psycopg2`.

This section assumes:
- you already have a working SQLite-based install from steps above
- your backend is in `parkour2/backend`
- your venv is active

### Step 12 - Install PostgreSQL

Install PostgreSQL using your distro package manager.

Debian/Ubuntu:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
sudo systemctl enable --now postgresql
```

RHEL/Fedora:

```bash
sudo dnf install -y postgresql-server postgresql-contrib
sudo postgresql-setup --initdb
sudo systemctl enable --now postgresql
```

### Step 13 - Create a PostgreSQL user and database

Open psql as the `postgres` superuser:

```bash
sudo -u postgres psql
```

In psql, run:

```sql
CREATE USER parkour_app WITH PASSWORD 'CHANGE_ME_STRONG_PASSWORD';
CREATE DATABASE parkour2 OWNER parkour_app;
ALTER ROLE parkour_app SET client_encoding TO 'UTF8';
ALTER ROLE parkour_app SET default_transaction_isolation TO 'read committed';
ALTER ROLE parkour_app SET timezone TO 'UTC';
\q
```

Optional connectivity check:

```bash
psql "postgresql://parkour_app:CHANGE_ME_STRONG_PASSWORD@127.0.0.1:5432/parkour2" -c "SELECT version();"
```

### Step 14 - Stop the backend before migration

If running manually, stop Gunicorn with `Ctrl+C` in the backend terminal.

If running as a service:

```bash
sudo systemctl stop parkour2-backend
```

### Step 15 - Export data from SQLite

From `parkour2/backend` (while still using SQLite settings):

```bash
python manage.py dumpdata \
  --natural-foreign \
  --natural-primary \
  -e contenttypes \
  -e auth.Permission \
  > /tmp/parkour2-sqlite-export.json
```

### Step 16 - Point Django to PostgreSQL

Set environment variables (same shell/session where you run Django/Gunicorn):

```bash
export DJANGO_SETTINGS_MODULE="config.settings.prod"
export DATABASE_URL="postgresql://parkour_app:CHANGE_ME_STRONG_PASSWORD@127.0.0.1:5432/parkour2"
```

If you use systemd, put these values in your service `Environment=` or `EnvironmentFile=` so they survive reboot.

### Step 17 - Run migrations on PostgreSQL

From `parkour2/backend`:

```bash
python manage.py migrate --traceback
```

### Step 18 - Import previous data into PostgreSQL

```bash
python manage.py loaddata /tmp/parkour2-sqlite-export.json
```

If you prefer a clean PostgreSQL start (without old SQLite data), skip dump/load and instead run:

```bash
python manage.py load_initial_data
python manage.py createsuperuser
```

### Step 19 - Restart the app and use PostgreSQL

Manual backend run:

```bash
gunicorn config.wsgi:application --bind=0.0.0.0:8000
```

Systemd backend run:

```bash
sudo systemctl daemon-reload
sudo systemctl start parkour2-backend
sudo systemctl status parkour2-backend
```

Frontend restart (if needed):

```bash
cd ../frontend
npm run start-prod
```

### Step 20 - Verify Django is using PostgreSQL

From `parkour2/backend`:

```bash
python manage.py shell -c "from django.db import connection; print(connection.vendor, connection.settings_dict.get('NAME'))"
```

Expected output starts with:

- `postgresql`

---

## PostgreSQL switch troubleshooting

- **Connection errors (`password authentication failed`, `could not connect`)**
  - Verify `DATABASE_URL`, host/port, and PostgreSQL service status.
- **App still uses SQLite**
  - The process did not receive the new `DATABASE_URL` (common with systemd unit env mismatch).
- **No data after migration**
  - Ensure `loaddata` succeeded and that backend was restarted after env changes.

---

## PostgreSQL snapshots with rsnapshot

The project ships an rsnapshot configuration file at `parkour2/misc/rsnapshot/config/rsnapshot.conf`. This non-Docker install can reuse the same config semantics, but on a bare-metal host you should map the backup root and paths to local directories instead of Docker mounts.

> [!NOTE]
> rsnapshot should cover both the database and the Django media/upload directory. For Docker this is a bind-mounted host directory (not a named volume) — `/root/pk2media` on the VMs, mounted into the container as `./media`; for a bare-metal install it is the host path configured as `MEDIA_ROOT`. The configuration file already covers it when your media and upload directory is under `/data` on the host.

### Use the shipped rsnapshot configuration

The shipped config already includes:

- `snapshot_root /.snapshots/`
- Linux-local command paths such as `cmd_rsync`, `cmd_cp`, `cmd_rm`, `cmd_ssh`, `cmd_logger`, `cmd_du`, and `cmd_rsnapshot_diff`
- a sample `backup` entry for local data under `backup /data/ localhost/`
- a commented example `backup_script` line for PostgreSQL dumps:

```text
#backup_script	/usr/local/bin/backup_pgsql.sh	localhost/postgres/
```

The Docker-based project setup mounts `./misc/rsnapshot/config` into `/config` and `./misc/rsnapshot/backups` into `/.snapshots`, so reusing the same config file on a host install keeps the behavior aligned.

### Backing up PostgreSQL safely

For PostgreSQL, file-level rsync snapshots are only safe when the database is dumped consistently or the service is quiesced. The recommended host workflow is:

1. Create a local dump directory, for example `/var/backups/parkour2-postgres`
2. Add a script such as `/usr/local/bin/backup_pgsql.sh`:

```bash
#!/bin/sh
set -e
mkdir -p /var/backups/parkour2-postgres
pg_dumpall > /var/backups/parkour2-postgres/parkour2-$(date +%F_%H%M%S).sql
```

3. Make the script executable:

```bash
chmod +x /usr/local/bin/backup_pgsql.sh
```

4. Enable the script in `parkour2/misc/rsnapshot/config/rsnapshot.conf`:

```text
backup_script /usr/local/bin/backup_pgsql.sh localhost/postgres/
```

If you prefer a filesystem backup of the PostgreSQL data directory, stop Postgres briefly first or use an LVM snapshot, then point rsnapshot at the clean copy. Do not rely on live copies of the Postgres data directory without one of these consistency guarantees.

### Accessing rsnapshot backup data

With the shipped config, snapshots will be stored under `/.snapshots/`. On a host install you can change that to a dedicated backup location, but keep the layout consistent with the project’s Docker setup.

Recover PostgreSQL data from paths like:

- `/.snapshots/halfy/localhost/postgres/`
- `/.snapshots/daily/localhost/postgres/`

Or, if you use a custom host path for `snapshot_root`, look in the corresponding interval folder under that root.

### Integrating with the project’s rsnapshot schedule

The repo also includes `parkour2/misc/rsnapshot/config/crontabs/root`, which defines the same halfy/daily/weekly/monthly/yearly schedule used by the Docker setup. On bare metal, you can reuse that schedule in the host root crontab or convert it into systemd timers if preferred.
