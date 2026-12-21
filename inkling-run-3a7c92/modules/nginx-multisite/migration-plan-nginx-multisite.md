---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures a single Ubuntu/CentOS nginx web server hosting three SSL-enabled virtual hosts (`test.cluster.local`, `ci.cluster.local`, `status.cluster.local`), each serving a static site from its own document root under `/opt/server/`, with HTTP→HTTPS redirection, self-signed certificates, and a full security-hardening layer (fail2ban, UFW firewall, sysctl hardening, SSH hardening). There is exactly one nginx instance with three vhosts; there are no data bags, vaults, or external secrets — TLS keys are generated locally with openssl.

## Service Type and Instances

**Service Type**: Web Server (nginx) with security hardening (fail2ban, UFW, sysctl, sshd)

**Configured Instances** (3 vhosts, all defined in `default['nginx']['sites']` in `attributes/default.rb`, all with `ssl_enabled: true`):

- **test.cluster.local**: Static test site
  - Location/Path: `/opt/server/test` (document root, owner/group `www-data`, mode 0755, recursive)
  - Port/Socket: 80 (HTTP → 301 redirect to HTTPS) and 443 (HTTPS, TLS 1.2/1.3)
  - Key Config: `/etc/nginx/sites-available/test.cluster.local` symlinked to `/etc/nginx/sites-enabled/test.cluster.local`; cert `/etc/ssl/certs/test.cluster.local.crt`; key `/etc/ssl/private/test.cluster.local.key`; access log `/var/log/nginx/test.cluster.local_access.log`; error log `/var/log/nginx/test.cluster.local_error.log`; static file `/opt/server/test/index.html`

- **ci.cluster.local**: Static CI site
  - Location/Path: `/opt/server/ci` (document root, owner/group `www-data`, mode 0755, recursive)
  - Port/Socket: 80 (HTTP → 301 redirect) and 443 (HTTPS, TLS 1.2/1.3)
  - Key Config: `/etc/nginx/sites-available/ci.cluster.local` symlinked to `/etc/nginx/sites-enabled/ci.cluster.local`; cert `/etc/ssl/certs/ci.cluster.local.crt`; key `/etc/ssl/private/ci.cluster.local.key`; access log `/var/log/nginx/ci.cluster.local_access.log`; error log `/var/log/nginx/ci.cluster.local_error.log`; static file `/opt/server/ci/index.html`

- **status.cluster.local**: Static status site
  - Location/Path: `/opt/server/status` (document root, owner/group `www-data`, mode 0755, recursive)
  - Port/Socket: 80 (HTTP → 301 redirect) and 443 (HTTPS, TLS 1.2/1.3)
  - Key Config: `/etc/nginx/sites-available/status.cluster.local` symlinked to `/etc/nginx/sites-enabled/status.cluster.local`; cert `/etc/ssl/certs/status.cluster.local.crt`; key `/etc/ssl/private/status.cluster.local.key`; access log `/var/log/nginx/status.cluster.local_access.log`; error log `/var/log/nginx/status.cluster.local_error.log`; static file `/opt/server/status/index.html`

**Security-layer components** (from `default['security']` collection, 3 items: `fail2ban`, `ufw`, `ssh`):
- **fail2ban**: enabled (`default['security']['fail2ban']['enabled'] = true`), jail config at `/etc/fail2ban/jail.local`
- **ufw**: enabled (`default['security']['ufw']['enabled'] = true`), default-deny incoming with allow rules for ssh/http/https
- **ssh**: `disable_root = true`, `password_auth = false` (both applied via sed edits to `/etc/ssh/sshd_config`)

## File Structure

**Recipes:**
```
cookbooks/nginx-multisite/recipes/default.rb
cookbooks/nginx-multisite/recipes/security.rb
cookbooks/nginx-multisite/recipes/nginx.rb
cookbooks/nginx-multisite/recipes/ssl.rb
cookbooks/nginx-multisite/recipes/sites.rb
```

