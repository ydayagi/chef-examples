# MIGRATION FROM CHEF TO ANSIBLE

**Executive Summary**

The source repository is a Chef‑based infrastructure codebase that provisions three distinct functional areas:
1. **Cache services** – Memcached and Redis (including a hard‑coded Redis password).
2. **FastAPI tutorial application** – Python virtual‑env, PostgreSQL database, systemd service, and an environment file containing credentials.
3. **NGINX multi‑site web front‑end** – NGINX core, per‑site configuration, SSL (self‑signed), firewall (ufw), intrusion‑prevention (fail2ban), and SSH hardening.

The repo also includes Vagrant tooling that spins up a Fedora 42 VM for local testing and a Policyfile/Berksfile that pulls in external community cookbooks (`nginx`, `memcached`, `redisio`, `ssl_certificate`).

Overall migration scope is modest – three cookbooks (~1 500 lines of Chef DSL) but with a mix of package management, templating, service configuration, and security hardening. Estimated effort is **2 – 3 weeks** for a small team (2‑3 engineers) including design, development of Ansible roles, testing, and knowledge transfer.

---

## Module Migration Plan

This repository contains **Chef** cookbooks that need individual migration planning:

### MODULE INVENTORY

- **cache**
  - **Description**: Configures caching services – installs `memcached`, sets up a Redis server with a hard‑coded password, ensures a Redis log directory, and applies a Ruby block to clean up unwanted Redis configuration lines.
  - **Path**: `cookbooks/cache`
  - **Technology**: Chef
  - **Key Features**: Memcached inclusion, RedisIO dependency, custom Redis password, log directory creation, configuration sanitisation.

- **fastapi-tutorial**
  - **Description**: Deploys a FastAPI example application. Installs Python 3, system packages, clones a Git repo, creates a virtual environment, installs Python deps, provisions PostgreSQL, creates DB/user, writes a `.env` file with DB credentials, creates a systemd service for the app, and ensures the service runs.
  - **Path**: `cookbooks/fastapi-tutorial`
  - **Technology**: Chef
  - **Key Features**: Python/virtualenv setup, PostgreSQL service & DB/user creation, credential handling in `.env`, systemd unit file generation.

- **nginx-multisite**
  - **Description**: Sets up NGINX serving multiple SSL‑enabled sites. Installs NGINX, installs and configures Fail2Ban and UFW, generates self‑signed certificates per site, creates site‑specific NGINX config files, manages firewall rules, applies SSH hardening, and ensures services are enabled.
  - **Path**: `cookbooks/nginx-multisite`
  - **Technology**: Chef
  - **Key Features**: Multi‑site templating, SSL certificate generation, Fail2Ban, UFW firewall rules, sysctl security tweaks, SSH root‑login & password‑auth disabling.

**CRITICAL PATH VERIFICATION:** All modules listed above have been confirmed by inspecting the repository tree and reading their entrypoint recipes (`default.rb` and primary supporting recipes).

---

### Infrastructure Files

- **Berksfile** – Declares local cookbooks and external dependencies (`nginx`, `memcached`, `redisio`).
- **Policyfile.rb** – Defines the run list (`nginx-multisite::default`, `cache::default`, `fastapi-tutorial::default`) and locked‑in external cookbooks.
- **Policyfile.lock.json** – Pin‑points exact versions of external cookbooks (useful for Ansible role version matching).
- **Vagrantfile** – Spins up a Fedora 42 VM (libvirt provider) with networking, port forwarding, and a provisioning shell script.
- **vagrant-provision.sh** – Installs Chef, Berkshelf, vendors cookbooks, then runs `chef-solo` with `solo.rb`/`solo.json`.
- **solo.rb / solo.json** – Chef‑Solo configuration; `solo.json` contains attribute data for NGINX sites, SSL paths, and security settings.

---

## Target Details

- **Operating System**: Development VM uses **Fedora 42** (as defined in `Vagrantfile`). The cookbooks declare support for Ubuntu >= 18.04 and CentOS >= 7, so the production target is likely a RHEL‑family distro. For the migration we will standardise on **Fedora 42 / RHEL 9** (compatible with both). 
- **Virtual Machine Technology**: Libvirt (via Vagrant `libvirt` provider). No cloud‑specific tooling is present.
- **Cloud Platform**: Not specified – the repo is platform‑agnostic (no AWS, Azure, or GCP SDK usage).

---

## Migration Approach

### Key Dependencies to Address

