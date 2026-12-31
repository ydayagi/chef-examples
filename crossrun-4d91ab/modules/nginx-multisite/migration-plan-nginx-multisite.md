---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx‑multisite

**TLDR**: This cookbook configures an Nginx web‑server to serve three distinct HTTPS sites (`test.cluster.local`, `ci.cluster.local`, `status.cluster.local`). It hardens the host (Fail2Ban, UFW, SSH tweaks, sysctl), installs Nginx, generates self‑signed certificates for each site, provisions document roots with a default `index.html`, and enables the site configurations.

## Service Type and Instances

**Service Type**: Web Server (NGINX)

**Configured Instances**:
- **test.cluster.local**: Primary HTTPS site – `test`
  - Location/Path: `/opt/server/test`
  - Port/Socket: `80 (HTTP), 443 (HTTPS)`
  - Key Config: SSL enabled, certificate `/etc/ssl/certs/test.cluster.local.crt`, key `/etc/ssl/private/test.cluster.local.key`
- **ci.cluster.local**: Continuous‑integration HTTPS site – `ci`
  - Location/Path: `/opt/server/ci`
  - Port/Socket: `80 (HTTP), 443 (HTTPS)`
  - Key Config: SSL enabled, certificate `/etc/ssl/certs/ci.cluster.local.crt`, key `/etc/ssl/private/ci.cluster.local.key`
- **status.cluster.local**: Status‑page HTTPS site – `status`
  - Location/Path: `/opt/server/status`
  - Port/Socket: `80 (HTTP), 443 (HTTPS)`
  - Key Config: SSL enabled, certificate `/etc/ssl/certs/status.cluster.local.crt`, key `/etc/ssl/private/status.cluster.local.key`

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```
cookbooks/nginx-multisite/recipes/default.rb
cookbooks/nginx-multisite/recipes/security.rb
cookbooks/nginx-multisite/recipes/nginx.rb
cookbooks/nginx-multisite/recipes/ssl.rb
cookbooks/nginx-multisite/recipes/sites.rb

cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb
cookbooks/nginx-multisite/templates/default/nginx.conf.erb
cookbooks/nginx-multisite/templates/default/security.conf.erb
cookbooks/nginx-multisite/templates/default/site.conf.erb
cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb

cookbooks/nginx-multisite/attributes/default.rb
```

## Module Explanation

The cookbook runs **`nginx-multisite::default`** which includes four sub‑recipes in the exact order shown below. All resource paths are prefixed with the full cookbook root (`cookbooks/nginx-multisite/...`).

1. **`cookbooks/nginx-multisite/recipes/security.rb`**
   - Installs `fail2ban` and `ufw` packages.
   - Enables and starts `fail2ban` service.
   - Renders `/etc/fail2ban/jail.local` from `fail2ban.jail.local.erb`.
   - Executes UFW commands to set default deny, allow SSH, HTTP, HTTPS, and enable the firewall.
   - Renders `/etc/sysctl.d/99-security.conf` from `sysctl-security.conf.erb` and reloads sysctl.
   - Conditionally disables SSH root login and password authentication via `sed` based on node attributes.
   - Defines a `service[ssh]` resource as a notification target.

2. **`cookbooks/nginx-multisite/recipes/nginx.rb`**
   - Installs the `nginx` package.
   - Renders `/etc/nginx/nginx.conf` from `nginx.conf.erb`.
   - Renders `/etc/nginx/conf.d/security.conf` from `security.conf.erb`.
   - Enables and starts the `nginx` service.
   - **Loop expanded for each site**:
     - `directory[/opt/server/test]` – create mode `0755`.
     - `cookbook_file[/opt/server/test/index.html]` – site‑specific default index.
     - `directory[/opt/server/ci]` – create mode `0755`.
     - `cookbook_file[/opt/server/ci/index.html]` – site‑specific default index.
     - `directory[/opt/server/status]` – create mode `0755`.
     - `cookbook_file[/opt/server/status/index.html]` – site‑specific default index.

3. **`cookbooks/nginx-multisite/recipes/ssl.rb`**
   - Installs `openssl` and `ca-certificates` packages.
   - Creates group `ssl-cert`.
   - Ensures directories `/etc/ssl/certs` (mode `0755`) and `/etc/ssl/private` (mode `0710`) exist.
   - **Loop expanded for each site**:
     - `execute[generate-ssl-cert-test.cluster.local]` – runs `openssl req` to create a self‑signed cert and key for `test.cluster.local`, then sets permissions.
     - `execute[generate-ssl-cert-ci.cluster.local]` – same for `ci.cluster.local`.
     - `execute[generate-ssl-cert-status.cluster.local]` – same for `status.cluster.local`.