**Providers:**
```
(none — no custom resources are used in the execution flow; resources/lineinfile.rb exists but is never referenced by any recipe)
```

**Templates:**
```
cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb
cookbooks/nginx-multisite/templates/default/nginx.conf.erb
cookbooks/nginx-multisite/templates/default/security.conf.erb
cookbooks/nginx-multisite/templates/default/site.conf.erb
cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb
```

**Attributes:**
```
cookbooks/nginx-multisite/attributes/default.rb
```

**Files:**
```
cookbooks/nginx-multisite/files/default/test/index.html
cookbooks/nginx-multisite/files/default/ci/index.html
cookbooks/nginx-multisite/files/default/status/index.html
```

Note: `metadata.rb` declares `supports 'ubuntu' >= 18.04` and `supports 'centos' >= 7.0`, version 1.0.0, no cookbook dependencies. `resources/lineinfile.rb` is an unused custom resource and should be excluded from the migration. (These two files were outside the analyzed set; their existence/contents are unverified and should be confirmed during migration. The execution tree confirms no custom resource is invoked anywhere, so the exclusion is consistent but should be treated as an assumption to confirm, not as analysis-backed fact.)

## Module Explanation

The cookbook performs operations in this order (from `recipes/default.rb`: `security` → `nginx` → `ssl` → `sites`):

1. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs packages `fail2ban` and `ufw` (single `package` resource with array `%w[fail2ban ufw]`)
   - Enables and starts service `fail2ban`
   - Deploys template `fail2ban.jail.local.erb` → `/etc/fail2ban/jail.local` (mode 0644, notifies `restart` on `service[fail2ban]`, delayed). Jail contents: `[DEFAULT]` bantime=3600, findtime=600, maxretry=3, backend=auto; `[sshd]` enabled, port=ssh, logpath=/var/log/auth.log, maxretry=3; `[nginx-http-auth]` enabled, port=http,https, logpath=/var/log/nginx/*error.log, maxretry=3; `[nginx-limit-req]` enabled, port=http,https, logpath=/var/log/nginx/*error.log, maxretry=10; `[nginx-botsearch]` enabled, port=http,https, logpath=/var/log/nginx/*access.log, maxretry=2
   - Executes `ufw_default_deny`: `ufw --force default deny` (guard: `not_if 'ufw status | grep -q "Default: deny"'`)
   - Executes `ufw_allow_ssh`: `ufw allow ssh` (guard: `not_if 'ufw status | grep -q "22/tcp"'`)
   - Executes `ufw_allow_http`: `ufw allow http` (guard: `not_if 'ufw status | grep -q "80/tcp"'`)
   - Executes `ufw_allow_https`: `ufw allow https` (guard: `not_if 'ufw status | grep -q "443/tcp"'`)
   - Executes `ufw_enable`: `ufw --force enable` (guard: `not_if 'ufw status | grep -q "Status: active"'`)
   - Deploys template `sysctl-security.conf.erb` → `/etc/sysctl.d/99-security.conf` (mode 0644, notifies `run` on `execute[reload_sysctl]`, delayed). Hardening: rp_filter=1, ignore ICMP redirects (v4/v6, all/default), no send redirects, no source routing, log_martians=1, `icmp_echo_ignore_all=1`, `icmp_echo_ignore_broadcasts=1`, IPv6 disabled (all/default/lo), TCP SYN cookies=1, `tcp_max_syn_backlog=2048`, `tcp_synack_retries=2`, `tcp_syn_retries=5`
   - Declares `execute[reload_sysctl]` (`sysctl -p /etc/sysctl.d/99-security.conf`) with action `:nothing` (only triggered by the sysctl template notification)
   - Conditional (`if node['security']['ssh']['disable_root']` — true): executes `disable root login`: `sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config` (guard: `not_if "grep -q '^PermitRootLogin no' /etc/ssh/sshd_config"`, notifies `restart` on `service[ssh]`, delayed)
   - Conditional (`if node['security']['ssh']['password_auth'] == false` — true): executes `disable password auth`: `sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config` (guard: `not_if "grep -q '^PasswordAuthentication no' /etc/ssh/sshd_config"`, notifies `restart` on `service[ssh]`, delayed)
   - Declares `service[ssh]` with action `:nothing` (only restarted via notifications)
   - Resources: package (1, two packages), service (2: fail2ban enable+start, ssh nothing), template (2), execute (8 total: 5 ufw + reload_sysctl + 2 conditional sshd seds; 7 with non-nothing actions — reload_sysctl is declared with action `:nothing`)

2. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs package `nginx`
   - Deploys template `nginx.conf.erb` → `/etc/nginx/nginx.conf` (mode 0644, notifies `reload` on `service[nginx]`, delayed). Sets `user www-data; worker_processes auto; pid /run/nginx.pid; include /etc/nginx/modules-enabled/*.conf;` events block with `worker_connections 768`; http block with sendfile, tcp_nopush, tcp_nodelay, keepalive_timeout 65, types_hash_max_size 2048, includes `/etc/nginx/mime.types`, logs to `/var/log/nginx/access.log` and `/var/log/nginx/error.log`, `include /etc/nginx/conf.d/*.conf;` and `include /etc/nginx/sites-enabled/*;`
   - Deploys template `security.conf.erb` → `/etc/nginx/conf.d/security.conf` (mode 0644, notifies `reload` on `service[nginx]`, delayed). Sets `server_tokens off;` rate-limit zones `login` (10r/m) and `api` (30r/m), `client_body_buffer_size 1K`, `client_header_buffer_size 1k`, `client_max_body_size 1k`, `large_client_header_buffers 2 1k`, timeouts (body/header/send = 10), and shared SSL settings (session cache shared:SSL:10m, timeout 10m, TLSv1.2+TLSv1.3, strong ECDHE/DHE ciphers, prefer server ciphers)
   - Enables and starts service `nginx` (supports restart/reload/status)
   - Iterations: Runs 3 times for sites **test.cluster.local**, **ci.cluster.local**, **status.cluster.local** (loop `node['nginx']['sites'].each`). For each site:
     - Creates `directory[<document_root>]` with owner `www-data`, group `www-data`, mode 0755, `recursive true`
     - Deploys `cookbook_file[<document_root>/index.html]` with source `<site_folder>/index.html` where `site_folder = site_name.split('.').first` (i.e. `test/index.html`, `ci/index.html`, `status/index.html`), owner `www-data`, group `www-data`, mode 0644
     - test.cluster.local → `/opt/server/test` ← `files/default/test/index.html`
     - ci.cluster.local → `/opt/server/ci` ← `files/default/ci/index.html`
     - status.cluster.local → `/opt/server/status` ← `files/default/status/index.html`
   - Resources: package (1), template (2), service (1), directory (3), cookbook_file (3)

3. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs packages `openssl` and `ca-certificates` (single `package` resource with array `%w[openssl ca-certificates]`)
   - Creates group `ssl-cert`
   - Creates directory `/etc/ssl/certs` (owner root, group root, mode 0755) — from `node['nginx']['ssl']['certificate_path']`
   - Creates directory `/etc/ssl/private` (owner root, group `ssl-cert`, mode 0710) — from `node['nginx']['ssl']['private_key_path']`
   - Iterations: Runs 3 times for sites **test.cluster.local**, **ci.cluster.local**, **status.cluster.local** (loop `node['nginx']['sites'].each`, `next unless config['ssl_enabled']` — all three have `ssl_enabled: true`, so all three execute). For each site:
     - Executes `generate-ssl-cert-<site_name>` (e.g. `generate-ssl-cert-test.cluster.local`): `openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/<site_name>.key -out /etc/ssl/certs/<site_name>.crt -subj "/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=<site_name>/emailAddress=admin@example.com"` followed by `chmod 640 <key_file>` and `chown root:ssl-cert <key_file>`
     - Guard: `not_if { ::File.exist?(cert_file) && ::File.exist?(key_file) }` — idempotent, skips if both cert and key exist
     - Notifies `reload` on `service[nginx]`, delayed
     - Certificates are self-signed, 2048-bit RSA, valid 365 days, unencrypted keys (`-nodes`)
   - Resources: package (1, two packages), group (1), directory (2), execute (3)

4. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Iterations: Runs 3 times for sites **test.cluster.local**, **ci.cluster.local**, **status.cluster.local** (loop `node['nginx']['sites'].each`). For each site:
     - Deploys template `site.conf.erb` → `/etc/nginx/sites-available/<site_name>` (mode 0644, notifies `reload` on `service[nginx]`, delayed) with variables: `server_name: <site_name>`, `document_root: <config['document_root']>`, `ssl_enabled: true`, `cert_file: /etc/ssl/certs/<site_name>.crt`, `key_file: /etc/ssl/private/<site_name>.key`
       - Template behavior when `ssl_enabled` is true: port 80 server block returns `301 https://$server_name$request_uri`; separate port 443 `ssl http2` server block with `root`, `index index.html index.htm index.php`, `ssl_certificate`/`ssl_certificate_key`, TLS 1.2/1.3 protocols, strong cipher list, `ssl_prefer_server_ciphers on`, `ssl_session_cache shared:SSL:10m`, `ssl_session_timeout 10m`, HSTS header (`max-age=31536000; includeSubDomains`)
       - Both branches add security headers (X-Frame-Options DENY, X-Content-Type-Options nosniff, X-XSS-Protection, Referrer-Policy, Content-Security-Policy), gzip settings, `location / { try_files $uri $uri/ =404; }`, deny rules for `/.ht` and `/.git`/`/.svn`, and per-site logs `/var/log/nginx/<server_name>_access.log` / `/var/log/nginx/<server_name>_error.log`
     - Creates `link[/etc/nginx/sites-enabled/<site_name>]` → `/etc/nginx/sites-available/<site_name>` (notifies `reload` on `service[nginx]`, delayed)
   - Deletes file `/etc/nginx/sites-enabled/default` (notifies `reload` on `service[nginx]`, delayed)
   - Resources: template (3), link (3), file (1)

**Template render counts**: `site.conf.erb` renders 3 times (once per site); `nginx.conf.erb`, `security.conf.erb`, `fail2ban.jail.local.erb`, `sysctl-security.conf.erb` render once each.

**Notification/restart chain**: nginx is reloaded (delayed) by nginx.conf, security.conf, all 3 site templates, all 3 site links, the default-site deletion, and all 3 SSL cert generations. fail2ban is restarted (delayed) by jail.local. ssh is restarted (delayed) only if the sshd_config sed edits fire. `reload_sysctl` runs only when sysctl-security.conf.erb changes.

Note: Template internals (fail2ban jail values, sysctl hardening keys, nginx.conf/security.conf directives, site.conf.erb SSL/header blocks), file modes, and notification timing are not covered by the structured analysis (which captures resources, sources, loops, and conditionals, not rendered content). None of these contradict the analysis; they are simply unverified and should be confirmed against the actual templates during migration.

## Dependencies

**External cookbook dependencies**: None (metadata.rb has no `depends` entries; metadata specifics unverified — confirm during migration)
**System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates` (plus base OS packages assumed present: `sed`, `grep`, coreutils)
**Service dependencies**: `nginx` (enable+start, reload via notifications), `fail2ban` (enable+start), `ssh` (nothing — restart only on config change), `ufw` (kernel firewall via CLI, not a systemd unit managed here), sysctl via `sysctl -p`

## Credentials

**Detection Summary**: 0 credentials/secrets detected across the cookbook. No data bags, no `data_bag_item`, no `Chef::EncryptedDataBagItem`, no `chef_vault_item`/`ChefVault::Item`, no Conjur/CyberArk references, no `node['vault']`/`node['secrets']` namespaces, no `ENV[...]` secret references in templates, no hardcoded passwords/tokens/API keys, no database connection strings.

**Source**:
  - **Provider**: None detected
  - **URL**: N/A
  - **Path**: N/A

### Self-Signed TLS Private Keys (generated, not stored)

- **Variable(s)**: `key_file` (recipe-local, `#{node['nginx']['ssl']['private_key_path']}/#{site_name}.key` → `/etc/ssl/private/<site_name>.key`); cert path `/etc/ssl/certs/<site_name>.crt`
- **Inputs**: `node['nginx']['ssl']['private_key_path']` = `/etc/ssl/private`, `node['nginx']['ssl']['certificate_path']` = `/etc/ssl/certs`, `node['nginx']['sites']` keys (test.cluster.local, ci.cluster.local, status.cluster.local), openssl subject `/C=US/ST=Example/L=Example/O=Example Org/OU=IT/CN=<site_name>/emailAddress=admin@example.com`
- **Source file(s)**: `cookbooks/nginx-multisite/recipes/ssl.rb` (generation), `cookbooks/nginx-multisite/recipes/sites.rb` (consumption via `cert_file`/`key_file` template variables), `cookbooks/nginx-multisite/templates/default/site.conf.erb` (`ssl_certificate` / `ssl_certificate_key`)
- **Current storage**: generated on-node by openssl (`-nodes`, unencrypted RSA 2048, 365-day validity); key file chmod 640, owner `root:ssl-cert`; private key directory mode 0710 root:ssl-cert. These keys are generated locally during execution — they are not operator-supplied inputs and do not require pre-provisioned secrets.
- **Usage context**: TLS termination for the three nginx vhosts (HTTPS on port 443). These are self-signed development certificates, not CA-issued secrets; no passphrase is used. In Ansible, prefer `community.crypto.openssl_privatekey`/`openssl_certificate` (or a real CA/ACME via `community.crypto`) and store any real keys in Ansible Vault.

No other credentials are present. The openssl subject's `emailAddress=admin@example.com` is a placeholder, not a secret. The `resources/lineinfile.rb` custom resource contains no secrets and is unused.

## Checks for the Migration

**Files to verify**:
- `/etc/nginx/nginx.conf`, `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/test.cluster.local`, `/etc/nginx/sites-available/ci.cluster.local`, `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`, `/etc/nginx/sites-enabled/ci.cluster.local`, `/etc/nginx/sites-enabled/status.cluster.local` (symlinks), and absence of `/etc/nginx/sites-enabled/default`
- `/etc/fail2ban/jail.local`, `/etc/sysctl.d/99-security.conf`
- `/etc/ssh/sshd_config` (PermitRootLogin no, PasswordAuthentication no)
- `/opt/server/test/index.html`, `/opt/server/ci/index.html`, `/opt/server/status/index.html`
- `/etc/ssl/certs/test.cluster.local.crt`, `/etc/ssl/certs/ci.cluster.local.crt`, `/etc/ssl/certs/status.cluster.local.crt`
- `/etc/ssl/private/test.cluster.local.key`, `/etc/ssl/private/ci.cluster.local.key`, `/etc/ssl/private/status.cluster.local.key` (mode 640, root:ssl-cert)
- Logs: `/var/log/nginx/access.log`, `/var/log/nginx/error.log`, `/var/log/nginx/test.cluster.local_access.log`, `/var/log/nginx/test.cluster.local_error.log`, `/var/log/nginx/ci.cluster.local_access.log`, `/var/log/nginx/ci.cluster.local_error.log`, `/var/log/nginx/status.cluster.local_access.log`, `/var/log/nginx/status.cluster