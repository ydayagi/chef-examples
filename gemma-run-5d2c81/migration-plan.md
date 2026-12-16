# MIGRATION FROM CHEF TO ANSIBLE

This migration involves transitioning a set of infrastructure-as-code configurations from Chef (Solo/Policy) to Ansible. The scope includes a multi-site Nginx configuration with security hardening, a caching layer (Redis/Memcached), and a FastAPI application deployment.

The overall complexity is **Low to Moderate**. The repository uses a small number of custom cookbooks and depends on a few community cookbooks. The logic is primarily imperative (package installation, file management, and service control), which maps directly to Ansible modules.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Manages a multi-site Nginx reverse proxy/web server with dynamic site configuration, SSL certificate generation, and security hardening.
    - Path: cookbooks/nginx-multisite
    - Technology: Chef
    - Key Features: 
        - Dynamic site creation based on attributes.
        - Self-signed SSL certificate generation via OpenSSL.
        - Security hardening via `ufw`, `fail2ban`, and `sysctl` tuning.
        - SSH hardening (disabling root login and password authentication).

- **cache**:
    - Description: Deploys and configures caching services including Memcached and Redis.
    - Path: cookbooks/cache
    - Technology: Chef
    - Key Features: 
        - Installation of Memcached.
        - Installation and custom configuration of Redis (including security password and a custom Ruby block to strip specific config lines).

- **fastapi-tutorial**:
    - Description: Deploys a FastAPI application from a GitHub repository, including its runtime environment and database.
    - Path: cookbooks/fastapi-tutorial
    - Technology: Chef
    - Key Features: 
        - Python 3 environment setup with `venv`.
        - PostgreSQL database and user provisioning.
        - Systemd service management for the uvicorn server.
        - Application environment configuration via `.env` file.

### Infrastructure Files

- `Berksfile` / `Policyfile.rb`: Defines dependencies on community cookbooks (`nginx`, `memcached`, `redisio`). These will be replaced by Ansible roles (e.g., `geerlingguy.nginx`).
- `solo.json`: Contains the site-specific configuration and attributes. This will be migrated to Ansible `group_vars` or `host_vars`.
- `Vagrantfile`: Defines the local development environment. Can be kept or updated to use the Ansible provisioner.
- `vagrant-provision.sh`: Initial shell bootstrapping script.

### Target Details

- **Operating System**: Ubuntu/Debian (inferred from `apt` packages like `python3-pip`, `ufw`, and `/etc/nginx/sites-available` structure).
- **Virtual Machine Technology**: Vagrant (explicitly stated in `Vagrantfile`).
- **Cloud Platform**: Not specified (local VM environment).

## Migration Approach

### Key Dependencies to Address
- **nginx (community cookbook)**: Replace with `ansible.builtin.apt` and the `nginx` Ansible role or custom templates.
- **memcached (community cookbook)**: Replace with `ansible.builtin.apt` and `ansible.builtin.service`.
- **redisio (community cookbook)**: Replace with `ansible.builtin.apt` and a custom Redis configuration template to handle the specific `gsub` logic found in the Chef recipe.

### Security Considerations
- **Firewall & Intrusion Prevention**: `ufw` and `fail2ban` configurations must be migrated to Ansible's `community.general.ufw` and `ansible.builtin.template`.
- **SSH Hardening**: The `sed` operations on `sshd_config` should be replaced by the `ansible.builtin.lineinfile` or `ansible.builtin.replace` modules.
- **Vault/secrets management**:
    - **Hardcoded Credentials**: The source repository contains hardcoded passwords (e.g., `redis_secure_password_123`, `fastapi_password`). These **must** be moved to `ansible-vault`.
    - **SSL Certificates**: Self-signed certificates are generated on-the-fly. This logic should be moved to an Ansible task using the `community.crypto` collection.

### Technical Challenges
- **Redis Config Hacking**: The `ruby_block "fix_redis_config"` in `cookbooks/cache` performs regex replacements on the config file. This should be handled by a clean Jinja2 template in Ansible rather than post-processing the file.
- **Dynamic Site Generation**: The loop over `node['nginx']['sites']` needs to be replicated using Ansible's `loop` keyword and a site configuration template.

### Migration Order
1. **Common/Security**: Migrate the security hardening (UFW, SSH, sysctl) as it provides the baseline for all nodes.
2. **Cache Layer**: Migrate the `cache` cookbook (Memcached/Redis) as the application depends on these.
3. **Application**: Migrate `fastapi-tutorial` (PostgreSQL and Python app).
4. **Web Layer**: Migrate `nginx-multisite` last, as it routes traffic to the application.

### Assumptions
- The target environment is Ubuntu/Debian based on the use of `ufw` and `apt`-style package naming.
- The `fastapi-tutorial` is intended to run as root (as seen in the systemd service file), though this should be reviewed for security improvements during migration.
- The community cookbooks (`nginx`, `memcached`, `redisio`) provide standard installations that can be replicated by basic Ansible roles.