- **External Cookbooks**
  - `nginx` (~> 12.0) → map to Ansible `nginx` role (e.g., `geerlingguy.nginx`).
  - `memcached` (~> 6.0) → map to Ansible `memcached` role.
  - `redisio` (~> 7.2.4) → map to Ansible `redis` role (or custom role for the password & config tweaks).
  - `ssl_certificate` (~> 2.1) – not used directly in our repo but referenced; replace with Ansible `openssl_certificate` module or custom tasks.

- **Chef‑Specific Artifacts**
  - `metadata.rb` files provide version and support matrix – capture these as role metadata (e.g., `galaxy_info`).
  - Ruby blocks for file manipulation → replace with Ansible `lineinfile` or `replace` modules.

### Security Considerations

- **Plain‑text passwords**
  - Redis password (`redis_secure_password_123`) in `cache/recipes/default.rb`.
  - PostgreSQL user/password (`fastapi_password`) in `fastapi-tutorial/recipes/default.rb` and written to `.env`.
  - These should be vaulted using **Ansible Vault** or sourced from an external secret manager (e.g., HashiCorp Vault, AWS Secrets Manager).
- **Self‑signed certificates**
  - Generated per site via `openssl` in `nginx-multisite`. In Ansible we can use the `openssl_certificate` module; consider moving to a proper CA‑signed cert for production.
- **SSH hardening & firewall**
  - Rules implemented via `execute` resources and templated `sysctl` files – translate to Ansible `sysctl`, `ufw` (or `firewalld` on RHEL) tasks.
- **Fail2Ban configuration** – templated file; migrate to Ansible using the `template` module and ensure service handling.

### Technical Challenges

| Challenge | Description | Mitigation |
|-----------|-------------|------------|
| **Ruby block configuration edits** | Direct file content manipulation using Ruby is not directly portable. | Use Ansible `replace`/`lineinfile` with precise regexes; unit‑test on a copy of the config before applying. |
| **Conditional SSH hardening** | Chef uses node attributes to decide on root login and password auth. | Preserve the same logic with Ansible `when` statements based on variables defined in `group_vars/all.yml`. |
| **Multi‑site NGINX templating** | Complex Jinja2 rendering needed for per‑site configs and SSL variables. | Create an Ansible role `nginx_multisite` with a Jinja2 template (`site.conf.j2`) and loop over a dictionary of sites (derived from `solo.json`). |
| **Berkshelf dependency vendoring** | Current workflow vendors external cookbooks into a `cookbooks/` folder. | In Ansible, rely on Galaxy roles (declared in `requirements.yml`) rather than vendoring. |
| **Vagrant provisioning script** | Shell script mixes OS‑specific `apt-get` with Fedora VM (which uses `dnf`). | Update the Vagrantfile or provisioning script for Fedora (`dnf`) – for Ansible, replace with an Ansible playbook run via `ansible-playbook -i inventory`. |

### Migration Order

1. **Cache (low risk)** – Simple package installs and directory creation; convert to `memcached` and `redis` roles first to verify credential handling.
2. **NGINX Multi‑site (moderate complexity)** – Introduces templating, SSL generation, firewall, and SSH hardening. Migrate after cache to have backing services ready.
3. **FastAPI Tutorial (high complexity)** – Depends on PostgreSQL (system package) and the web front‑end; migrate last so that the web layer is already in place.

---

## Assumptions

- The production environment will be a RHEL‑compatible OS (Fedora 42 / RHEL 9). Adjust package managers (`dnf` vs `apt`) accordingly.
- No hidden secrets beyond those visible in the source files; any additional credentials will be supplied separately and stored in Ansible Vault.
- External community cookbooks map cleanly to widely‑used Ansible Galaxy roles; if a role is missing, a lightweight custom role will be created.
- The Vagrant test environment is representative of the target environment; any Fedora‑specific quirks will be addressed during testing.
- All attribute data currently defined in `solo.json` will be migrated to Ansible `group_vars` (or `host_vars`) dictionaries.

---

## Next Steps

1. **Create Ansible role skeletons** (`cache`, `fastapi_tutorial`, `nginx_multisite`) using `ansible-galaxy init`.
2. **Translate Berksfile/Policyfile dependencies** into an Ansible `requirements.yml` referencing Galaxy roles.
3. **Migrate each cookbook** following the order above, committing each role with accompanying tests.
4. **Vault sensitive variables** (`redis_password`, `postgres_password`, etc.).
5. **Update Vagrantfile** to execute Ansible provisioner instead of Chef‑Solo.
6. **Run integration tests** in the Fedora VM, iterate, and document any gaps.

---

*Prepared by the Migration Planning Agent – 2026‑12‑08*