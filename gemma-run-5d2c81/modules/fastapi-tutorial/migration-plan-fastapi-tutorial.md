---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys a FastAPI application including its Python virtual environment, dependencies, a PostgreSQL database backend, and a systemd service to manage the application lifecycle.

## Service Type and Instances

**Service Type**: Application Server (FastAPI) with Database (PostgreSQL)

**Configured Instances**:
- **fastapi-tutorial**: The primary FastAPI application instance.
  - Location/Path: `/opt/fastapi-tutorial`
  - Port/Socket: 8000 (Default)
  - Key Config: Uses a Python virtual environment at `/opt/fastapi-tutorial/venv` and a `.env` configuration file.

- **postgresql**: The database backend.
  - Location/Path: System default PostgreSQL installation
  - Port/Socket: 5432
  - Key Config: Dedicated database `fastapi_db` and user `fastapi`.

## File Structure

**Recipes:**
```
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
*(None detected)*

**Templates:**
*(None detected - configuration is handled via inline file content in recipes)*

**Attributes:**
*(None detected in structured analysis)*

**Files:**
*(None detected as static files; all are generated via resources)*

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - **System Dependencies**: Installs required system packages: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`.
   - **Application Setup**:
     - Creates application directory `/opt/fastapi-tutorial` with mode `0755`.
     - Syncs the application source code from a git repository to `/opt/fastapi-tutorial`.
     - Creates a Python virtual environment using `python3 -m venv /opt/fastapi-tutorial/venv`.
     - Installs Python dependencies from `/opt/fastapi-tutorial/requirements.txt` using the venv pip.
   - **Database Configuration**:
     - Enables and starts the `postgresql` service.
     - Executes SQL commands via `sudo -u postgres psql` to create user `fastapi`, create database `fastapi_db` owned by `fastapi`, and grant all privileges on `fastapi_db` to the `fastapi` user.
   - **Application Configuration**:
     - Deploys the environment configuration file to `/opt/fastapi-tutorial/.env` with mode `0644`.
     - Deploys the systemd unit file to `/etc/systemd/system/fastapi-tutorial.service` with mode `0644`.
   - **Service Management**:
     - Triggers `systemctl daemon-reload` (only if the service file changed).
     - Enables and starts the `fastapi-tutorial` service.

## Dependencies

**External cookbook dependencies**: None detected.
**System package dependencies**: python3, python3-pip, python3-venv, git, postgresql, postgresql-contrib, libpq-dev.
**Service dependencies**: postgresql, fastapi-tutorial.

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**:
  - **Provider**: Hardcoded
  - **URL**: N/A
  - **Path**: N/A

### Database User Password
- **Variable(s)**: `fastapi_password`
- **Inputs**: Hardcoded string (Value omitted)
- **Source file(s)**: `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: hardcoded
- **Usage context**: Used to create the PostgreSQL user `fastapi` for application database access.

## Checks for the Migration

**Files to verify**: 
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/opt/fastapi-tutorial/venv/bin/pip`
- `/opt/fastapi-tutorial/requirements.txt`

**Service endpoints to check**: 
- Port 5432 (PostgreSQL)
- Port 8000 (FastAPI)

**Templates rendered**: 
- `.env` file (1)
- `fastapi-tutorial.service` unit file (1)

## Pre-flight checks:
```bash
# Instance: postgresql
systemctl status postgresql
sudo -u postgres psql -c "\du" | grep fastapi
sudo -u postgres psql -c "\l" | grep fastapi_db
netstat -tulpn | grep 5432
tail -f /var/log/postgresql/postgresql-*.log

# Instance: fastapi-tutorial
systemctl status fastapi-tutorial
ps aux | grep fastapi
ls -la /opt/fastapi-tutorial/.env
/opt/fastapi-tutorial/venv/bin/pip list
cat /etc/systemd/system/fastapi-tutorial.service
netstat -tulpn | grep 8000
journalctl -u fastapi-tutorial -f

# Connectivity Check
# Note: Value for PGPASSWORD should be provided from secure source
PGPASSWORD=[REDACTED] psql -h localhost -U fastapi -d fastapi_db -c "SELECT 1;"
```