4. **`cookbooks/nginx-multisite/recipes/sites.rb`**
   - **Loop expanded for each site**:
     - `template[/etc/nginx/sites-available/test.cluster.local]` – rendered from `site.conf.erb` with variables `server_name=test.cluster.local`, `document_root=/opt/server/test`, `ssl_enabled=true`, `cert_file=/etc/ssl/certs/test.cluster.local.crt`, `key_file=/etc/ssl/private/test.cluster.local.key`.
     - `link[/etc/nginx/sites-enabled/test.cluster.local]` – symlink to the file in `sites-available`.
     - `template[/etc/nginx/sites-available/ci.cluster.local]` – same pattern for `ci`.
     - `link[/etc/nginx/sites-enabled/ci.cluster.local]` – symlink for `ci`.
     - `template[/etc/nginx/sites-available/status.cluster.local]` – same pattern for `status`.
     - `link[/etc/nginx/sites-enabled/status.cluster.local]` – symlink for `status`.
   - Deletes the default Nginx site: `file[/etc/nginx/sites-enabled/default]` with action `:delete`.

All resources are executed in the order listed above; the expanded loops guarantee that the three sites are processed identically.

## Dependencies

- **External cookbook dependencies**: None
- **System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates`
- **Service dependencies**: `nginx`, `fail2ban`, `ssh` (notify target), `ufw` (via `execute`)

## Credentials

**Detection Summary**: No credentials, secrets, or encrypted data bag items were referenced in the reachable execution flow of this cookbook.

**Source**  
- **Provider**: None detected

### No credentials detected
All configuration values are non‑sensitive. If authentication (e.g., basic‑auth) is added later, secrets should be supplied via a secret manager such as Ansible Vault.

## Checks for the Migration

**Files to verify**
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- Document roots:
  - `/opt/server/test/index.html`
  - `/opt/server/ci/index.html`
  - `/opt/server/status/index.html`
- SSL certificates and keys:
  - `/etc/ssl/certs/test.cluster.local.crt`
  - `/etc/ssl/private/test.cluster.local.key`
  - `/etc/ssl/certs/ci.cluster.local.crt`
  - `/etc/ssl/private/ci.cluster.local.key`
  - `/etc/ssl/certs/status.cluster.local.crt`
  - `/etc/ssl/private/status.cluster.local.key`

**Service endpoints to check**

| Service | Port(s) | Expected State |
|---------|---------|----------------|
| Nginx   | 80, 443 | Listening on both ports; each site responds to its server name |
| Fail2Ban| —      | Service enabled & running |
| UFW     | —      | Firewall active; rules for `ssh`, `http`, `https` present; default deny policy enforced |

**Templates rendered**

| Template                     | Render Count |
|------------------------------|--------------|
| `fail2ban.jail.local.erb`    | 1 |
| `nginx.conf.erb`             | 1 |
| `security.conf.erb`          | 1 |
| `site.conf.erb`              | 3 |
| `sysctl-security.conf.erb`   | 1 |

## Pre‑flight Checks:
```bash
# 1. Nginx service & basic connectivity
systemctl status nginx
ss -tlnp | grep -E ':80|:443' | grep nginx

# HTTP checks (plain)
curl -I http://test.cluster.local/
curl -I http://ci.cluster.local/
curl -I http://status.cluster.local/

# HTTPS checks (self‑signed, ignore verification)
curl -k -I https://test.cluster.local/
curl -k -I https://ci.cluster.local/
curl -k -I https://status.cluster.local/

# 2. Verify site files exist
for d in /opt/server/test /opt/server/ci /opt/server/status; do
  if [[ -f "$d/index.html" ]]; then
    echo "$d/index.html exists"
  else
    echo "MISSING: $d/index.html"
  fi
done

# 3. SSL certificate presence and permissions
for site in test.cluster.local ci.cluster.local status.cluster.local; do
  cert="/etc/ssl/certs/${site}.crt"
  key="/etc/ssl/private/${site}.key"
  if [[ -f "$cert" ]]; then
    echo "$cert exists"
  else
    echo "MISSING: $cert"
  fi
  if [[ -f "$key" ]]; then
    echo "$key exists (perm $(stat -c %a $key))"
  else
    echo "MISSING: $key"
  fi
done

# 4. Fail2Ban status
systemctl status fail2ban
fail2ban-client status

# 5. UFW firewall status
ufw status verbose

# 6. SSH hardening verification
grep -E 'PermitRootLogin|PasswordAuthentication' /etc/ssh/sshd_config

# 7. Sysctl security settings verification
sysctl -a | grep -E 'net.ipv4.ip_forward|kernel.randomize_va_space'
```

All checks must succeed for each distinct site and for the host hardening components. If any check fails, revisit the corresponding recipe or Ansible task.