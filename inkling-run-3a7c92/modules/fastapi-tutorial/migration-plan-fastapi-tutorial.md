---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys a single FastAPI (Python) tutorial application — cloned from a public GitHub repository — behind a uvicorn ASGI server on port 8000, backed by a local PostgreSQL database. It installs Python 3 + PostgreSQL system packages, creates a virtualenv at `/opt/fastapi-tutorial/venv`, clones the app from `https://github.com/dibanez/fastapi_tutorial.git` (branch `main`), creates a PostgreSQL role `fastapi` and database `fastapi_db`, writes an inline `.env` file containing a hardcoded database credential, installs a systemd unit `fastapi-tutorial.service`, and enables/starts both `postgresql` and `fastapi-tutorial` services. It contains a single recipe, no attributes, no templates, no custom resources, and no data bags.

## Service Type and Instances

**Service Type**: Application Server (FastAPI / uvicorn, Python) with a PostgreSQL database backend

**Configured Instances**:

This cookbook configures exactly **one** application instance and **one** PostgreSQL database. There are no collection attributes and no `.each` loops — the execution tree is linear.

- **fastapi-tutorial** (the only application instance)
  - Location/Path: `/opt/fastapi-tutorial` (application root, git checkout of `https://github.com/dibanez/fastapi_tutorial.git`, revision `main`)
  - Virtualenv: `/opt/fastapi-tutorial/venv`
  - Port/Socket: TCP **8000** on **0.0.0.0** (uvicorn `--host 0.0.0.0 --port 8000`, app `app.main:app`)
  - Key Config:
    - systemd unit: `/etc/systemd/system/fastapi-tutorial.service` (`Type=simple`, `User=root`, `WorkingDirectory=/opt/fastapi-tutorial`, `Environment="PATH=/opt/fastapi-tutorial/venv/bin"`, `ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`, `Restart=always`, `After=network.target postgresql.service`, `WantedBy=multi-user.target`)
    - Env file: `/opt/fastapi-tutorial/.env` (mode `0644`, root:root) with `PROJECT_NAME="FastAPI Tutorial"`, `API_VERSION=1.0.0`, `DATABASE_URL=postgresql://fastapi:<password>@localhost/fastapi_db`
    - Runs as **root** (not a dedicated service user)

- **PostgreSQL** (backing database, single local instance, distro-default cluster)
  - Location/Path: distro default (Ubuntu: `/etc/postgresql/<ver>/main`, `/var/lib/postgresql/<ver>/main`; CentOS: `/var/lib/pgsql/data`)
  - Port/Socket: TCP **5432** on localhost (default; app connects to `localhost`)
  - Key Config:
    - Role: `fastapi` with password (hardcoded in recipe — see Credentials)
    - Database: `fastapi_db`, owner `fastapi`
    - Privileges: `GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi`
    - Service managed via `service[postgresql]` (enable + start)

## File Structure

