---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: The *fastapi-tutorial* cookbook deploys a FastAPI application (systemd service on port 8000) backed by a local PostgreSQL database (`fastapi_db`). It installs required system packages, creates a Python virtual environment, installs Python dependencies, creates the DB user/database, writes an `.env` file with database credentials (hard‑coded), and starts the application via systemd.

## Service Type and Instances

**Service Type**: Application Server (FastAPI) with PostgreSQL Database

**Configured Instances**:
- **FastAPI Application**: Runs the FastAPI tutorial app.
  - Location/Path: `/opt/fastapi-tutorial`
  - Port/Socket: `8000` (TCP)
  - Key Config: Systemd unit `fastapi-tutorial.service` (env PATH to virtualenv, ExecStart uses `uvicorn`), virtual environment at `/opt/fastapi-tutorial/venv`.

- **PostgreSQL Database**: Local PostgreSQL server.
  - Location/Path: default PostgreSQL data directory (e.g., `/var/lib/postgresql/...`)
  - Port/Socket: `5432` (TCP)
  - Key Config: Database `fastapi_db` owned by user `fastapi`; connection string stored in `.env` as `postgresql://fastapi:<REDACTED>@localhost/fastapi_db`.

## File Structure

**MANDATORY: Preserve this section from the original plan.**
```
Recipes:
cookbooks/fastapi-tutorial/recipes/default.rb

Providers:
*None used.*

Templates:
*None (both `.env` and systemd unit are created via `file` resources with inline content).*

Attributes:
*None defined in this cookbook.*

Files:
*None (no static files deployed via `cookbook_file` or `remote_file`).*
```

## Module Explanation

The cookbook executes resources in the following order (see `cookbooks/fastapi-tutorial/recipes/default.rb`):

1. **package** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`.

2. **directory** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Creates `/opt/fastapi-tutorial` (owner `root`, mode `0755`, recursive).

3. **git** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Clones `https://github.com/dibanez/fastapi_tutorial.git` (branch `main`) into `/opt/fastapi-tutorial`.

4. **execute (create_venv)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Runs `python3 -m venv /opt/fastapi-tutorial/venv` to create the virtual environment.

5. **execute (install_dependencies)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Executes `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` to install Python packages.

6. **service (postgresql)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Enables and starts the PostgreSQL service.

7. **execute (create_db_user)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Runs three `psql` commands (as `postgres` user) to:
     - Create user `fastapi` with a hard‑coded password.
     - Create database `fastapi_db` owned by `fastapi`.
     - Grant all privileges on the database to `fastapi`.

8. **file (.env)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Writes `/opt/fastapi-tutorial/.env` containing non‑secret project metadata and the `DATABASE_URL` with the hard‑coded password (value omitted).

9. **file (systemd unit)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with unit definition, environment path, and `ExecStart` for `uvicorn`.

10. **execute (systemd_reload)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
    - Runs `systemctl daemon-reload` (triggered by the file resource).

11. **service (fastapi-tutorial)** `cookbooks/fastapi-tutorial/recipes/default.rb`:
    - Enables and starts the FastAPI application via systemd.

## Dependencies

- **External cookbook dependencies**: None declared.
- **System package dependencies**: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`.
- **Service dependencies**: PostgreSQL must be running before the FastAPI service starts (`After=postgresql.service` in the systemd unit).

## Credentials

**Detection Summary**: 1 credential detected across 2 locations.

**Source**:
  - **Provider**: None (hard‑coded in recipe)
  - **URL**: N/A
  - **Path**: N/A

### PostgreSQL user password for `fastapi`
- **Variable(s)**: `fastapi_password` (hard‑coded string)
- **Inputs**: Used in `execute[create_db_user]` command and embedded in the `DATABASE_URL` written to `.env`.
- **Source file(s)**: `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Plaintext hard‑coded within the recipe and duplicated in the generated `.env` file.
- **Usage context**: Creation of the `fastapi` database user and provision of DB connection details for the FastAPI application. No encryption, vault, or external secret manager is employed.

## Checks for the Migration

**Files to verify**:
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/opt/fastapi-tutorial/venv/` (virtual environment)
- PostgreSQL data directory (e.g., `/var/lib/postgresql/...`)

**Service endpoints to check**:
- PostgreSQL – TCP port `5432` on `localhost`.
- FastAPI – TCP port `8000` on `0.0.0.0`.

**Templates rendered**:
- None (inline `file` resources are used instead of ERB templates).

## Pre‑flight Checks:
```bash
# ----- PostgreSQL (Database) -----
systemctl status postgresql
ps aux | grep postgres

# Verify the fastapi user exists
sudo -u postgres psql -c "\du" | grep fastapi

# Verify the fastapi_db database exists and is owned by fastapi
sudo -u postgres psql -c "\l" | grep fastapi_db

# Connection test using the credentials from .env (password omitted)
# Replace <REDACTED> with the actual password when performing the test
PGPASSWORD=<REDACTED> psql -h localhost -U fastapi -d fastapi_db -c "SELECT version();"

# ----- FastAPI Application -----
systemctl status fastapi-tutorial
ps aux | grep uvicorn

# Verify systemd unit file is loaded
systemctl cat fastapi-tutorial.service

# Verify the virtualenv exists and uvicorn is installed
/opt/fastapi-tutorial/venv/bin/pip list | grep uvicorn

# Verify the application is listening on port 8000
netstat -tulpn | grep :8000
ss -tlnp | grep 8000
lsof -i :8000

# Basic health check (FastAPI default /docs endpoint)
curl -I http://localhost:8000/docs | head -n 1   # Expected: HTTP/1.1 200 OK

# ----- Systemd Reload Verification -----
journalctl -u systemd -b | grep "Daemon reloaded"
```