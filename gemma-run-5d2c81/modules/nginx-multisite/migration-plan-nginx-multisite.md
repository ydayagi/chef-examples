---
source-path: cookbooks/nginx-multisite
---

# Migration Plan: nginx-multisite

**TLDR**: This cookbook configures a multi-site Nginx web server with integrated security hardening. It manages three specific website instances, handles automated self-signed SSL certificate generation for each, and implements system-level security via UFW, Fail2Ban, and SSH hardening.

## Service Type and Instances

**Service Type**: Web Server

**Configured Instances**:
- **ci.cluster.local**: CI server site
  - Location/Path: /opt/server/ci
  - Port/Socket: 80, 443
  - Key Config: Document root /opt/server/ci, SSL Enabled
- **status.cluster.local**: Status monitoring site
  - Location/Path: /opt/server/status
  - Port/Socket: 80, 443
  - Key Config: Document root /opt/server/status, SSL Enabled
- **test.cluster.local**: Testing environment site
  - Location/Path: /opt/server/test
  - Port/Socket: 80, 443
  - Key Config: Document root /opt/server/test, SSL Enabled

## File Structure

**Recipes:**
```
cookbooks/nginx-multisite/recipes/default.rb
cookbooks/nginx-multisite/recipes/security.rb
cookbooks/nginx-multisite/recipes/nginx.rb
cookbooks/nginx-multisite/recipes/ssl.rb
cookbooks/nginx-multisite/recipes/sites.rb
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

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/nginx-multisite/recipes/default.rb`):
   - Orchestrates the deployment by including other recipes in a specific order.
   - Resources used: `include_recipe`

2. **security** (`cookbooks/nginx-multisite/recipes/security.rb`):
   - Installs security packages: `fail2ban`, `ufw`.
   - Configures Fail2Ban by deploying `fail2ban.jail.local` template to `/etc/fail2ban/jail.local` and ensuring the service is started.
   - Configures Firewall (UFW) by setting default deny, allowing SSH, HTTP (80), and HTTPS (443), and enabling the firewall.
   - Hardens Kernel by deploying `sysctl-security.conf.erb` to `/etc/sysctl.d/99-security.conf` and reloading sysctl.
   - Hardens SSH by optionally disabling root login and password authentication in `/etc/ssh/sshd_config` based on node attributes.
   - Resources used: `package`, `service`, `template`, `execute`

3. **nginx** (`cookbooks/nginx-multisite/recipes/nginx.rb`):
   - Installs the `nginx` package.
   - Deploys global configuration: `nginx.conf.erb` to `/etc/nginx/nginx.conf` and `security.conf.erb` to `/etc/nginx/conf.d/security.conf`.
   - Ensures `nginx` service is enabled and started.
   - Iterations:
     - **ci.cluster.local**: Creates directory `/opt/server/ci` and deploys `index.html` via `cookbook_file`.
     - **status.cluster.local**: Creates directory `/opt/server/status` and deploys `index.html` via `cookbook_file`.
     - **test.cluster.local**: Creates directory `/opt/server/test` and deploys `index.html` via `cookbook_file`.
   - Resources used: `package`, `template`, `service`, `directory`, `cookbook_file`

4. **ssl** (`cookbooks/nginx-multisite/recipes/ssl.rb`):
   - Installs `openssl` and `ca-certificates` packages.
   - Manages SSL infrastructure by creating the `ssl-cert` group, `/etc/ssl/certs` directory, and `/etc/ssl/private` directory (mode 0710).
   - Iterations:
     - **ci.cluster.local**: Generates self-signed certificate and key via `openssl req`, sets permissions 640 and owner `root:ssl-cert`.
     - **status.cluster.local**: Generates self-signed certificate and key via `openssl req`, sets permissions 640 and owner `root:ssl-cert`.
     - **test.cluster.local**: Generates self-signed certificate and key via `openssl req`, sets permissions 640 and owner `root:ssl-cert`.
   - Resources used: `package`, `group`, `directory`, `execute`