**Recipes:**
```
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```
(none — no custom resources)
```

**Templates:**
```
(none — all file contents are inline heredocs in recipes/default.rb; no .erb files are rendered)
```

**Attributes:**
```
(none — the cookbook has no attributes/ directory)
```

**Files:**
```
(none — no static files deployed via cookbook_file/remote_file)
```

Note: `cookbooks/fastapi-tutorial/metadata.rb` exists (name `fastapi-tutorial`, version `1.0.0`, maintainer `Chef Example <admin@example.com>`, license Apache-2.0, `chef_version >= 16.0`, supports `ubuntu >= 18.04` and `centos >= 7.0`, description "Configures FastAPI tutorial application with PostgreSQL") but is cookbook metadata, not an executable/deployed artifact, so it is excluded from the migration file list. It should be translated into `meta/main.yml` / role metadata in Ansible.

## Module Explanation

The cookbook performs operations in this exact order (single recipe, no includes):

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - **Step 1 — System packages**: `package[['python3', 'python3-pip', 'python3-venv', 'git', 'postgresql', 'postgresql-contrib', 'libpq-dev']]`
     - Installs exactly these 7 packages: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`
     - Ansible equivalent: `ansible.builtin.package` (or `apt`/`dnf`) with `name: [python3, python3-pip, python3-venv, git, postgresql, postgresql-contrib, libpq-dev]`, `state: present`
   - **Step 2 — Application directory**: `directory[/opt/fastapi-tutorial]`
     - `owner root`, `group root`, `mode '0755'`, `recursive true`
     - Ansible: `ansible.builtin.file` with `state: directory`, `recurse: yes`
   - **Step 3 — Source checkout**: `git[/opt/fastapi-tutorial]`
     - `repository 'https://github.com/dibanez/fastapi_tutorial.git'`, `revision 'main'`, `action :sync`
     - Ansible: `ansible.builtin.git` with `repo: https://github.com/dibanez/fastapi_tutorial.git`, `version: main`, `dest: /opt/fastapi-tutorial`, `force: yes` (sync semantics ≈ force update to remote HEAD)
   - **Step 4 — Virtualenv**: `execute[create_venv]`
     - `command 'python3 -m venv /opt/fastapi-tutorial/venv'`, guarded by `creates '/opt/fastapi-tutorial/venv'`
     - Ansible: `ansible.builtin.command: python3 -m venv /opt/fastapi-tutorial/venv` with `creates: /opt/fastapi-tutorial/venv`
   - **Step 5 — Python dependencies**: `execute[install_dependencies]`
     - `command '/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt'`, `cwd '/opt/fastapi-tutorial'`, `action :run` (runs every converge — no `creates` guard)
     - Ansible: `ansible.builtin.command` (or better, `ansible.builtin.pip` with `requirements: /opt/fastapi-tutorial/requirements.txt`, `virtualenv: /opt/fastapi-tutorial/venv`) — note the Chef resource is not idempotent; prefer the `pip` module for idempotency
   - **Step 6 — PostgreSQL service**: `service[postgresql]`
     - `action [:enable, :start]`
     - Ansible: `ansible.builtin.service`/`systemd` with `name: postgresql`, `enabled: yes`, `state: started`
     - Note: on Ubuntu the unit is typically `postgresql` (wrapper) with `postgresql@<ver>-main`; on CentOS/RHEL it is `postgresql` / `postgresql-server`. The unit name may need platform mapping.
   - **Step 7 — Database and role creation**: `execute[create_db_user]`
     - `action :run`, heredoc command (runs every converge), each statement suffixed with `|| true` so failures are swallowed:
       - `sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD '<password>';" || true`
       - `sudo -u postgres psql -c "CREATE DATABASE fastapi_db OWNER fastapi;" || true`
       - `sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi;" || true`
     - Ansible: prefer `community.postgresql.postgresql_user` (name `fastapi`, password from vault, `login_user: postgres`) and `community.postgresql.postgresql_db` (name `fastapi_db`, owner `fastapi`) — these are idempotent, unlike the Chef recipe which is not. If replicating exactly, use `ansible.builtin.shell` with `become_user: postgres` and `|| true`, but this is discouraged.
     - **Ordering dependency**: this step requires `postgresql` to be running (Step 6 must complete first).
   - **Step 8 — Environment file**: `file[/opt/fastapi-tutorial/.env]`
     - Inline content (heredoc), `mode '0644'`, `owner root`, `group root`:
       ```
       PROJECT_NAME="FastAPI Tutorial"
       API_VERSION=1.0.0
       DATABASE_URL=postgresql://fastapi:<password>@localhost/fastapi_db
       ```
     - Ansible: `ansible.builtin.copy` with `content:` (or a `template` if parameterized). **Security note**: mode `0644` world-readable `.env` containing a DB password is a finding — recommend `0600`/`0640` in the Ansible version. The password value must come from Ansible Vault or an external secret store, never from plaintext in the playbook.
   - **Step 9 — systemd unit**: `file[/etc/systemd/system/fastapi-tutorial.service]`
     - Inline content (heredoc), `mode '0644'`, `owner root`, `group root`:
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
     - `notifies :run, 'execute[systemd_reload]', :immediately` — triggers daemon-reload immediately upon change
     - Ansible: `ansible.builtin.copy`/`template` to `/etc/systemd/system/fastapi-tutorial.service`, plus `notify: systemd daemon-reload` handler (or `ansible.builtin.systemd: daemon_reload: yes`)
   - **Step 10 — systemd reload (handler-style)**: `execute[systemd_reload]`
     - `command 'systemctl daemon-reload'`, `action :nothing` — only runs when notified by Step 9
     - Ansible: handler `systemd daemon-reload` using `ansible.builtin.systemd: daemon_reload: yes`
   - **Step 11 — Application service**: `service[fastapi-tutorial]`
     - `action [:enable, :start]`
     - Ansible: `ansible.builtin.systemd` with `name: fastapi-tutorial`, `enabled: yes`, `state: started`, and (importantly) `daemon_reload: yes` before enabling, or rely on the handler from Step 9
     - **Ordering caveat**: the Chef recipe enables/starts the service in the same converge as the unit file creation; the immediate `daemon-reload` notification makes this work. In Ansible, ensure `daemon_reload` happens before the `service`/`systemd` task or the unit may not be found.

**Execution order summary**: packages → directory → git sync → venv → pip install → postgresql enable/start → DB user/db creation → `.env` → systemd unit → (conditional) daemon-reload → fastapi-tutorial enable/start.

