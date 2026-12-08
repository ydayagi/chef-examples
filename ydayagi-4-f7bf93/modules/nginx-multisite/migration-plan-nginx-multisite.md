---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx‑multisite

**TLDR**: This cookbook configures a single Nginx web‑server with three HTTPS sites (`test.cluster.local`, `ci.cluster.local`, `status.cluster.local`). It installs security tooling (fail2ban, ufw), hardens the OS, generates self‑signed certificates for each site, creates document roots with a default `index.html`, and enables the sites through Nginx `sites‑available` / `sites‑enabled` symlinks.

## Service Type and Instances

**Service Type**: Web Server (Nginx)

**Configured Instances**:
- **test.cluster.local**: Primary web site for testing
  - Location/Path: `/opt/server/test`
  - Port/Socket: HTTP 80, HTTPS 443
  - Key Config: SSL enabled – cert `/etc/ssl/certs/test.cluster.local.crt`, key `/etc/ssl/private/test.cluster.local.key`
- **ci.cluster.local**: Continuous‑integration web UI
  - Location/Path: `/opt/server/ci`
  - Port/Socket: HTTP 80, HTTPS 443
  - Key Config: SSL enabled – cert `/etc/ssl/certs/ci.cluster.local.crt`, key `/etc/ssl/private/ci.cluster.local.key`
- **status.cluster.local**: Status‑page service
  - Location/Path: `/opt/server/status`
  - Port/Socket: HTTP 80, HTTPS 443
  - Key Config: SSL enabled – cert `/etc/ssl/certs/status.cluster.local.crt`, key `/etc/ssl/private/status.cluster.local.key`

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

The cookbook runs from **`cookbooks/nginx-multisite/recipes/default.rb`** which includes the following recipes in exact order:

1. **nginx-multisite::security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - `package[fail2ban]` – installs fail2ban.  
   - `package[ufw]` – installs ufw.  
   - `service[fail2ban]` – enable & start.  
   - `template[/etc/fail2ban/jail.local]` – source `fail2ban.jail.local.erb`.  
   - `execute[ufw_default_deny]` – `ufw --force default deny`.  
   - `execute[ufw_allow_ssh]` – `ufw allow ssh`.  
   - `execute[ufw_allow_http]` – `ufw allow http`.  
   - `execute[ufw_allow_https]` – `ufw allow https`.  
   - `execute[ufw_enable]` – `ufw --force enable`.  
   - `template[/etc/sysctl.d/99-security.conf]` – source `sysctl-security.conf.erb`.  
   - `execute[reload_sysctl]` – `sysctl -p /etc/sysctl.d/99-security.conf` (action `nothing`).  
   - Conditional `execute[disable root login]` – runs if `node['security']['ssh']['disable_root']` is true.  
   - Conditional `execute[disable password auth]` – runs if `node['security']['ssh']['password_auth'] == false`.  
   - `service[ssh]` – defined for possible notifications (no action).

2. **nginx-multisite::nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - `package[nginx]` – installs nginx.  
   - `template[/etc/nginx/nginx.conf]` – source `nginx.conf.erb`.  
   - `template[/etc/nginx/conf.d/security.conf]` – source `security.conf.erb`.  
   - `service[nginx]` – enable & start.  
   - **Loop over sites** (expanded):
     - `directory[/opt/server/test]` – create mode 0755.  
     - `cookbook_file[/opt/server/test/index.html]` – deploy static index page.  
     - `directory[/opt/server/ci]` – create mode 0755.  
     - `cookbook_file[/opt/server/ci/index.html]` – deploy static index page.  
     - `directory[/opt/server/status]` – create mode 0755.  
     - `cookbook_file[/opt/server/status/index.html]` – deploy static index page.

3. **nginx-multisite::ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - `package[openssl]` – installs openssl.  
   - `package[ca-certificates]` – installs ca‑certificates.  
   - `group[ssl-cert]` – creates group `ssl-cert`.  
   - `directory[/etc/ssl/certs]` – create if missing.  
   - `directory[/etc/ssl/private]` – create if missing.  
   - **Loop over sites** (expanded):
     - `execute[generate-ssl-cert-test.cluster.local]` – generates self‑signed cert/key for `test.cluster.local`, stores in `/etc/ssl/certs` & `/etc/ssl/private`, permissions 640, owner `root:ssl-cert`.  
     - `execute[generate-ssl-cert-ci.cluster.local]` – same for `ci.cluster.local`.  
     - `execute[generate-ssl-cert-status.cluster.local]` – same for `status.cluster.local`.

