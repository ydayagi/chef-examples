---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: The `fastapi-tutorial` cookbook provisions a single‑instance FastAPI web service (served by Uvicorn on port 8000) and a local PostgreSQL database (port 5432). It installs OS packages, creates a Python virtual‑environment, clones the tutorial source from GitHub, creates a hard‑coded database user/password, writes a sanitized `.env` file, installs a systemd unit, and starts both services.

## Service Type and Instances

**Service Type**: Application Server (FastAPI) with an attached PostgreSQL database.

**Configured Instances**:
- **fastapi-tutorial** (FastAPI application)
  - Purpose: Serve the FastAPI tutorial via Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Virtualenv Path: `/opt/fastapi-tutorial/venv`
  - Port/Socket: `8000`
  - Systemd Unit: `fastapi-tutorial.service`

- **postgresql** (PostgreSQL database)
  - Purpose: Backend relational database for the FastAPI app
  - Port/Socket: `5432`
  - Database Name: `fastapi_db`
  - Owner/User: `fastapi` (password **<REDACTED>**)

## File Structure

**MANDATORY: Preserve this section from the original plan.**
```
Recipes:
cookbooks/fastapi-tutorial/recipes/default.rb

Providers: *(none – only built‑in resources are used)*

Templates: *(none – file resources embed content directly)*

Attributes: *(none – the cookbook does not contain attribute files)*

Files: *(none – no static files are deployed via `cookbook_file` or `remote_file`)*
```

## Module Explanation

The cookbook runs in the exact order shown below. All resources are native Chef resources; no custom resources are used.

1. **Package Installation** (`cookbooks/fastapi-tutorial/recipes/default.rb`)
   - Installs OS‑level dependencies required for Python, Git, and PostgreSQL client libraries:
     ```ruby
     package ['python3','python3-pip','python3-venv','git','postgresql','postgresql-contrib','libpq-dev']
     ```

2. **Create Application Directory**
   - Creates `/opt/fastapi-tutorial` with root ownership, mode `0755`, and recursive creation.

3. **Clone FastAPI Tutorial Repository**
   - Clones `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`.

4. **Create Python Virtual Environment**
   - Executes `python3 -m venv /opt/fastapi-tutorial/venv` (creates the virtualenv).

5. **Install Python Dependencies**
   - Runs `pip install -r /opt/fastapi-tutorial/requirements.txt` inside the virtualenv.

6. **Enable & Start PostgreSQL Service**
   - Ensures the `postgresql` systemd service is enabled and started.

7. **Create Database User & Database**
   - Executes PostgreSQL commands to create user `fastapi` with password **<REDACTED>**, create database `fastapi_db` owned by `fastapi`, and grant all privileges.
     ```ruby
     execute 'create_db_user' do
       command <<-EOH
         sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD '<REDACTED>';"
         sudo -u postgres psql -c "CREATE DATABASE fastapi_db OWNER fastapi;"
         sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi;"
       EOH
       action :run
     end
     ```

8. **Write `.env` File**
   - Generates `/opt/fastapi-tutorial/.env` containing non‑secret configuration and the sanitized `DATABASE_URL`:
     ```ruby
     file '/opt/fastapi-tutorial/.env' do
       content <<-ENV
   PROJECT_NAME="FastAPI Tutorial"
   API_VERSION=1.0.0
   DATABASE_URL=postgresql://fastapi:<REDACTED>@localhost/fastapi_db
       ENV
       mode '0644'
       owner 'root'
       group 'root'
     end
     ```

9. **Deploy Systemd Service Unit**
   - Creates `/etc/systemd/system/fastapi-tutorial.service` to run Uvicorn with the virtualenv:
     ```ruby
     file '/etc/systemd/system/fastapi-tutorial.service' do
       content <<-SERVICE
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
       SERVICE
       mode '0644'
       owner 'root'
       group 'root'
       notifies :run, 'execute[systemd_reload]', :immediately
     end
     ```

