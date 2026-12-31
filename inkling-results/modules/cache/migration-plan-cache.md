---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook provisions a caching layer composed of Memcached (via the `memcached` cookbook) and Redis (via the `redisio` cookbook). The execution flow starts at `cookbooks/cache/recipes/default.rb`, installs build prerequisites, compiles/installs Redis 3.2.11 from source (because `package_install=false`) into `/usr/local/bin`, applies user ulimits, disables the OS-packaged Redis default, renders Redis server configuration(s) for the `redis-servers` group with `databases=16`, `maxclients=10000` and `appendfsync=everysec`, creates `/var/log/redis`, fixes the Redis config via a `ruby_block`, and enables the Redis service under `systemd` (`job_control=systemd`). The source migration specification was empty; this plan is reconstructed from the validated structured-analysis facts. Details not present in the analysis are explicitly marked "Not specified" rather than invented.

## Service Type and Instances

**Service Type**: Cache (Memcached + Redis)

**Configured Instances**:

- **memcached** (`memcached_instance[memcached]`): Memcached instance managed by the memcached cookbook
  - Location/Path: Not specified in analyzed artifacts
  - Port/Socket: Not specified in analyzed attributes (memcached default 11211 only if unconfigured — unverified)
  - Key Config: memcached attributes from `/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb` (specific values not extracted in the analysis)

- **redis-installation** (`redisio_install[redis-installation]`): Redis installation (source build)
  - Location/Path: `bin_path=/usr/local/bin`
  - Port/Socket: N/A (installation resource)
  - Key Config: Redis version `3.2.11`; `package_install=false` (source install path); `bypass_setup` gates the setup phase (default value not extracted)

- **redis-servers** (`redisio_configure[redis-servers]`): Redis server configuration group
  - Location/Path: Config path not specified in analyzed artifacts; log directory `/var/log/redis` (created via `directory[/var/log/redis]`)
  - Port/Socket: Not specified in analyzed attributes (Redis default 6379 only if unconfigured — unverified)
  - Key Config: `default_settings` include `databases=16`, `maxclients=10000`, `appendfsync=everysec`; `job_control=systemd`; `bin_path=/usr/local/bin`

- **user** (`user_ulimit[user]`): ulimit configuration for the Redis runtime user
  - Location/Path: N/A
  - Port/Socket: N/A
  - Key Config: `ulimit.users={}` (no users configured by default; the resource iterates over the configured user set)

## File Structure

**MANDATORY: Preserve this section from the original plan.**

The original migration specification was empty, so no complete directory listing exists to preserve. The following are the file paths present in the validated analysis:

```
cookbooks/cache/recipes/default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb
```

Analyzed recipes referenced by the execution flow (paths inferred from cookbook layout; exact artifact paths not all present in the analysis):

```
cookbooks/memcached/recipes/default.rb
cookbooks/redisio/recipes/default.rb
cookbooks/redisio/recipes/_install_prereqs.rb
cookbooks/redisio/recipes/install.rb
cookbooks/redisio/recipes/ulimit.rb
cookbooks/redisio/recipes/disable_os_default.rb
cookbooks/redisio/recipes/configure.rb
cookbooks/redisio/recipes/enable.rb
```

## Module Explanation

The cookbook performs operations in this order (execution flow from the structured analysis, starting at `cookbooks/cache/recipes/default.rb`):

1. **default** (`cookbooks/cache/recipes/default.rb`):
   - Entry point for the `cache` cookbook
   - Includes/invokes the Memcached and RedisIO recipe flows
   - No resources of its own were individually enumerated in the analysis

2. **memcached::default** (`cookbooks/memcached/recipes/default.rb`):
   - Configures the Memcached service
   - Uses `memcached_instance[memcached]` (custom resource) to define the `memcached` instance
   - Attributes sourced from `memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`

3. **redisio::default** (`cookbooks/redisio/recipes/default.rb`):
   - Orchestrates the RedisIO install/configure/enable flow
   - Includes `redisio::_install_prereqs`, `redisio::install`, `redisio::ulimit`, `redisio::disable_os_default`, `redisio::configure`, `redisio::enable`

4. **redisio::_install_prereqs** (`cookbooks/redisio/recipes/_install_prereqs.rb`):
   - Installs build prerequisites required to compile Redis from source
   - Uses `build_essential[install build deps]`
   - System package names were not enumerated in the analysis — not specified

5. **redisio::install** (`cookbooks/redisio/recipes/install.rb`):
   - Uses `redisio_install[redis-installation]` (custom resource)
   - `package_install=false` → source compilation path (not the OS package path)
   - `bypass_setup` gates the setup phase
   - Installs Redis version `3.2.11` into `bin_path=/usr/local/bin`

