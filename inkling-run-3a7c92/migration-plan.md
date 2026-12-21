# MIGRATION FROM CHEF TO ANSIBLE

## Executive Summary

This repository is a **Chef Solo / Berkshelf / Policyfile-based** infrastructure-as-code project that provisions a single all-in-one web/application host: an nginx multi-site reverse proxy with self-signed TLS, host hardening (fail2ban, UFW, sysctl, SSH lockdown), caching services (memcached + Redis), and a FastAPI tutorial application backed by PostgreSQL. It is managed with Chef Solo (`solo.rb`, `solo.json`), Berkshelf (`Berksfile`), and a Policyfile (`Policyfile.rb` / `Policyfile.lock.json`), and is exercised via Vagrant (`Vagrantfile`, `vagrant-provision.sh`) on a libvirt VM.

**Scope**: 3 local cookbooks (`nginx-multisite`, `cache`, `fastapi-tutorial`), 5 external Supermarket dependencies (nginx, memcached, redisio, ssl_certificate, selinux-transitive), ~10 templates/files, and a handful of supporting root-level files. This is a **small, single-node** estate — not a multi-environment enterprise Chef setup.

**Complexity**: Low-to-moderate. The cookbooks are simple (package/template/service/execute resources), but there are sharp edges: hardcoded credentials, self-signed TLS generation, a custom `lineinfile` resource, a Ruby `ruby_block` post-processing hack for Redis config, and an inconsistent target-OS story (Ubuntu-style tooling vs. a Fedora Vagrant box).

**Timeline estimate**: ~2–4 weeks for one engineer including role development, Molecule/test verification, and cutover rehearsal; ~1–2 weeks for the cookbook conversion itself. Parallelizable across 2–3 engineers if desired, but the repo is small enough that a single owner is realistic.

**Overall recommendation**: Migrate to Ansible roles (one role per cookbook) driven by a single site playbook, replace Chef attribute/data-bag patterns with `group_vars`/`host_vars` + Ansible Vault, and retire Berkshelf/Policyfile in favor of `requirements.yml` + pinned collections/roles.

---

## Module Migration Plan

This repository contains **Chef cookbooks** (plus Chef Solo/Policyfile orchestration) that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx multi-site web server with three SSL-enabled virtual hosts (`test.cluster.local`, `ci.cluster.local`, `status.cluster.local`), self-signed certificate generation, HTTP→HTTPS redirect, security headers, rate limiting, and full host hardening (fail2ban, UFW firewall, sysctl hardening, SSH root/password-auth lockdown). Includes a custom `lineinfile` Chef resource and per-site static content (index.html for test/ci/status).
    - Path: cookbooks/nginx-multisite
    - Technology: Chef
    - Key Features: `recipes/default.rb` orchestrates `security` → `nginx` → `ssl` → `sites`; ERB templates (`nginx.conf.erb`, `site.conf.erb`, `security.conf.erb`, `sysctl-security.conf.erb`, `fail2ban.jail.local.erb`); self-signed cert generation via `openssl` (365-day, RSA 2048); `sites-available`/`sites-enabled` symlink layout; security headers (HSTS, CSP, X-Frame-Options); UFW default-deny with ssh/http/https allowed; custom `resources/lineinfile.rb`; attributes in `attributes/default.rb` (document roots `/opt/server/<site>`) which conflict with `solo.json` values (`/var/www/<site>`).
    - Entry points: `recipes/default.rb`, `recipes/nginx.rb`, `recipes/ssl.rb`, `recipes/sites.rb`, `recipes/security.rb`

- **cache**:
    - Description: Caching tier cookbook that installs and configures memcached and Redis (via the external `memcached` and `redisio` cookbooks). Redis is configured on port 6379 with a hardcoded `requirepass`, plus a post-install `ruby_block` that strips replica-related directives from `/etc/redis/6379.conf` (a workaround for redisio template/version mismatch).
    - Path: cookbooks/cache
    - Technology: Chef
    - Key Features: `include_recipe 'memcached'` and `include_recipe 'redisio'`; Redis `requirepass` set to a hardcoded password; `/var/log/redis` directory creation; `ruby_block "fix_redis_config"` gsub-hack on the rendered redis config; `redisio::enable`.
    - Entry point: `recipes/default.rb`

