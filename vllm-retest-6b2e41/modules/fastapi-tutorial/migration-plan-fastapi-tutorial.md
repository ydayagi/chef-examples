---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys a single‑instance FastAPI web application (listening on port 8000) together with a local PostgreSQL server and a dedicated database/user. It installs required system packages, creates a Python virtual environment, clones the tutorial source from GitHub, writes a `.env` file and a systemd service unit, then enables and starts both PostgreSQL and the FastAPI service.

## Service Type and Instances

**Service Type**: Web Application (FastAPI) with an accompanying PostgreSQL database.

**Configured Instances**:
- **FastAPI application**: systemd service `fastapi-tutorial.service` listening on **port 8000**.  
  - Location/Path: `/opt/fastapi-tutorial` (application source)  
  - Key Config: uses virtual environment at `/opt/fastapi-tutorial/venv`; reads configuration from `/opt/fastapi-tutorial/.env`.
- **PostgreSQL server**: service `postgresql` listening on **port 5432**.  
  - Location/Path: default PostgreSQL data directory (e.g., `/var/lib/postgresql/12/main`)  
  - Key Config: default PostgreSQL configuration.
- **Database user**: `fastapi` (created by the cookbook).  
  - Purpose: owner of the application database.
- **Database**: `fastapi_db` owned by user `fastapi`.  
  - Purpose: stores FastAPI application data.

## File Structure

**MANDATORY: Preserve this section from the original plan.**
```
**Recipes:**
cookbooks/fastapi-tutorial/recipes/default.rb

**Providers:**
*(none)*

**Templates:**
*(none – file resources embed content directly in the recipe)*

**Attributes:**
*(none)*

**Files:**
*(none – no static files are deployed via `cookbook_file` or `remote_file`)*
```

## Module Explanation

The cookbook performs operations in this order:

1. **Package Installation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs the following packages:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`

2. **Application Directory** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates directory `/opt/fastapi-tutorial` with mode `0755`, owned by `root:root`, recursive.

3. **Git Clone** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Clones `https://github.com/dibanez/fastapi_tutorial.git` (branch `main`) into `/opt/fastapi-tutorial`.

4. **Python Virtual Environment** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Executes `python3 -m venv /opt/fastapi-tutorial/venv` (guarded by `creates`).

5. **Python Dependencies** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Runs `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` with working directory `/opt/fastapi-tutorial`.

6. **PostgreSQL Service** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Enables and starts the `postgresql` service.

7. **Database & User Creation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Executes three SQL commands (via a HEREDOC) to:
     - Create user `fastapi` with password `fastapi_password`.
     - Create database `fastapi_db` owned by `fastapi`.
     - Grant all privileges on `fastapi_db` to `fastapi`.
   - Each command is idempotent (`|| true`).

8. **Environment File** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates file `/opt/fastapi-tutorial/.env` with content:
     ```
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Mode `0644`, owned by `root:root`.

9. **Systemd Service Unit** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates file `/etc/systemd/system/fastapi-tutorial.service` with content:
     ```
     [Unit]
     Description=FastAPI Tutorial Service
     After=network.target postgresql.service

     [Service]
     Type=simple
     User=root
     WorkingDirectory=/opt/fastapi-tutorial
     Environment="PATH=/opt/fastapi-tutorial/venv/bin"
     ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
     Restart=always

     [Install]
     WantedBy=multi-user.target
     ```
   - Mode `0644`, owned by `root:root`.
   - Notifies `execute[systemd_reload]` immediately.

10. **Systemd Daemon Reload** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Executes `systemctl daemon-reload` (action `:nothing`, triggered by the file resource above).

11. **FastAPI Service Enable & Start** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Enables and starts the `fastapi-tutorial` systemd service.

**Resource Summary**  
- Packages: 7  
- Directory: 1  
- Git: 1  
- Execute: 4 (`create_venv`, `install_dependencies`, `create_db_user`, `systemd_reload`)  
- Service: 2 (`postgresql`, `fastapi-tutorial`)  
- File: 2 (`.env`, systemd unit)

## Dependencies

- **External cookbook dependencies**: None  
- **System package dependencies**: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`  
- **Service dependencies**: `postgresql` must be running before the FastAPI service starts (enforced by `After=postgresql.service` in the systemd unit).

## Credentials

**Detection Summary**: 1 credential detected across 2 files.

**Source**:
  - **Provider**: None detected
  - **URL**: N/A
  - **Path**: N/A

### FastAPI DB password
- **Variable(s)**: `fastapi_password` (hard‑coded placeholder)
- **Inputs**: Used in SQL commands within `execute[create_db_user]` and embedded in the `.env` file as part of `DATABASE_URL`.
- **Source file(s)**: `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded plain text in the recipe.
- **Usage context**: Creation of PostgreSQL user `fastapi` and construction of the database connection string for the FastAPI application.

## Checks for the Migration

**Files to verify**:
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/opt/fastapi-tutorial/venv/` (virtualenv directory)
- `/opt/fastapi-tutorial/requirements.txt` (pulled from repo)
- PostgreSQL data directory (default, e.g., `/var/lib/postgresql/12/main`)

**Service endpoints to check**:
- **FastAPI** – TCP **8000** (listening on all interfaces)
- **PostgreSQL** – TCP **5432** (default)

**Templates rendered**:
- `.env` file – rendered once.
- `fastapi-tutorial.service` – rendered once.

## Pre‑flight checks:
```bash
# Verify systemd units are present and enabled
systemctl status postgresql
systemctl status fastapi-tutorial

# Verify FastAPI process is running (should be a single uvicorn process)
ps -ef | grep uvicorn | grep -v grep

# Verify listening sockets
ss -tlnp | grep ':8000'   # FastAPI
ss -tlnp | grep ':5432'   # PostgreSQL

# Test HTTP endpoint
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/health
# Expected: 200 (or adjust if a different health endpoint exists)

# Verify DB connectivity using the credentials from .env
export PGPASSWORD='fastapi_password'
psql -U fastapi -h localhost -d fastapi_db -c "SELECT version();"

# Verify environment file content
grep -E 'PROJECT_NAME|API_VERSION|DATABASE_URL' /opt/fastapi-tutorial/.env

# Verify systemd unit file syntax
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service

# Verify virtual environment activation
/opt/fastapi-tutorial/venv/bin/python -c "import sys; print('Python', sys.version)"
```