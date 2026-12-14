# MIGRATION FROM CHEF TO ANSIBLE

**Executive Summary**

The repository implements a small‑scale infrastructure stack using Chef. It consists of three primary cookbooks:
* **cache** – sets up Memcached and Redis with basic security hardening.
* **fastapi-tutorial** – deploys a FastAPI Python application, provisions a PostgreSQL database and creates a systemd service.
* **nginx-multisite** – installs Nginx, configures multiple SSL‑enabled virtual hosts, applies security hardening (UFW, Fail2Ban, SSH hardening) and manages site files.

All cookbooks target Ubuntu 18.04+/CentOS 7+ (as declared in `metadata.rb`). The provisioning workflow is driven by a Vagrant‑based development environment that runs Chef Solo via a `Vagrantfile` and `vagrant-provision.sh` script.

Migrating to Ansible will consolidate these responsibilities into role‑based playbooks while preserving the same OS support and external dependencies (nginx, memcached, redisio, PostgreSQL). The effort is **moderate** – three distinct functional domains, a few external cookbook dependencies, and custom Ruby logic that will need Ansible equivalents.

Estimated timeline (assuming a single engineer familiar with both Chef and Ansible):
* **Discovery & design** – 2 days
* **Role implementation** – 5 days (≈2 days per role + integration)
* **Testing in Vagrant** – 2 days
* **Documentation & hand‑over** – 1 day
* **Buffer** – 2 days

**Total:** ~12 working days.

---

## Module Migration Plan

This repository contains **Chef cookbooks** that need individual migration planning:

### MODULE INVENTORY

| Module | Description | Path | Technology | Key Features |
|--------|-------------|------|------------|--------------|
| **cache** | Configures caching services – installs Memcached and Redis, sets a Redis password, creates log directory, and applies a custom Ruby block to clean up unwanted Redis configuration directives. | `cookbooks/cache` | Chef | Memcached installation, Redis with authentication, log dir creation, config sanitisation via Ruby block |
| **fastapi-tutorial** | Deploys a FastAPI tutorial application: installs Python and system packages, pulls source from GitHub, creates a virtual environment, installs Python deps, provisions PostgreSQL database/user, writes an `.env` file, and creates a systemd service for the app. | `cookbooks/fastapi-tutorial` | Chef | Python & virtualenv setup, PostgreSQL DB & user creation, environment file, systemd unit, self‑contained demo app |
| **nginx-multisite** | Sets up Nginx with multiple SSL‑enabled sub‑domains, configures security hardening (UFW, Fail2Ban, SSH hardening), generates self‑signed certificates, and creates site‑specific configuration files from templates. | `cookbooks/nginx-multisite` | Chef | Nginx package + templated configs, multi‑site vhosts, automatic self‑signed cert generation, firewall (UFW) rules, Fail2Ban, sysctl hardening, SSH root‑login and password‑auth disabling |

**CRITICAL PATH VERIFICATION:** All paths above have been verified via the repository tree and direct file reads.

---

### Infrastructure Files

| File | Purpose | Migration Considerations |
|------|---------|--------------------------|
| `Berksfile` | Declares local and external cookbook sources; pins versions for `nginx`, `memcached`, `redisio`. | Replace with Ansible Galaxy `requirements.yml` (e.g., `geerlingguy.nginx`, `geerlingguy.memcached`, `geerlingguy.redis`). |
| `Policyfile.rb` | Defines policy run list and cookbook sources for Chef Solo. | Translate run‑list to an Ansible playbook that includes the three roles in order. |
| `Vagrantfile` | Spins up a Fedora 42 VM, forwards ports, provisions with `vagrant-provision.sh`. | Keep Vagrant for testing; adjust to use Ansible provisioner (`config.vm.provision "ansible"`). |
| `vagrant-provision.sh` | Bash script that installs Chef, runs `berks install`, and executes `chef-solo`. | Replace with Ansible installation steps (install `ansible` via pip/apt) and run the generated playbook. |
| `solo.rb` / `solo.json` | Chef Solo configuration and attribute data (run list, nginx sites, security flags). | Convert attribute data into Ansible inventory variables (group_vars / host_vars) and role defaults. |
| `project-plan.md` | High‑level project documentation (not code). | Keep as reference; update with Ansible‑specific design notes. |

---

## Target Details