- **fastapi-tutorial**:
    - Description: Deploys a FastAPI tutorial application from GitHub (`https://github.com/dibanez/fastapi_tutorial.git`, branch `main`) onto the host: installs Python 3 + PostgreSQL, clones the repo to `/opt/fastapi-tutorial`, builds a venv, installs pip requirements, creates a `fastapi` PostgreSQL role/database, writes a `.env` file, and installs/enables a systemd unit running uvicorn on port 8000 as **root**.
    - Path: cookbooks/fastapi-tutorial
    - Technology: Chef
    - Key Features: System package install (`python3`, `pip`, `venv`, `git`, `postgresql`, `libpq-dev`); git sync of upstream app; venv + pip install; PostgreSQL role/db creation with hardcoded password (`fastapi_password`); `.env` file written with `DATABASE_URL` containing the password (mode 0644, world-readable); systemd unit `fastapi-tutorial.service` running as root with `Restart=always`; no handler-based restart on `.env` change.
    - Entry point: `recipes/default.rb`

### Infrastructure Files

- `Berksfile`: Berkshelf dependency manifest. Sources Supermarket; pins local path cookbooks and external `nginx ~> 12.0`, `memcached ~> 6.0`, `redisio ~> 7.2.4`; `ssl_certificate` commented out. Migrate to `requirements.yml` (or Galaxy roles) with equivalent version pins.
- `Policyfile.rb` / `Policyfile.lock.json`: Policyfile-based dependency locking (policy name `nginx-multisite-policy`, run_list `nginx-multisite::default`, `cache::default`, `fastapi-tutorial::default`). Lock file pins nginx 12.3.1, memcached 6.1.0, redisio 7.2.4, ssl_certificate 2.1.0, selinux 6.2.4 (transitive via redisio). Replace with pinned `requirements.yml` + lock strategy (e.g., `ansible-galaxy install -r requirements.yml` with exact versions, or a private Automation Hub).
- `solo.rb`: Chef Solo config (`file_cache_path /var/chef-solo`, cookbook_path `/chef-repo/cookbooks*`). No direct Ansible equivalent — replaced by inventory + `ansible.cfg`.
- `solo.json`: Chef Solo node attributes — defines the three sites (`test/ci/status.cluster.local`, `ssl_enabled: true`, document roots under `/var/www/...`), SSL cert/key paths, and security toggles (fail2ban/ufw enabled, SSH root login disabled, password auth disabled). **Note**: document roots here (`/var/www/...`) contradict cookbook attributes (`/opt/server/...`) — resolve during migration. Migrate to `group_vars/all.yml` (non-secret) + `vault.yml` (secrets).
- `Vagrantfile`: Vagrant + libvirt VM (`generic/fedora42`, hostname `chef-nginx`, IP 192.168.121.10, 2 CPU / 2 GB, ports 80→8080 and 443→8443, rsync of repo to `/chef-repo`). Migrate to Vagrant Ansible provisioner or a molecule/libvirt test harness; note the box is Fedora while provisioning script and cookbooks assume Debian/Ubuntu — must be reconciled.
- `vagrant-provision.sh`: Bash bootstrap that apt-get installs build tools, installs Chef via omnitruck, runs `berks install`/`berks vendor`, then `chef-solo`. Replace with an Ansible-based provisioner (or `ansible-playbook` invocation) — drop the omnitruck/Berkshelf bootstrap entirely.
- `project-plan.md`: Specification for "X2Ansible", an AI-powered Chef/Puppet/Salt→Ansible migration tool (unrelated to the runtime infrastructure; it describes the tool that would perform this migration). Keep as reference for process/tooling; not part of the deployed system.
- `cookbooks/nginx-multisite/files/default/{test,ci,status}/index.html`: Static per-site landing pages; copy into the Ansible role's `files/` tree.
- `cookbooks/nginx-multisite/templates/default/*.erb`: Five ERB templates (nginx.conf, site.conf, security.conf, sysctl-security.conf, fail2ban jail.local) — convert to Jinja2.
- `cookbooks/nginx-multisite/resources/lineinfile.rb`: Custom Chef resource wrapping a `ruby_block` line-edit with timestamped backup. Replace with `ansible.builtin.lineinfile` (which natively supports `backup: yes`).

### Target Details

