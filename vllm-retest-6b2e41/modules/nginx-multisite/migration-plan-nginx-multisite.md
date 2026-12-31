---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx‑multisite

**TLDR**: This cookbook installs and hardens an Nginx web‑server that serves three TLS‑enabled virtual hosts—`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`. It also configures Fail2Ban, UFW, system‑level SSH hardening, generates self‑signed certificates for each site, and creates simple `index.html` placeholders under each document root.

## Service Type and Instances

**Service Type**: Web Server (Nginx)

**Configured Instances**:
- **test.cluster.local**: Primary web site for testing
  - Location/Path: `/opt/server/test`
  - Port/Socket: `80 (HTTP), 443 (HTTPS)`
  - Key Config: SSL enabled, certificate `/etc/ssl/certs/test.cluster.local.crt`, private key `/etc/ssl/private/test.cluster.local.key`
- **ci.cluster.local**: Continuous‑integration web site
  - Location/Path: `/opt/server/ci`
  - Port/Socket: `80 (HTTP), 443 (HTTPS)`
  - Key Config: SSL enabled, certificate `/etc/ssl/certs/ci.cluster.local.crt`, private key `/etc/ssl/private/ci.cluster.local.key`
- **status.cluster.local**: Status dashboard site
  - Location/Path: `/opt/server/status`
  - Port/Socket: `80 (HTTP), 443 (HTTPS)`
  - Key Config: SSL enabled, certificate `/etc/ssl/certs/status.cluster.local.crt`, private key `/etc/ssl/private/status.cluster.local.key`

All three sites listen on the standard HTTP (80) and HTTPS (443) ports.

## File Structure

**MANDATORY: Preserve this section from the original plan.**
```
**Recipes**
cookbooks/nginx-multisite/recipes/default.rb
cookbooks/nginx-multisite/recipes/security.rb
cookbooks/nginx-multisite/recipes/nginx.rb
cookbooks/nginx-multisite/recipes/ssl.rb
cookbooks/nginx-multisite/recipes/sites.rb

**Providers**
# (none used by the reachable execution flow)

**Templates**
cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb
cookbooks/nginx-multisite/templates/default/nginx.conf.erb
cookbooks/nginx-multisite/templates/default/security.conf.erb
cookbooks/nginx-multisite/templates/default/site.conf.erb
cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb

**Attributes**
cookbooks/nginx-multisite/attributes/default.rb

**Files**
# No static files (cookbook_file) are present in the repository listing.
# The cookbook references index.html files that are expected to be provided
# by the consumer of the cookbook (e.g., via a file sync or separate
# cookbook), but they are not part of this cookbook's source tree.
```

## Module Explanation

The cookbook is executed via `nginx-multisite::default`. The resources run in the following order, with every loop fully expanded.

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Includes `nginx-multisite::security`
   - Includes `nginx-multisite::nginx`
   - Includes `nginx-multisite::ssl`
   - Includes `nginx-multisite::sites`

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - `package[fail2ban]` → `:install`
   - `package[ufw]` → `:install`
   - `service[fail2ban]` → `[:enable, :start]`
   - `template[/etc/fail2ban/jail.local]` → source `fail2ban.jail.local.erb`
   - `execute[ufw_default_deny]` → `ufw --force default deny`
   - `execute[ufw_allow_ssh]` → `ufw allow ssh`
   - `execute[ufw_allow_http]` → `ufw allow http`
   - `execute[ufw_allow_https]` → `ufw allow https`
   - `execute[ufw_enable]` → `ufw --force enable`
   - `template[/etc/sysctl.d/99-security.conf]` → source `sysctl-security.conf.erb`
   - `execute[reload_sysctl]` → `sysctl -p /etc/sysctl.d/99-security.conf` (action `:nothing`)
   - Conditional `if node['security']['ssh']['disable_root']` → `execute[disable root login]` runs `sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config`
   - Conditional `if node['security']['ssh']['password_auth'] == false` → `execute[disable password auth]` runs `sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config`
   - `service[ssh]` → `:nothing`

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - `package[nginx]` → `:install`
   - `template[/etc/nginx/nginx.conf]` → source `nginx.conf.erb`
   - `template[/etc/nginx/conf.d/security.conf]` → source `security.conf.erb`
   - `service[nginx]` → `[:enable, :start]`
   - **Loop over each site**:

     *test.cluster.local*  
     - `directory[/opt/server/test]` → creates document root, mode `0755`  
     - `cookbook_file[/opt/server/test/index.html]` → deploys placeholder `index.html` (source `test/index.html`)

     *ci.cluster.local*  
     - `directory[/opt/server/ci]` → creates document root, mode `0755`  
     - `cookbook_file[/opt/server/ci/index.html]` → deploys placeholder `index.html` (source `ci/index.html`)

     *status.cluster.local*  
     - `directory[/opt/server/status]` → creates document root, mode `0755`  
     - `cookbook_file[/opt/server/status/index.html]` → deploys placeholder `index.html` (source `status/index.html`)

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - `package[openssl]` → `:install`
   - `package[ca-certificates]` → `:install`
   - `group[ssl-cert]` → `:create`
   - `directory[/etc/ssl/certs]` → mode `0755`
   - `directory[/etc/ssl/private]` → mode `0710`
   - **Loop over each site**:

     *test.cluster.local*  
     - `execute[generate-ssl-cert-test.cluster.local]` runs:
       ```
       openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
         -keyout /etc/ssl/private/test.cluster.local.key \
         -out /etc/ssl/certs/test.cluster.local.crt \
         -subj "/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=test.cluster.local/emailAddress=admin@example.com"
       chmod 640 /etc/ssl/private/test.cluster.local.key
       chown root:ssl-cert /etc/ssl/private/test.cluster.local.key
       ```

     *ci.cluster.local*  
     - `execute[generate-ssl-cert-ci.cluster.local]` runs analogous command with `ci.cluster.local`.

     *status.cluster.local*  
     - `execute[generate-ssl-cert-status.cluster.local]` runs analogous command with `status.cluster.local`.

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - **Loop over each site**:

     *test.cluster.local*  
     - `template[/etc/nginx/sites-available/test.cluster.local]` → source `site.conf.erb`; variables: `server_name` = `test.cluster.local`, `document_root` = `/opt/server/test`, `ssl_enabled` = true, `cert_file` = `/etc/ssl/certs/test.cluster.local.crt`, `key_file` = `/etc/ssl/private/test.cluster.local.key`  
     - `link[/etc/nginx/sites-enabled/test.cluster.local]` → symlink to the file in `sites-available`

     *ci.cluster.local*  
     - `template[/etc/nginx/sites-available/ci.cluster.local]` → source `site.conf.erb`; variables set accordingly.  
     - `link[/etc/nginx/sites-enabled/ci.cluster.local]` → symlink.

     *status.cluster.local*  
     - `template[/etc/nginx/sites-available/status.cluster.local]` → source `site.conf.erb`; variables set accordingly.  
     - `link[/etc/nginx/sites-enabled/status.cluster.local]` → symlink.

   - After the loop:
     - `file[/etc/nginx/sites-enabled/default]` → `:delete` (removes the default site).