* **Operating System** – The cookbooks support Ubuntu >= 18.04 and CentOS >= 7. The Vagrant box uses `generic/fedora42`; for production we recommend targeting RHEL 9 / CentOS Stream 9 (compatible with existing package names) and Ubuntu 20.04 LTS as the primary baseline.
* **Virtual Machine Technology** – Development uses Vagrant with the `libvirt` provider. No cloud‑specific resources are present, so the target remains on‑prem/VM‑based environments. Cloud platforms can be added later without affecting the core roles.
* **Cloud Platform** – Not specified.

---

## Migration Approach

### Key Dependencies to Address

| Dependency | Current Version / Constraint | Ansible Equivalent |
|------------|------------------------------|-------------------|
| `nginx` | `~> 12.0` (Chef Supermarket) | `geerlingguy.nginx` role (latest) |
| `memcached` | `~> 6.0` | `geerlingguy.memcached` role |
| `redisio` | `~> 7.2.4` | `geerlingguy.redis` role |
| `ssl_certificate` (commented) | `~> 2.1` | Handled via Ansible `openssl_certificate` module or custom OpenSSL commands |
| PostgreSQL (system packages) | `postgresql`, `postgresql-contrib`, `libpq-dev` | `geerlingguy.postgresql` role |
| Python & Pip | System packages | `ansible.builtin.package` + `ansible.builtin.pip` |

### Security Considerations

* **Credentials in clear text** – Redis password (`redis_secure_password_123`) and PostgreSQL user password (`fastapi_password`) are hard‑coded in recipes. Migration should move these to Ansible Vault encrypted variables (`vars/vault.yml`).
* **Self‑signed certificates** – Generated on‑the‑fly via OpenSSL commands. Ansible can replicate this using the `community.crypto.openssl_certificate` module, storing private keys with restricted permissions.
* **SSH hardening** – Disables root login and password auth based on node attributes. Replicate with the `ansible.posix.authorized_key` and `ansible.builtin.lineinfile` modules targeting `/etc/ssh/sshd_config`.
* **UFW & Fail2Ban** – Managed via Chef packages and templates. Use `ansible.builtin.ufw` module and `community.general.fail2ban` role.
* **File permissions** – Ensure all created files/directories retain the same ownership/mode (e.g., Redis log dir, systemd unit file). Use `ansible.builtin.file` module.

### Technical Challenges

1. **Ruby block logic for Redis config sanitisation** – Direct translation to Ansible requires either `lineinfile`/`replace` operations or a small custom script. Verify that the removed directives are not required by newer Redis versions.
2. **Dynamic site generation from attribute hash** – The Chef attributes (`node['nginx']['sites']`) are expressed in JSON within `solo.json`. In Ansible, this should become a dictionary variable (`nginx_sites:`) and looped over with the `template` module to produce site files and symlinks.
3. **Systemd unit creation with embedded heredoc** – Ansible’s `template` or `copy` module can render the unit file from a Jinja2 template; ensure the `ExecStart` line correctly references the virtualenv path.
4. **Ensuring idempotence for firewall rules and SSL cert generation** – Chef’s `execute` resources are guarded by `not_if`. Ansible modules provide idempotent behavior out‑of‑the‑box, but test cases must verify that repeated runs do not recreate certificates unnecessarily.

### Migration Order

1. **Infrastructure Foundations** – Set up Ansible collection dependencies, create the base playbook, and verify VM provisioning via Vagrant with Ansible provisioner.
2. **Cache Role (low risk)** – Port `cache` cookbook first. It has limited external interaction and will validate the Redis and Memcached Ansible roles.
3. **FastAPI Application Role (moderate complexity)** – Migrate the Python environment, PostgreSQL provisioning, and systemd service.
4. **Nginx‑Multisite Role (high complexity)** – Implements the most logic (templates, SSL cert generation, firewall, SSH hardening). Perform after the foundational roles are stable.

---

## Assumptions

* The target production environment will continue to use Ubuntu 20.04 LTS / RHEL 9 – package names and service management are compatible.
* No additional external services (e.g., external DNS, load balancers) are required beyond what the cookbooks configure.
* All required secret values are acceptable to be stored in Ansible Vault; no external secret management system (e.g., HashiCorp Vault) is mandated.
* The commented‑out `ssl_certificate` cookbook is not used; SSL handling is fully managed by the `nginx-multisite` cookbook.
* The Vagrant development box will be switched from Fedora 42 to an Ubuntu/CentOS base to match the OS support declared in the cookbooks; this will not affect functional parity.
* No Puppet, Salt, or PowerShell artifacts are present in the repository.

---

**Prepared by:** Migration Planning Agent
**Date:** 2026‑12‑14