- **Operating System**: Evidence points to **Debian/Ubuntu** as the intended target: `apt-get` in `vagrant-provision.sh`, `www-data` user/group, `ufw`, `fail2ban` with `/var/log/auth.log`, `sites-available`/`sites-enabled` nginx layout, `/etc/sysctl.d/`, and metadata `supports 'ubuntu' >= 18.04` (also declares `centos >= 7.0` but the recipes use Debian-isms). However, the Vagrantfile specifies `generic/fedora42` (Fedora) with the libvirt provider — an unresolved inconsistency. **Plan for Ubuntu 22.04/24.04 LTS** (or Debian 12); if Fedora/RHEL is truly required, the UFW/fail2ban/www-data/sites-available logic must be reworked (firewalld, `nginx.conf.d`, `nginx` user). Default assumption if unresolved: **Ubuntu 22.04 LTS** (RHEL 9 only if the Fedora box hint wins — see Assumptions).
- **Virtual Machine Technology**: **libvirt/KVM** via Vagrant (`config.vm.provider "libvirt"`, memory 2048 MB, 2 vCPUs). Also usable under any KVM/QEMU host.
- **Cloud Platform**: **Not specified** — no AWS/Azure/GCP tooling, metadata endpoints, or cloud modules anywhere in the repo. On-prem/libvirt only.

---

## Migration Approach

### Key Dependencies to Address

- **nginx (Supermarket, ~> 12.0, locked 12.3.1)**: Note — the `nginx-multisite` cookbook does **not** actually `depends` on it; it installs the `nginx` OS package directly and ships its own `nginx.conf`. The Berksfile/Policyfile pull it in anyway (likely vestigial). In Ansible, use `ansible.builtin.package`/`apt` for nginx plus `ansible.posix`/`community.general` as needed; do **not** pull a heavyweight nginx role unless desired. If a role is wanted, use `geerlingguy.nginx` (Galaxy) and pin it.
- **memcached (Supermarket, ~> 6.0, locked 6.1.0)**: Replace with `geerlingguy.memcached` (Galaxy) or a thin local role using `ansible.builtin.package` + `template` for `/etc/memcached.conf`. Simple either way.
- **redisio (Supermarket, ~> 7.2.4, locked 7.2.4)**: No direct Galaxy equivalent with the same semantics. Replace with a local role: `package: redis-server`, `template` for `/etc/redis/redis.conf` (or `6379.conf`), `service: redis-server`. Reimplement the `ruby_block` cleanup as a proper Jinja2 template that simply omits the replica directives — do not port the sed-hack.
- **selinux (Supermarket, 6.2.4, transitive via redisio)**: Only needed on SELinux-enforcing (RHEL-family) targets. On Ubuntu/Debian it is unnecessary; drop it, or use `ansible.posix.selinux` if targeting RHEL/Fedora.
- **ssl_certificate (Supermarket, ~> 2.1, locked 2.1.0)**: Present in Policyfile but commented out in Berksfile and unused by any recipe (SSL is self-signed via `openssl` in `ssl.rb`). Replace with `community.crypto` (`openssl_privatekey`, `openssl_csr`, `openssl_certificate`) for self-signed certs, or `community.crypto` + ACME (`community.crypto.acme_certificate`) if real certs are wanted later.
- **Chef Solo / Berkshelf / Policyfile toolchain**: Replace with `ansible-core`, `ansible-galaxy` (`requirements.yml`), and `ansible-playbook`. Delete `solo.rb`, `solo.json`, `Berksfile`, `Policyfile*` after cutover (or archive them).
- **Vagrant + shell bootstrap**: Replace `vagrant-provision.sh` with Vagrant's `ansible` provisioner or a `molecule` scenario; keep Vagrantfile only as a dev convenience, updated to an Ubuntu box.
- **External app source**: `fastapi-tutorial` clones `https://github.com/dibanez/fastapi_tutorial.git` at `main` — pin to a tag/commit in the Ansible `git` task for reproducibility.

### Security Considerations