6. **redisio::ulimit** (`cookbooks/redisio/recipes/ulimit.rb`):
   - Uses `user_ulimit[user]`
   - Iterates over `node['ulimit']['users']` / `ulimit.users` — default is `{}` (empty), so no per-user ulimit entries are applied unless attributes are overridden
   - ulimit-related attributes are defined in `redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb`

7. **redisio::disable_os_default** (`cookbooks/redisio/recipes/disable_os_default.rb`):
   - Disables the OS-packaged/default Redis service so it does not conflict with the source-built Redis
   - Uses conditional service resources (exact unit name not specified in the analysis)

8. **redisio::configure** (`cookbooks/redisio/recipes/configure.rb`):
   - Uses `redisio_configure[redis-servers]` (custom resource) to render Redis server configuration(s)
   - Creates `directory[/var/log/redis]`
   - Uses `ruby_block[fix_redis_config]` to patch/fix the rendered Redis config
   - Deploys template/cookbook_file resources (exact template names and render counts not specified in the analysis)
   - `job_control=systemd` selects the systemd service handling path (alternatives: initd, upstart, rcinit — not active with the analyzed default)
   - Applies `default_settings`: `databases=16`, `maxclients=10000`, `appendfsync=everysec`

9. **redisio::enable** (`cookbooks/redisio/recipes/enable.rb`):
   - Enables and starts the configured Redis service(s) via the `systemd` job-control path (`job_control=systemd`)
   - Uses conditional service resources for Redis job control

**Iterations (.each expansion)**:
- `redisio_configure[redis-servers]` iterates over the configured Redis server definitions (the `redis-servers` collection). Individual server names/ports were not enumerated in the analysis — only the resource name `redis-servers` is known.
- `user_ulimit[user]` iterates over `ulimit.users`, which defaults to `{}` (empty — zero iterations by default). No user names are configured in the analyzed defaults.
- No other `.each` loops with concrete item names were captured in the analysis.

## Dependencies

**External cookbook dependencies**:
- `memcached` (artifact `memcached-7992788f1a376defb902059063f5295e37d281cb`)
- `redisio` (artifact `redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db`)
- `build-essential` (provides `build_essential[install build deps]`)
- `ulimit` (provides `user_ulimit[user]`; ulimit attributes co-located in the redisio attributes file)

**System package dependencies**:
- Build prerequisites installed by `redisio::_install_prereqs` via `build_essential[install build deps]` (specific package names not enumerated in the analysis — not specified)
- Redis is installed from source (`package_install=false`); no Redis OS package is required

**Service dependencies**:
- `systemd` (active job-control backend; `job_control=systemd`)
- Memcached service (managed via `memcached_instance[memcached]`)
- Redis service(s) for the `redis-servers` group (enabled by `redisio::enable`)
- OS-default Redis service must be disabled (handled by `redisio::disable_os_default`)

## Credentials

**Detection Summary**: 0 active credentials detected. The analyzed `redisio` default attributes contain only null/unset placeholders — `requirepass`, `masterauth`, TLS-related fields, and `data_bag_name` / `data_bag_item` / `data_bag_key` — with no evidence of reachable data bag, Chef Vault, environment-variable, or hardcoded-secret usage in any reachable flow.

**Source**:
  - **Provider**: None detected
  - **URL**: N/A
  - **Path**: N/A

### Redis Authentication Placeholders (unset — not active credentials)
- **Variable(s)**: `requirepass`, `masterauth`, TLS-related fields (exact attribute keys not enumerated), `data_bag_name`, `data_bag_item`, `data_bag_key`
- **Inputs**: These are optional inputs to the Redis configuration flow. They are grouped as "Redis auth/TLS settings" and would be consumed together by `redisio_configure[redis-servers]` if set. Original access expressions are attribute lookups on the redisio default attributes (e.g., `node['redisio']['default_settings']['requirepass']`-style; exact expressions not captured). Known non-secret connection details: `bin_path=/usr/local/bin`, `databases=16`, `maxclients=10000`, `appendfsync=everysec`, `job_control=systemd`. Lookup details: `data_bag_name`/`data_bag_item`/`data_bag_key` define a Chef data bag lookup that is currently unset (null).
- **Source file(s)**: Defined in `/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb`; consumed (conditionally, only if set) by `cookbooks/redisio/recipes/configure.rb` via `redisio_configure[redis-servers]`
- **Current storage**: Unset/null attribute placeholders — no storage in use
- **Usage context**: Would set the Redis `requirepass`/`masterauth` and TLS directives in the rendered Redis config if populated; would fetch the password from a Chef data bag if `data_bag_name`/`data_bag_item`/`data_bag_key` were set. Currently inactive.