## Dependencies

- **External cookbook dependencies**: None detected.
- **System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates`
- **Service dependencies**: systemd services `nginx`, `fail2ban`, `ssh`; UFW command‑line interface.

## Credentials

**Detection Summary**: No credentials, secrets, or encrypted data bags are referenced by the reachable execution flow. All configuration values appear to be non‑sensitive.

**Source**:
  - **Provider**: None detected
  - **URL**: N/A
  - **Path**: N/A

## Checks for the Migration

**Files to verify**:
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local` (symlink)
- `/etc/nginx/sites-enabled/ci.cluster.local` (symlink)
- `/etc/nginx/sites-enabled/status.cluster.local` (symlink)
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/opt/server/test/index.html`
- `/opt/server/ci/index.html`
- `/opt/server/status/index.html`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`

**Service endpoints to check**:
- HTTP: port **80** for `test.cluster.local`, `ci.cluster.local`, `status.cluster.local`
- HTTPS: port **443** for `test.cluster.local`, `ci.cluster.local`, `status.cluster.local`

**Templates rendered**:
| Template                     | Rendered for                                 |
|------------------------------|----------------------------------------------|
| `fail2ban.jail.local.erb`    | 1 time → `/etc/fail2ban/jail.local`          |
| `nginx.conf.erb`             | 1 time → `/etc/nginx/nginx.conf`             |
| `security.conf.erb`          | 1 time → `/etc/nginx/conf.d/security.conf`   |
| `site.conf.erb`              | 3 times → one per site in `/etc/nginx/sites-available/` |
| `sysctl-security.conf.erb`   | 1 time → `/etc/sysctl.d/99-security.conf`    |

## Pre‑flight checks:
```bash
# 1️⃣ Nginx service
systemctl status nginx
nginx -t   # verify configuration syntax

# 2️⃣ Verify each site over HTTP
curl -I http://test.cluster.local/
curl -I http://ci.cluster.local/
curl -I http://status.cluster.local/

# 3️⃣ Verify each site over HTTPS (self‑signed certs)
curl -k -I https://test.cluster.local/
curl -k -I https://ci.cluster.local/
curl -k -I https://status.cluster.local/

# 4️⃣ Confirm SSL certificate files exist and are readable
ls -l /etc/ssl/certs/test.cluster.local.crt
ls -l /etc/ssl/certs/ci.cluster.local.crt
ls -l /etc/ssl/certs/status.cluster.local.crt
ls -l /etc/ssl/private/test.cluster.local.key
ls -l /etc/ssl/private/ci.cluster.local.key
ls -l /etc/ssl/private/status.cluster.local.key

# 5️⃣ Check document roots and placeholder pages
ls -l /opt/server/test
ls -l /opt/server/ci
ls -l /opt/server/status
curl -s http://test.cluster.local/ | grep -i "Welcome"
curl -s http://ci.cluster.local/ | grep -i "Welcome"
curl -s http://status.cluster.local/ | grep -i "Welcome"

# 6️⃣ Fail2Ban status
systemctl status fail2ban
fail2ban-client status

# 7️⃣ UFW firewall rules
ufw status verbose

# 8️⃣ SSH hardening checks
grep -E 'PermitRootLogin|PasswordAuthentication' /etc/ssh/sshd_config

# 9️⃣ Sysctl security settings
sysctl -a | grep -E 'net.ipv4.ip_forward|net.ipv4.conf.all.rp_filter'

# 🔟 Verify generated SSL certificate details (optional)
openssl x509 -noout -subject -in /etc/ssl/certs/test.cluster.local.crt
openssl x509 -noout -subject -in /etc/ssl/certs/ci.cluster.local.crt
openssl x509 -noout -subject -in /etc/ssl/certs/status.cluster.local.crt
```