**Iterations**: None. No `.each` loops, no collection attributes, no custom resources, no include_recipe calls. The recipe is fully linear.

**Resources count**: package (1, with 7 package names), directory (1), git (1), execute (4: create_venv, install_dependencies, create_db_user, systemd_reload), service (2: postgresql, fastapi-tutorial), file (2: .env, systemd unit). Total 11 resources.

## Dependencies

**External cookbook dependencies**: None (metadata.rb declares no `depends`).

**System package dependencies**: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`

**Service dependencies**: `postgresql` (must be enabled/started before DB creation and before the app starts; the systemd unit declares `After=network.target postgresql.service`), `fastapi-tutorial` (depends on network, postgresql, and the venv/requirements install)

**Application-level dependencies**: Python packages from `requirements.txt` in the git repository (not pinned in the cookbook); the app expects a PostgreSQL database reachable at `localhost` with role `fastapi` / database `fastapi_db`.

## Credentials

**Detection Summary**: 2 credential instances detected, both in `cookbooks/fastapi-tutorial/recipes/default.rb`. No data bags, no encrypted data bags, no Chef Vault, no CyberArk/Conjur, no environment-variable lookups, no `node['vault']`/`node['secrets']` namespaces, no SSL/TLS certificate references. No attribute files exist.

**Source**:
  - **Provider**: None detected (no external secret store integration)
  - **URL**: N/A
  - **Path**: N/A

### PostgreSQL Role Password (`fastapi`)
- **Variable(s)**: none (inline literal in the recipe; not parameterized)
- **Inputs**: `sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD '<password>';"` executed via `execute[create_db_user]`; the same password is reused in the `.env` `DATABASE_URL`
- **Source file(s)**: `cookbooks/fastapi-tutorial/recipes/default.rb` (definition and both usages; no other files reference it)
- **Current storage**: hardcoded (plaintext literal in recipe source — supplied inline, not retrieved from any external store and not generated at converge time)
- **Usage context**: PostgreSQL role authentication for the `fastapi` role; used by the application to connect to `fastapi_db` over localhost TCP

### Database Connection String (`DATABASE_URL`)
- **Variable(s)**: `DATABASE_URL` (key inside `/opt/fastapi-tutorial/.env`)
- **Inputs**: `DATABASE_URL=postgresql://fastapi:<password>@localhost/fastapi_db` — embeds the same hardcoded `fastapi` role password, host `localhost`, database `fastapi_db`; consumed by the FastAPI app at runtime via the `.env` file (uvicorn process environment / pydantic settings, depending on app code)
- **Source file(s)**: `cookbooks/fastapi-tutorial/recipes/default.rb` (inline heredoc for `file[/opt/fastapi-tutorial/.env]`)
- **Current storage**: hardcoded (written to a root-owned but world-readable `0644` file at `/opt/fastapi-tutorial/.env`)
- **Usage context**: Application-to-database connection string (SQLAlchemy/psycopg2 via `libpq-dev`)

**Additional security observations for the Solutions Architect**:
- The `.env` file is deployed with mode `0644` — the DB password is readable by any local user. Recommend `0600` or `0640 root:<appgroup>` in Ansible.
- The application runs as `root` (systemd unit `User=root`). Recommend a dedicated unprivileged user in the Ansible version.
- The `create_db_user` step uses `|| true`, silently ignoring all failures (including auth failures and partial creation). Ansible should use idempotent `postgresql_user`/`postgresql_db` modules and fail loudly.
- The password should be moved to Ansible Vault (`ansible-vault`) or AAP credential / external secret store, injected as a variable (e.g., `fastapi_db_password`), and never committed in plaintext. The source of the current plaintext value is `cookbooks/fastapi-tutorial/recipes/default.rb`.
- No TLS certificates, API keys, or tokens are present anywhere in the cookbook.

## Checks for the Migration

**Files to verify**:
- `/opt/fastapi-tutorial/` (git checkout, branch `main`)
- `/opt/fastapi-tutorial/venv/` (virtualenv; `/opt/fastapi-tutorial/venv/bin/python`, `.../pip`, `.../uvicorn`)
- `/opt/fastapi-tutorial/requirements.txt` (consumed by pip install)
- `/opt/fastapi-tutorial/.env` (contains `PROJECT_NAME`, `API_VERSION`, `DATABASE_URL`)
- `/etc/systemd/system/fastapi-tutorial.service` (unit file)
- PostgreSQL cluster data/config (distro default paths)
- Logs: `journalctl -u fastapi-tutorial`, `journalctl -u postgresql` (or `/var/log/postgresql/postgresql-*-main.log` on Ubuntu)

**Service endpoints to check**:
- Ports listening: **8000** (uvic