4. **nginx-multisite::sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - **Loop over sites** (expanded):
     - `template[/etc/nginx/sites-available/test.cluster.local]` – source `site.conf.erb` with variables for `test.cluster.local`.  
     - `link[/etc/nginx/sites-enabled/test.cluster.local]` – symlink to the site‑available file.  
     - `template[/etc/nginx/sites-available/ci.cluster.local]` – source `site.conf.erb` with variables for `ci.cluster.local`.  
     - `link[/etc/nginx/sites-enabled/ci.cluster.local]` – symlink to the site‑available file.  
     - `template[/etc/nginx/sites-available/status.cluster.local]` – source `site.conf.erb` with variables for `status.cluster.local`.  
     - `link[/etc/nginx/sites-enabled/status.cluster.local]` – symlink to the site‑available file.  
   - After loop: `file[/etc/nginx/sites-enabled/default]` – delete default site.

**Resource count summary (across all recipes):**  
- Packages: **5** (nginx, fail2ban, ufw, openssl, ca‑certificates)  
- Services: **2** (nginx, fail2ban) plus service resources for ssh & ufw (no actions)  
- Templates: **5** (nginx.conf, security.conf, site.conf, fail2ban.jail.local, sysctl-security.conf)  
- Directories: **5** (certificate path, private key path, three document roots)  
- Execute commands: **11** (4 ufw rules, sysctl reload, 2 SSH hardening commands, 3 SSL‑generation commands)  
- Links & files: **4** (three site‑enabled symlinks, one default site deletion)  
- Cookbook files: **3** (index.html per site)

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.  
**System package dependencies**: nginx, fail2ban, ufw, openssl, ca‑certificates.  
**Service dependencies**: systemd (or init) for `nginx` and `fail2ban`; `ssh` service referenced for potential notifications.

## Credentials

**Detection Summary**: **0** credentials detected across **0** files.

**Source**:
  - **Provider**: None detected
  - **URL**: N/A
  - **Path**: N/A

No credentials or secrets were detected in this cookbook. All configuration values appear to be non‑sensitive.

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
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssl/certs/test.cluster.local.crt`
- `/etc/ssl/certs/ci.cluster.local.crt`
- `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`
- `/etc/ssl/private/ci.cluster.local.key`
- `/etc/ssl/private/status.cluster.local.key`
- `/opt/server/test/index.html`
- `/opt/server/ci/index.html`
- `/opt/server/status/index.html`

**Service endpoints to check**:
- HTTP 80 and HTTPS 443 for `test.cluster.local`
- HTTP 80 and HTTPS 443 for `ci.cluster.local`
- HTTP 80 and HTTPS 443 for `status.cluster.local`

**Templates rendered**:
- `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local` (once)  
- `nginx.conf.erb` → `/etc/nginx/nginx.conf` (once)  
- `security.conf.erb` → `/etc/nginx/conf.d/security.conf` (once)  
- `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf` (once)  
- `site.conf.erb` → `/etc/nginx/sites-available/<site_name>` (3 times, once per site)

## Pre‑flight checks:
```bash
# 1. Verify Nginx service
systemctl status nginx
ps aux | grep nginx

# 2. Verify Fail2Ban service
systemctl status fail2ban
fail2ban-client status

# 3. Verify UFW firewall
ufw status verbose

# 4. Verify SSH hardening
grep '^PermitRootLogin' /etc/ssh/sshd_config
grep '^PasswordAuthentication' /etc/ssh/sshd_config

# 5. Verify sysctl security settings
sysctl -a | grep -E 'net.ipv4.ip_forward|net.ipv4.conf.all.rp_filter|net.ipv4.conf.default.rp_filter'

# 6. Verify each site’s document root and index page
for site in test ci status; do
  ls -l /opt/server/${site}/index.html
done

# 7. Verify generated certificates (all three sites)
for site in test.cluster.local ci.cluster.local status.cluster.local; do
  openssl x509 -noout -subject -in /etc/ssl/certs/${site}.crt
  openssl x509 -noout -dates -in /etc/ssl/certs/${site}.crt
done

# 8. Verify Nginx site configs and symlinks
for site in test.cluster.local ci.cluster.local status.cluster.local; do
  nginx -t -c /etc/nginx/nginx.conf
  ls -l /etc/nginx/sites-enabled/${site}
done

# 9. HTTP checks (plain)
for site in test.cluster.local ci.cluster.local status.cluster.local; do
  curl -I http://${site}/
done

# 10. HTTPS checks (TLS, ignoring self‑signed warning)
for site in test.cluster.local ci.cluster.local status.cluster.local; do
  curl -k -I https://${site}/
done
```