10. **Reload Systemd Daemon** (triggered by the file resource above)
    - Executes `systemctl daemon-reload`.

11. **Enable & Start FastAPI Service**
    - Enables and starts the `fastapi-tutorial` systemd unit.

**Resource Summary (in execution order)**  
- package (1)  
- directory (1)  
- git (1)  
- execute (create_venv) (1)  
- execute (install_dependencies) (1)  
- service (postgresql) (1)  
- execute (create_db_user) (1)  
- file (.env) (1)  
- file (systemd unit) (1)  
- execute (systemd_reload) (1) – triggered by notifies  
- service (fastapi-tutorial) (1)

## Dependencies

- **External cookbook dependencies**: None
- **System package dependencies**: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`
- **Service dependencies**: Local PostgreSQL instance (required before FastAPI starts)

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**  
- **Provider**: hardcoded  
- **Location**: `cookbooks/fastapi-tutorial/recipes/default.rb`  

### PostgreSQL User Password
- **Variable(s)**: `fastapi_password` (referenced as `<REDACTED>` in the plan)
- **Inputs**:  
  - `execute[create_db_user]` – creates PostgreSQL user `fastapi` with the password.  
  - `file[/opt/fastapi-tutorial/.env]` – embeds the password in `DATABASE_URL`.
- **Source file(s)**: `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hard‑coded directly in the recipe (no external secret store)
- **Usage context**: Used to create the PostgreSQL user `fastapi` and to configure the FastAPI application’s database connection string.

## Checks for the Migration

**Files to verify**:
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/opt/fastapi-tutorial/venv` (virtualenv directory)
- `/opt/fastapi-tutorial` (cloned repository source)
- PostgreSQL data directory (system default, e.g., `/var/lib/postgresql/12/main`)

**Service endpoints to check**:
- **FastAPI**: `http://localhost:8000/` (or health endpoint if defined)
- **PostgreSQL**: TCP port **5432** on `localhost`

**Templates rendered**: None (all file contents are defined inline).

## Pre‑flight Checks:
```bash
# -------------------------------------------------
# 1. Systemd unit status
# -------------------------------------------------
systemctl status fastapi-tutorial
systemctl status postgresql

# -------------------------------------------------
# 2. FastAPI service health
# -------------------------------------------------
# Expected HTTP 200 from root endpoint (or /health if defined)
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/
# Should output "200"

# Verify the process is running under the expected user (root) and uses the virtualenv binary
ps -ef | grep uvicorn | grep "/opt/fastapi-tutorial/venv/bin/uvicorn"

# -------------------------------------------------
# 3. PostgreSQL connectivity
# -------------------------------------------------
# Test the fastapi user can connect using the redacted password from .env
PGPASSWORD=<REDACTED> psql -U fastapi -h localhost -d fastapi_db -c "SELECT version();"
# Should return PostgreSQL version and exit 0

# Verify the database exists
psql -U postgres -h localhost -c "\l" | grep fastapi_db

# -------------------------------------------------
# 4. Verify .env content
# -------------------------------------------------
grep -E 'PROJECT_NAME|API_VERSION|DATABASE_URL' /opt/fastapi-tutorial/.env
# Expected lines (password redacted):
# PROJECT_NAME="FastAPI Tutorial"
# API_VERSION=1.0.0
# DATABASE_URL=postgresql://fastapi:<REDACTED>@localhost/fastapi_db

# -------------------------------------------------
# 5. Verify systemd daemon reloaded
# -------------------------------------------------
systemctl daemon-reload && systemctl restart fastapi-tutorial

# -------------------------------------------------
# 6. Log inspection
# -------------------------------------------------
# FastAPI logs
journalctl -u fastapi-tutorial -f

# PostgreSQL logs
journalctl -u postgresql -f

# -------------------------------------------------
# 7. Port listening verification
# -------------------------------------------------
ss -tlnp | grep -E ':8000|:5432'
# Should list both listening sockets for uvicorn and postgres
```