- **Hardcoded Redis password** (`redis_secure_password_123` in `cache/recipes/default.rb`): Move to Ansible Vault (`vault_redis_requirepass`); template into redis.conf with `0600`/`0640` perms owned by `redis`. Rotate the password as part of migration — it is committed in plaintext in git history.
- **Hardcoded PostgreSQL/FastAPI DB password** (`fastapi_password` in `fastapi-tutorial/recipes/default.rb`, embedded in `DATABASE_URL` in the world-readable `.env`, mode 0644): Move to Vault; write `.env` with mode `0600` owned by the service user; create the DB role with `no_log: true` tasks; rotate the credential.
- **Self-signed TLS certificates** generated ad-hoc by `openssl` in `ssl.rb` (365-day, RSA 2048, `-nodes` i.e. unencrypted keys, stored under `/etc/ssl/private` mode 0710 root:ssl-cert): Acceptable for dev only. In Ansible use `community.crypto` with explicit key size (≥3072 or ECDSA P-256), proper `no_log`, and consider real CA-issued certs (ACME) for anything beyond lab use. Private keys must never be world-readable; keep `0640 root:ssl-cert`.
- **`.env` file contains secrets and is mode 0644**: Fix to `0600`, owner = service account (not root), and inject via Vault.
- **FastAPI service runs as root**: Create a dedicated `fastapi` system user in the Ansible role; run uvicorn as that user; drop `User=root` from the unit.
- **SSH hardening** (`PermitRootLogin no`, `PasswordAuthentication no` via `sed` in `security.rb`): Port to `ansible.builtin.lineinfile`/`template` on `/etc/ssh/sshd_config` (or a drop-in under `sshd_config.d/`), with `validate: 'sshd -t -f %s'` and a handler to restart ssh. Ensure key-based access is confirmed before disabling password auth — lockout risk.
- **UFW default-deny + allow ssh/http/https**: Port to `community.general.ufw` (or `ansible.posix`/`ufw` module). Keep `ufw --force` semantics; ensure SSH is allowed before enabling the firewall (ordering matters — apply allow rules before `ufw enable`).
- **fail2ban jail.local**: Template exists; port directly. Note `logpath = /var/log/auth.log` is Debian-specific.
- **sysctl hardening** (`sysctl-security.conf.erb`): Port to `ansible.posix.sysctl` or a templated `/etc/sysctl.d/99-security.conf` + `sysctl --system` handler.
- **Security headers / TLS config** in `site.conf.erb` and `security.conf.erb` (HSTS, CSP with `'unsafe-inline'`, TLS 1.2/1.3 only, strong ciphers, `server_tokens off`, rate-limit zones): Port as Jinja2 templates verbatim, then tighten CSP (`'unsafe-inline'` for script/style is weak) as a follow-up.
- **Secrets in git history**: Both passwords above are committed; treat as compromised and rotate. Add `.gitignore`/pre-commit secret scanning (e.g., gitleaks) to the new repo.
- **Chef `ssl_certificate`/self-signed approach**: no private CA or ACME automation exists; document the cert-renewal gap (self-signed certs expire after 365 days with no renewal path).
- **Credential inventory per module**:
  - `cache`: Redis `requirepass` (plaintext, in recipe) — 1 credential.
  - `fastapi-tutorial`: PostgreSQL role password + `DATABASE_URL` in `.env` (plaintext, in recipe) — 1 credential (reused twice).
  - `nginx-multisite`: no passwords, but TLS private keys are generated on-host (not in git); admin email `admin@example.com` in cert subject (placeholder).
- **Vault strategy**: Single `group_vars/all/vault.yml` (or per-role vault files) encrypted with `ansible-vault`; store vault password in CI secret store; use `no_log: true` on tasks handling secrets; never template secrets into world-readable files.

### Technical Challenges

- **OS ambiguity (Fedora box vs Debian tooling)**: `Vagrantfile` says `generic/fedora42`; everything else assumes Debian/Ubuntu. Mitigation: decide target OS first (recommend Ubuntu 22.04/24.04); rewrite nginx layout (`sites-available` vs `conf.d`), firewall (ufw vs firewalld), fail2ban log paths, and package names accordingly; parametrize via `ansible_os_family` if dual support is required.
- **Attribute precedence conflict**: `solo.json` sets document roots to `/var/www/<site>` while `attributes/default.rb` sets `/opt/server/<site>`; Chef attribute precedence (solo.json > role > cookbook attribute) means `/var/www` wins at runtime. The Ansible defaults must pick one (recommend `/var/www` to match `solo.json`, or make it a single `nginx_sites` dict var) and the static `index.html` files must land in the right docroot.
- **Custom `lineinfile.rb` resource**: Trivially replaced by `ansible.builtin.lineinfile` (with `backup: yes`), but audit whether anything actually uses it — no recipe references `lineinfile` in what was reviewed; it may be dead code. If unused, drop it.
- **`ruby_block` redis config surgery**: Do not transliterate; replace with a correct Jinja2 `redis.conf` that omits replica directives entirely (or uses current `replica-*` directive names), and drop `replica-serve-stale-data` etc. via template logic.
- **redisio cookbook semantics**: The `redisio` cookbook compiles/installs Redis from source in some configurations and manages `/etc/redis/6379.conf`; switching to distro `redis-server` changes config paths, service name, and defaults. Verify the app's expectations (port 6379, `requirepass`) and test failover behavior.
- **Self-signed cert lifecycle**: No renewal automation; certs expire in 365 days. Ansible should either generate with `community.crypto` + a renewal playbook, or switch to ACME. Also `ssl_certificate` cookbook was pinned but never used — dead dependency to drop.
- **Idempotency of shell-outs**: `ufw` via `command` with `not_if grep` guards, `sed -i` on sshd_config, and `sysctl -p` are all non-idiomatic; Ansible equivalents (`ufw` module, `lineinfile` with `validate`, `ansible.posix.sysctl`) are natively idempotent — use them rather than porting the guards.
- **systemd unit + venv + git-sync app**: The FastAPI app is deployed by cloning `main` — non-reproducible. Pin `version:` to a commit/tag; add a handler to restart `fastapi-tutorial` on code/env change; run as non-root; add `daemon_reload: yes`.
- **PostgreSQL bootstrap**: Current recipe uses `psql` via `sudo -u postgres` with `|| true` (masks real errors). Use `community.postgresql` modules (`postgresql_user`, `postgresql_db`) with `no_log`, which are idempotent and report failures properly.
- **Testing**: No tests exist in the repo. Add Molecule (or at minimum Vagrant + ansible-playbook + smoke tests: HTTP 200/301 on the three vhosts, redis ping with auth, FastAPI `/docs` reachable, ufw status).
- **Policyfile vs Berkshelf duplication**: Two competing dependency locks (Berksfile vs Policyfile.lock.json) disagree (ssl_certificate commented in Berksfile, locked in Policyfile). Consolidate to one `requirements.yml` during migration and delete both.
- **Coordination**: Small repo — one engineer can own it, but security review (secret rotation, sshd changes) should involve a second pair of eyes; schedule a maintenance window for sshd/firewall changes on any live host.

