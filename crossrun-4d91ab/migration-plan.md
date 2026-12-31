# MIGRATION FROM CHEF TO ANSIBLE

**Executive summary**

The repository is a Chef‑based configuration that provisions three primary services:

1. **Cache layer** – installs and configures Memcached and Redis (with authentication).
2. **FastAPI tutorial application** – sets up a Python virtual environment, pulls a sample FastAPI repo, configures PostgreSQL, creates a systemd service, and injects secrets via an `.env` file.
3. **Nginx multi‑site front‑end** – installs Nginx, hardens the host (UFW, Fail2Ban, sysctl settings, SSH configuration), creates site directories, and provisions SSL certificates for multiple sub‑domains.

All cookbooks target Ubuntu ≥ 18.04 and CentOS ≥ 7 and rely on external community cookbooks (`nginx`, `memcached`, `redisio`, `ssl_certificate`). The overall migration complexity is **Medium** (≈ 3 cookbooks, moderate custom logic, and several security‑sensitive pieces). An estimated timeline of **4–6 weeks** is realistic for a small‑to‑mid‑size team, allowing for design, implementation, testing, and hand‑off.

---

## Module Migration Plan

This repository contains **Chef cookbooks** that must each be migrated to Ansible roles/playbooks.

### MODULE INVENTORY

| Module | Description | Path | Technology | Key Features |
|--------|-------------|------|------------|--------------|
| **cache** | Configures caching services – installs Memcached and Redis, sets Redis authentication, creates Redis log directory, and applies a custom Ruby block to clean up Redis config defaults. | `cookbooks/cache` | Chef | Memcached install, Redis authentication (`requirepass`), directory handling, config tweaks via ruby_block. |
| **fastapi-tutorial** | Deploys a FastAPI tutorial application: installs system packages, clones source repo, builds a Python virtualenv, installs dependencies, creates PostgreSQL database & user, writes `.env` with DB credentials, creates a systemd service for the app. | `cookbooks/fastapi-tutorial` | Chef | Python/venv provisioning, git checkout, PostgreSQL service & DB/user creation, secret handling in `.env`, systemd unit file. |
| **nginx-multisite** | Sets up Nginx with multi‑site SSL, hardens the host (UFW, Fail2Ban, sysctl, SSH hardening), creates per‑site document roots, provisions site index files, and includes additional security recipes. | `cookbooks/nginx-multisite` | Chef | Nginx install & templating, multi‑site configuration, SSL handling, firewall rules, fail2ban, sysctl tweaks, SSH root/password policies. |

**CRITICAL PATH VERIFICATION:** All module paths were confirmed from the repository tree and direct file reads of the entrypoint recipes (`default.rb`, `security.rb`, etc.). No additional modules were discovered.

---

### Infrastructure Files

| File | Purpose | Migration considerations |
|------|---------|--------------------------|
| `Berksfile` | Declares cookbook sources and version constraints for external dependencies. | Translate to Ansible Galaxy requirements (`requirements.yml`) or use Ansible Collections for equivalents. |
| `Policyfile.rb` | Defines the run‑list for the Chef client and pins cookbook versions. | Map to an Ansible playbook that includes the migrated roles in the same order (`cache`, `nginx-multisite`, `fastapi-tutorial`). |
| `Vagrantfile` | Provides a local VM definition for development/testing. | Convert to an Ansible‑compatible Vagrant provisioning step (or use `ansible_local` provisioner). |
| `vagrant-provision.sh` | Shell script that runs Chef Solo during `vagrant up`. | Replace with `ansible-playbook` command; ensure any prerequisite steps (e.g., installing Ansible) are included. |
| `solo.json` / `solo.rb` | Chef Solo configuration files used by Vagrant provisioning. | No longer needed; role/collection configuration will be handled by Ansible inventory and `ansible.cfg`. |

---

## Target Details

- **Operating System**: Both Ubuntu (≥ 18.04) and CentOS (≥ 7) are supported. For a unified target we recommend **RHEL 9 / Rocky 9** (compatible with CentOS 7). If the environment is Ubuntu‑centric, use **Ubuntu 22.04 LTS**. The plan assumes Red Hat‑compatible families for consistency with Ansible modules.
- **Virtual Machine Technology**: The repository uses Vagrant for local testing; no explicit hypervisor is locked‑in. Migration retains Vagrant for development, but production may run on any platform (bare‑metal, Cloud, or container). No changes required.
- **Cloud Platform**: No cloud‑specific resources (AWS, Azure, GCP) are present. The environment is on‑prem / generic VM.

---

## Migration Approach

### Key Dependencies to Address