5. **sites** (`cookbooks/nginx-multisite/recipes/sites.rb`):
   - Iterations:
     - **ci.cluster.local**: Deploys `site.conf.erb` to `/etc/nginx/sites-available/ci.cluster.local` and creates a symbolic link to `/etc/nginx/sites-enabled/ci.cluster.local`.
     - **status.cluster.local**: Deploys `site.conf.erb` to `/etc/nginx/sites-available/status.cluster.local` and creates a symbolic link to `/etc/nginx/sites-enabled/status.cluster.local`.
     - **test.cluster.local**: Deploys `site.conf.erb` to `/etc/nginx/sites-available/test.cluster.local` and creates a symbolic link to `/etc/nginx/sites-enabled/test.cluster.local`.
   - Removes the default Nginx configuration at `/etc/nginx/sites-enabled/default`.
   - Resources used: `template`, `link`, `file`

## Dependencies

**External cookbook dependencies**: None
**System package dependencies**: `nginx`, `fail2ban`, `ufw`, `openssl`, `ca-certificates`
**Service dependencies**: `nginx`, `fail2ban`, `ssh`

## Credentials

No credentials or secrets were detected in this cookbook. All SSL certificates are self-signed and generated on-the-fly during deployment using non-sensitive subject information.

## Checks for the Migration

**Files to verify**:
- `/etc/nginx/nginx.conf`
- `/etc/nginx/conf.d/security.conf`
- `/etc/nginx/sites-available/ci.cluster.local`
- `/etc/nginx/sites-available/status.cluster.local`
- `/etc/nginx/sites-available/test.cluster.local`
- `/etc/nginx/sites-enabled/ci.cluster.local`
- `/etc/nginx/sites-enabled/status.cluster.local`
- `/etc/nginx/sites-enabled/test.cluster.local`
- `/etc/fail2ban/jail.local`
- `/etc/sysctl.d/99-security.conf`
- `/etc/ssl/certs/*.crt`
- `/etc/ssl/private/*.key`

**Service endpoints to check**:
- Port 80 (HTTP)
- Port 443 (HTTPS)
- Port 22 (SSH)

**Templates rendered**:
- `nginx.conf.erb`: 1
- `security.conf.erb`: 1
- `fail2ban.jail.local.erb`: 1
- `sysctl-security.conf.erb`: 1
- `site.conf.erb`: 3

## Pre-flight checks:
```bash
# Nginx Service & Connectivity
systemctl status nginx

# Instance-specific connectivity checks
curl -I http://localhost -H "Host: ci.cluster.local"
curl -I https://localhost -H "Host: ci.cluster.local" -k
curl -I http://localhost -H "Host: status.cluster.local"
curl -I https://localhost -H "Host: status.cluster.local" -k
curl -I http://localhost -H "Host: test.cluster.local"
curl -I https://localhost -H "Host: test.cluster.local" -k

# Instance-specific document root verification
ls -la /opt/server/ci/index.html
ls -la /opt/server/status/index.html
ls -la /opt/server/test/index.html

# Instance-specific SSL verification
ls -l /etc/ssl/certs/ci.cluster.local.crt /etc/ssl/private/ci.cluster.local.key
ls -l /etc/ssl/certs/status.cluster.local.crt /etc/ssl/private/status.cluster.local.key
ls -l /etc/ssl/certs/test.cluster.local.crt /etc/ssl/private/test.cluster.local.key
openssl x509 -in /etc/ssl/certs/ci.cluster.local.crt -text -noout | grep "Subject: CN=ci.cluster.local"

# Security & Firewall validation
ufw status | grep -E '80/tcp|443/tcp|22/tcp'
systemctl status fail2ban
cat /etc/sysctl.d/99-security.conf
grep "PermitRootLogin no" /etc/ssh/sshd_config
grep "PasswordAuthentication no" /etc/ssh/sshd_config

# Network listening check
ss -tlnp | grep -E '(:80|:443)'
```