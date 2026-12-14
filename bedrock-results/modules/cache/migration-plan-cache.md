---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The *cache* cookbook installs and configures two cache services – Memcached and Redis – using the community **memcached** and **redisio** cookbooks. It creates a log directory for Redis, ensures the “redis” group exists, applies a small Ruby‑block tweak to the Redis config, and finally enables the Redis service instances. No secrets or data‑bag look‑ups are required.

## Service Type and Instances

**Service Type**: Cache (Memcached & Redis)

**Configured Instances**:
- **memcached**: single Memcached instance created by the `memcached_instance[memcached]` custom resource.  
  - Location/Path: managed by the memcached cookbook (default config location)  
  - Port/Socket: **11211** (TCP)  
  - Key Config: defaults from the memcached cookbook (memory limit, listen address, etc.)

- **redis-master**: Redis instance generated from the `node['redisio']['servers']` collection.  
  - Location/Path: `/etc/redis/redis.conf` (per‑instance copy)  
  - Port/Socket: **6379** (or custom `port` attribute)  
  - Key Config: generated from `redis.conf.erb`, ulimit settings, service unit `redis@redis-master.service`

- **redis-slave-01**: Additional Redis instance from the same collection.  
  - Location/Path: `/etc/redis/redis.conf` (per‑instance copy)  
  - Port/Socket: **6379** (or custom)  
  - Key Config: same source template as above, rendered for this instance.

*Note*: The exact set of Redis server names is defined by the attribute `node['redisio']['servers']`. The example names above (`redis-master`, `redis-slave-01`) illustrate typical entries; any additional entries should be treated similarly.

## File Structure

**MANDATORY: Preserve this section from the original plan.**
```
cookbooks/cache/recipes/default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/_install_prereqs.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/install.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/ulimit.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/disable_os_default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/configure.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/enable.rb

/providers/configure.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/install.rb

templates/default/redis.conf.erb
templates/default/redis.init.erb
templates/default/redis.rcinit.erb
templates/default/redis.upstart.conf.erb
templates/default/redis@.service.erb
templates/default/sentinel.conf.erb
templates/default/sentinel.init.erb
templates/default/sentinel.rcinit.erb
templates/default/sentinel.upstart.conf.erb
templates/default/redis-sentinel@.service

attributes/default.rb (memcached)
attributes/default.rb (redisio)

/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/files/default/sudo   # static file referenced by cookbook_file[/etc/pam.d/sudo]
```

## Module Explanation

The cookbook runs in the exact order shown by the execution tree. Full paths include the repository root (`/workspace/source/...`).

1. **cache::default** (`cookbooks/cache/recipes/default.rb`):
   - Includes **memcached::default**.
   - Includes **redisio::default**.
   - Creates directory `/var/log/redis` with mode `0755`.
   - Creates group `redis` (derived from attributes).
   - Executes Ruby block `fix_redis_config` that reads each generated Redis config, applies a line‑level fix, and writes it back.

2. **memcached::default** (`/workspace/source/migration-dependencies/cookbook_artifacts/memcached-*/recipes/default.rb`):
   - Invokes custom resource `memcached_instance[memcached]` to install and configure the Memcached server.
   - Provider implementation resides in the memcached cookbook (not listed).

3. **redisio::default** (`/workspace/source/migration-dependencies/cookbook_artifacts/redisio-*/recipes/default.rb`):
   - Runs `apt_update` to refresh package indexes.
   - If `node['redisio']['package_install']` is false, includes `_install_prereqs.rb` to install prerequisite packages.
   - Installs `build-essential` when source compilation is required.

4. **redisio::_install_prereqs.rb** (`.../recipes/_install_prereqs.rb`):
   - Iterates over `packages_to_install` array and installs each with a `package` resource.

5. **redisio::install** (`.../recipes/install.rb`):
   - When `node['redisio']['package_install']` is true, installs Redis binaries via `package[redisio_package_name]`.
   - When false, runs `_install_prereqs.rb` again, then invokes `build_essential` and `redisio_install` (source compile) custom resources.

6. **redisio::ulimit** (`.../recipes/ulimit.rb`):
   - On Debian family platforms, deploys template `/etc/pam.d/su` and static file `cookbook_file[/etc/pam.d/sudo]`.
   - If `ulimit['users']` is defined, iterates over each user and invokes custom resource `user_ulimit[user]` to create per‑user limits.