### Migration Order

1. **cache** (lowest risk, self-contained): memcached + redis via Galaxy/local role; move Redis password to Vault; validate `redis-cli -a` ping and memcached stats. Establishes the Vault + role layout patterns used by the rest.
2. **nginx-multisite** (moderate): nginx + sites + TLS + hardening; port templates to Jinja2; replace custom resource; verify vhosts, redirects, headers, ufw, fail2ban, sshd config with `sshd -t`. Highest user-facing risk (firewall/SSH lockout) — rehearse in Vagrant/Molecule first.
3. **fastapi-tutorial** (moderate-high, most stateful): PostgreSQL + app deploy + systemd; switch to `community.postgresql`, non-root service user, pinned git ref, vaulted `.env`. Do last since it depends on the host being correctly provisioned and has the most secrets.
4. **Cutover & cleanup**: freeze Chef runs, apply Ansible to a fresh VM, diff service behavior, decommission Chef Solo artifacts (`solo.rb`, `solo.json`, `Berksfile`, `Policyfile*`, `vagrant-provision.sh`), update docs.

### Assumptions

- Target OS is **Ubuntu 22.04/24.04 LTS** (or Debian 12), inferred from apt/ufw/www-data/sites-available; the Vagrantfile's `generic/fedora42` is treated as stale/erroneous. If Fedora/RHEL 9 is the real target, firewall, nginx layout, fail2ban log paths, and package names must be reworked (and `ansible.posix.selinux` becomes relevant).
- `solo.json` values override cookbook attributes (Chef precedence), so document roots are `/var/www/<site>` unless the team decides otherwise; the conflict with `attributes/default.rb` (`/opt/server/<site>`) must be resolved explicitly.
- The `nginx` and `ssl_certificate` external cookbooks are effectively unused by the local cookbooks (nginx installed via OS package; SSL via openssl command); they are assumed vestigial and will not be migrated as roles.
- The custom `lineinfile` resource is unused by the recipes reviewed; assumed dead code — confirm before deleting.
- No existing production host state is imported; migration is a re-provision (fresh VM), not an in-place Chef→Ansible takeover. If in-place, add a pre-flight audit (installed packages, sshd config, existing certs).
- Secrets currently in git are compromised and must be rotated regardless of migration path.
- `fastapi_tutorial` upstream repo (`github.com/dibanez/fastapi_tutorial.git`, branch `main`) remains available; pin to a commit for reproducibility.
- `project-plan.md` describes the X2Ansible migration tool itself, not the target infrastructure; it is treated as process documentation, not a module to migrate.
- No cloud platform is in scope; libvirt/Vagrant is the dev/test environment only.
- TLS remains self-signed unless the team opts into ACME/real certs; HSTS with self-signed certs will cause browser warnings (already the case today).
- `Policyfile.lock.json` transitive deps (selinux 6.2.4 via redisio) are dropped on Ubuntu; re-add only if targeting SELinux-enforcing systems.
- Timeline assumes one engineer part-to-full time with Vagrant/libvirt available for testing; no CI/CD pipeline changes are included.