| Dependency | Current Version Constraint | Ansible Equivalent |
|------------|----------------------------|-------------------|
| `nginx` | `~> 12.0` (Chef Supermarket) | Ansible built‑in `nginx` role from Ansible Galaxy (`geerlingguy.nginx`) or custom role. |
| `memcached` | `~> 6.0` | Ansible Galaxy `geerlingguy.memcached`. |
| `redisio` | `~> 7.2.4` | Ansible Galaxy `geerlingguy.redis`. |
| `ssl_certificate` | `~> 2.1` (commented) | Use Ansible `community.crypto` collection for certificate handling or Let’s Encrypt via `acme_certificate`. |
| `postgresql` (implicit) | System packages via `package` resource | Ansible `postgresql` role (`geerlingguy.postgresql`). |

All external cookbooks will be replaced by well‑maintained Ansible Galaxy roles or collections, minimizing custom code.

### Security Considerations

- **Redis authentication** – password `redis_secure_password_123` is hard‑coded in the `cache` recipe. Migrate to Ansible Vault; store the password securely and reference it in the Redis role variables.
- **FastAPI DB credentials** – `fastapi_password` appears in the `.env` file created by the cookbook. Move to Vault and template the `.env` using Jinja2.
- **SSH hardening** – node attributes control root login and password authentication. Translate to Ansible variables and use the `openssh_server` role or custom tasks. Ensure changes are idempotent.
- **UFW / Fail2Ban** – firewall and intrusion‑prevention configuration are executed via Chef resources. In Ansible, use the `ufw` module and the `fail2ban` role. Verify that rules are applied before the service is started.
- **Sysctl tweaks** – manage via the `sysctl` module; ensure values are persisted.
- **Certificates/SSL** – currently managed by an external `ssl_certificate` cookbook (commented). Determine how certificates are obtained (self‑signed vs. Let’s Encrypt) and replace with `community.crypto` modules.

### Technical Challenges

1. **Ruby Block for Redis Config Cleanup** – the Ruby block directly manipulates the Redis config file. Ansible will need a `lineinfile`/`replace` approach or a Jinja2 template to render a clean configuration without the unwanted directives.
2. **Dynamic Site Generation in Nginx** – the cookbook iterates over `node['nginx']['sites']` to create directories and site‑specific `index.html` files. In Ansible, this will be expressed with a `with_dict` loop and `copy`/`template` modules. The source files are stored under `cookbooks/nginx-multisite/files/default/<site>/index.html`; ensure they are packaged correctly.
3. **Idempotency of Service Reloads** – Chef uses `notifies` to trigger service reloads. Ansible must replicate this using `notify` handlers and ensure they trigger only when a change occurs.
4. **Cross‑Platform Package Managers** – the cookbooks use generic `package` resource which maps to `apt` on Ubuntu and `yum`/`dnf` on CentOS. Ansible tasks must use the `package` module with appropriate package names per OS (`python3-venv` vs `python3-virtualenv`, etc.).

### Migration Order

1. **Foundational Services** – `cache` (Memcached & Redis). These are low‑risk, required by other services, and have straightforward Ansible equivalents.
2. **Web Front‑End** – `nginx-multisite`. Requires firewall and SSH hardening (also covered by `cache`), but is largely independent; migration after cache ensures any upstream service (e.g., Redis) is already available.
3. **Application Layer** – `fastapi-tutorial`. Depends on PostgreSQL, which is installed via package manager; after the web server and caching layers are ready, migrate the app, paying special attention to secret handling.

---

## Assumptions

- The target environment will be a Linux VM (Ubuntu 22.04 or RHEL 9) with `sudo` privileges.
- No additional external services (cloud load balancers, managed DBs, etc.) are used beyond what is defined in the cookbooks.
- All required system packages exist in the default OS repositories.
- The `ssl_certificate` cookbook is not currently active; SSL certs will be managed via Let’s Encrypt or pre‑generated files.
- Secrets that appear in plain text (Redis password, DB password) will be migrated to Ansible Vault; no other hidden credentials exist.
- The Vagrant development environment is optional for CI; production will be provisioned directly via Ansible playbooks.
- No Puppet, Salt, or PowerShell artifacts are present in the repository.

---

## Next Steps

1. **Create Ansible Galaxy requirements file** (`requirements.yml`) matching the external cookbooks.
2. **Generate initial role skeletons** for `cache`, `nginx-multisite`, and `fastapi-tutorial` using `ansible-galaxy init`.
3. **Port each Chef recipe** to Ansible tasks, incorporating handlers, variables, and vault secrets.
4. **Build an inventory** that reflects supported OS families and defines group variables for package names.
5. **Write a top‑level playbook** (`site.yml`) that mirrors the Chef run‑list order.
6. **Validate** using the existing Vagrant box, then iterate with CI pipelines.
7. **Document** each role’s variables, defaults, and required secrets for future maintainers.

---

*Prepared by the Migration Planning Agent on 2026‑12‑14*