7. **redisio::disable_os_default** (`.../recipes/disable_os_default.rb`):
   - Stops and disables any OS‑provided Redis service (`service[service_name]`).

8. **redisio::configure** (`.../recipes/configure.rb`):
   - Generates the main `redis.conf` from `templates/default/redis.conf.erb` for each server in `node['redisio']['servers']`.
   - For each defined server (e.g., `redis-master`, `redis-slave-01`):
     - Creates/updates systemd template unit `service[redis@<server_name>]` (or SysV init script `service[redis<server_name>]` depending on platform).

9. **ruby_block[fix_redis_config]** (from `cache::default`):
   - Runs after all Redis configuration files have been rendered, applying the in‑place fix.

10. **redisio::enable** (`.../recipes/enable.rb`):
    - Iterates over `node['redisio']['servers']` and enables each Redis instance with `service[redis@<name>]` (systemd) or the appropriate init script.

## Dependencies

- **External cookbook dependencies**: `memcached`, `redisio`
- **System package dependencies**:  
  - Packages listed in `packages_to_install` (e.g., `tcl`, `libjemalloc-dev`, etc.)  
  - `build-essential` (when compiling Redis from source)  
  - `memcached` package (handled by memcached cookbook)
- **Service dependencies**: Systemd or SysV init system for managing service units.

## Credentials

**Detection Summary**: 0 credentials detected across 0 files.

**Source**:
  - **Provider**: None detected
  - **URL**: N/A
  - **Path**: N/A

No credentials or secrets were detected in this cookbook. All configuration values appear to be non‑sensitive.

## Checks for the Migration

**Files to verify**:
- `/etc/redis/redis.conf` (rendered once per Redis server)
- Systemd unit files `/etc/systemd/system/redis@*.service` (or init scripts in `/etc/init.d/`/`/etc/init/` depending on platform)
- Memcached binary and its default configuration (managed by the memcached cookbook)
- `/var/log/redis` directory with mode `0755`
- `redis` group existence
- Static file `/etc/pam.d/sudo` deployed by `cookbook_file`

**Service endpoints to check**:
- **Memcached** – TCP port **11211** (bind address defined by memcached attributes)
- **Redis – redis-master** – TCP port **6379** (or custom)  
- **Redis – redis-slave-01** – TCP port **6379** (or custom)  
- Any Unix socket paths defined via `node['redisio']['servers'][*]['unixsocket']`

**Templates rendered**:
- `redis.conf.erb` → `/etc/redis/redis.conf` (once per Redis server) – 2 renders in example
- `redis.init.erb`, `redis.rcinit.erb`, `redis.upstart.conf.erb`, `redis@.service.erb` → appropriate init locations – 2 renders each
- `sentinel` templates are **not rendered** unless `node['redisio']['sentinel_enabled']` is true (optional)
- `sudo` static file → `/etc/pam.d/sudo` – 1 render
- `ulimit` user templates → `/etc/security/limits.d/<user>.conf` (if users defined)

## Pre‑flight checks:
```bash
# Memcached instance
systemctl status memcached
ps aux | grep memcached
netstat -tulpn | grep 11211   # or ss -tlnp | grep 11211

# Redis master instance
systemctl status redis@redis-master
ps aux | grep redis-server
netstat -tulpn | grep 6379   # adjust if custom port
# If Unix socket is used:
ls -l /var/run/redis/redis-master.sock
ss -xl | grep redis-master.sock
# Verify config
grep -E '^port|^bind|^maxmemory' /etc/redis/redis.conf

# Redis slave-01 instance
systemctl status redis@redis-slave-01
ps aux | grep redis-server
netstat -tulpn | grep 6379   # adjust if custom port
# If Unix socket is used:
ls -l /var/run/redis/redis-slave-01.sock
ss -xl | grep redis-slave-01.sock
# Verify config
grep -E '^port|^bind|^maxmemory' /etc/redis/redis.conf

# General checks
test -d /var/log/redis && stat -c "%a %n" /var/log/redis
getent group redis
# Verify static file deployment
test -f /etc/pam.d/sudo && diff -u /etc/pam.d/sudo <(cat /workspace/source/migration-dependencies/cookbook_artifacts/redisio-*/files/default/sudo)
```

Repeat the Redis instance blocks for every entry present in `node['redisio']['servers']`.  

--- 

**End of migration plan**.