**Secret origin**: No sensitive value is supplied, retrieved externally, or generated locally at present — all placeholders are unset defaults. The source-compilation artifacts (Redis build via `redisio::install`, prerequisites via `redisio::_install_prereqs`) do not require operator-supplied credentials; no generated artifact is a required input. If `requirepass`/`masterauth` are later set, the value would be operator-supplied (directly or via data bag) and must be treated as a secret at that time.

No credentials or secrets were detected in this cookbook as analyzed. All configuration values appear to be non-sensitive. If any placeholder above is populated before migration, each must be listed by input name, source, storage method, and usage context, and the Source provider block must be updated accordingly.

## Checks for the Migration

**Files to verify**:
- `cookbooks/cache/recipes/default.rb`
- `/workspace/source/migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/workspace/source/migration-dependencies/cookbook_artifacts/redisio-cac70a2ec9102cac4f5391358c8565d244f5d4db/attributes/default.rb`
- Rendered Redis configuration file(s) for `redis-servers` (path not specified in analysis)
- `/var/log/redis` (directory created by `redisio::configure`)

**Service endpoints to check**:
- Memcached instance `memcached` — port/socket not specified in analysis (default 11211 only if unconfigured — unverified)
- Redis server(s) in `redis-servers` — port(s) not specified in analysis (default 6379 only if unconfigured — unverified)
- systemd unit(s) for Redis under `job_control=systemd` (unit name not specified in analysis)

**Templates rendered**:
- Redis configuration template(s) rendered by `redisio_configure[redis-servers]` — render count not specified in analysis (one render per configured server in `redis-servers`)
- Config post-processing via `ruby_block[fix_redis_config]` (not a template, but must be verified after render)
- Any `cookbook_file` resources deployed by `redisio::configure` — names not specified in analysis

## Pre-flight checks:
```bash
# Service status commands
systemctl status memcached
systemctl status redis || systemctl status redis-server   # unit name per job_control=systemd; exact unit not specified
systemctl is-enabled redis || systemctl is-enabled redis-server

# Instance-specific checks — memcached instance "memcached"
ps -ef | grep -v grep | grep memcached
# (port check once configured port is known; default 11211 if unconfigured)
# e.g.: (echo stats | nc 127.0.0.1 11211) — only if 11211 is the configured port

# Instance-specific checks — redis-installation (source build)
ls -l /usr/local/bin/redis-server /usr/local/bin/redis-cli
/usr/local/bin/redis-server --version    # expect 3.2.11
/usr/local/bin/redis-cli --version       # expect 3.2.11

# Instance-specific checks — redis-servers group
ls -ld /var/log/redis
# verify rendered config exists at the path produced by redisio_configure[redis-servers] (path not specified in analysis)
/usr/local/bin/redis-server --version
# per-server ping once ports are known, e.g.:
# /usr/local/bin/redis-cli -p <port> ping

# ulimit check for "user"
ulimit -n
cat /etc/security/limits.conf 2>/dev/null | grep -v '^#' | grep -v '^$' || true
# note: ulimit.users={} by default, so no custom limits expected unless overridden

# OS-default Redis must be disabled
systemctl is-enabled redis-server 2>/dev/null || true
systemctl is-enabled redis 2>/dev/null || true
# expect: disabled/not-found for the OS-packaged unit

# Configuration validation commands
/usr/local/bin/redis-server --test-memory 256 >/dev/null 2>&1 || true   # optional sanity check
# validate rendered config by inspecting the file directly; redis has no --config-test flag
grep -E '^(databases|maxclients|appendfsync)' <rendered-redis-config>   # expect databases 16, maxclients 10000, appendfsync everysec

# Network/connectivity checks
# memcached: nc -z 127.0.0.1 <memcached-port>   (port not specified in analysis)
# redis:     /usr/local/bin/redis-cli -p <redis-port> ping   (port not specified in analysis)

# Build prerequisite check (source install path, package_install=false)
which gcc make
gcc --version
make --version

# Attribute sanity check (from redisio attributes/default.rb)
# expect: redis version 3.2.11, package_install=false, job_control=systemd,
#         bin_path=/usr/local/bin, databases=16, maxclients=10000, appendfsync=everysec,
#         ulimit.users={}, requirepass/masterauth/data_bag_*=null
```