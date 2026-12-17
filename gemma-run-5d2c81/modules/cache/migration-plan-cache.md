---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook configures a caching layer by deploying and managing both Memcached and Redis. It handles the installation, OS-level tuning (ulimits), configuration, and service enablement for multiple Redis instances and a Memcached instance.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:
- **memcached**: Memcached cache service
  - Location/Path: Managed via `memcached_instance` custom resource
  - Port/Socket: 11211
  - Key Config: Default Memcached settings

- **redis-servers**: Redis cache instances
  - Location/Path: Managed via `redisio_configure` and `redisio_install`
  - Port/Socket: 6379 (standard) or custom per instance
  - Key Config: Configured via templates defined in `node['redisio']['redis_config']` (specifying `template_cookbook` and `template_source`)

## File Structure

**Recipes:**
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
```

**Providers:**
```
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/configure.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/providers/install.rb
```

**Templates:**
```
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.init.erb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.rcinit.erb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis.upstart.conf.erb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/templates/default/redis@.service.erb
```

**Attributes:**
```
/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Includes `memcached::default`
   - Creates group `redis`
   - Creates directory `/var/log/redis` (mode 0755)
   - Includes `redisio::default`
   - Executes `ruby_block[fix_redis_config]` to modify configuration file content
   - Includes `redisio::enable`

2. **memcached::default** (`/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Deploys memcached instance using custom resource `memcached_instance['memcached']`

3. **redisio::default** (`/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/default.rb`):
   - **Prerequisites**: If `node['redisio']['package_install']` is false, includes `redisio::_install_prereqs`
     - Installs `tar` package
     - Uses custom resource `build_essential[install build deps]`
   - **Setup**: If `node['redisio']['bypass_setup']` is false:
     - Includes `redisio::install`:
       - If `node['redisio']['package_install']` is true: installs `redisio_package_name` package
       - Else: runs `redisio::_install_prereqs`, `build_essential`, and custom resource `redisio_install['redis-installation']`
       - Includes `redisio::ulimit`:
         - On Debian: Deploys templates `/etc/pam.d/su` and `/etc/pam.d/sudo`
         - For each user in `ulimit['users']`: sets limits via custom resource `user_ulimit`
     - Includes `redisio::disable_os_default`:
       - Stops and disables OS default redis service (`redis-server` on debian, `redis` on rhel/fedora)
     - Includes `redisio::configure`:
       - Uses custom resource `redisio_configure['redis-servers']`
       - Iterations: For each server defined in `node['redisio']['servers']`, manages service:
         - `systemd` $\rightarrow$ `service[redis@#{server_name}]`
         - `initd`/`rcinit`/`upstart` $\rightarrow$ `service[redis#{server_name}]`

4. **redisio::enable** (`/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/recipes/enable.rb`):
   - Iterations: For each server defined in `node['redisio']['servers']`:
     - Starts and enables `redis@#{server_name}` (systemd) or `redis#{server_name}` (others).

## Dependencies

**External cookbook dependencies**: `memcached`, `redisio`
**System package dependencies**: `tar`, `build-essential`, Redis package
**Service dependencies**: `memcached`, `redis@*`

## Credentials

No credentials or secrets were detected in this cookbook. All configuration values appear to be non-sensitive.

## Checks for the Migration

**Files to verify**:
- `/var/log/redis` (Directory)
- `/etc/pam.d/su` (Template)
- `/etc/pam.d/sudo` (Cookbook file)
- Redis configuration files (paths determined by `redisio_configure`)
- Memcached configuration files
- Service files: `redis.init`, `redis.rcinit`, `redis.upstart.conf`, `redis@.service`

**Service endpoints to check**:
- Port 11211 (Memcached)
- Port 6379 (and any other configured Redis instance ports)

**Templates rendered**:
- `/etc/pam.d/su` (1 time)
- Redis service files (1 time per Redis instance)
- Redis config files (1 time per Redis instance)

## Pre-flight checks:
```bash
# Service status
systemctl status memcached
systemctl status redis@* || systemctl status redis*

# Memcached Connectivity
echo "stats" | nc localhost 11211 | grep "uptime"

# Redis Connectivity - Check each instance explicitly
# For each instance defined in node['redisio']['servers'] (e.g., redis-server-1)
redis-cli -p 6379 PING
# For any additional custom ports defined in node['redisio']['servers']
# redis-cli -p <custom_port> PING

# OS Tuning Verification
cat /etc/pam.d/su
cat /etc/pam.d/sudo
ulimit -a

# Log and Directory Verification
ls -ld /var/log/redis
tail -n 50 /var/log/redis/*.log

# Network listening
ss -tlnp | grep -E 'memcached|redis'
```