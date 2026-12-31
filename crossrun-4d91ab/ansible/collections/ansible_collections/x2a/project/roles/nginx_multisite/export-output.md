# MIGRATION FAILED for nginx_multisite

**Failure Reason:** Molecule generation/validation failed: Molecule must use Ansible-native playbooks, not a driver plugin

## Migration Summary

- **Total items:** 24
- **Completed:** 14
- **Pending:** 9
- **Missing:** 0
- **Errors:** 1
- **Write attempts:** 1
- **Validation attempts:** 0

## Partial Validation Report

_Not run_

### Review Report

## Review Summary

### Findings
- **[Category 1] Missing Prerequisite**: SSH configuration tasks required the `openssh-server` package, which was not installed. *Fixed* by adding `openssh-server` to the security package installation task.
- **[Category 2] Files Changed Whose Owning Application May Not Exist**: The role edited `/etc/ssh/sshd_config` and managed the `ssh` service without ensuring the OpenSSH server was installed. *Fixed* by installing `openssh-server` (see above).
- **[Category 3] Idempotency Failures**: None detected after review.
- **[Category 4] Ordering Issues**: `fail2ban` service was started before its configuration file was deployed, which could cause a transient failure. *Fixed* by reordering: the Fail2Ban template is now deployed **before** the service is enabled/started.
- **[Category 5] Invalid Module Parameters**: None detected.
- **[Category 6] Missing Argument Specs**: All variables used in tasks are documented in `meta/argument_specs.yml`. No missing or mismatched specs found.

### Changes Made
- **`tasks/security.yml`**
  - Added `openssh-server` to the list of packages installed by the security package task.
  - Reordered tasks so the Fail2Ban configuration template is applied **before** the Fail2Ban service is enabled and started.
  - Inserted the corrected, complete set of tasks (UFW rules, sysctl config, SSH hardening, SSH service) after the reordered Fail2Ban tasks.
  - Removed duplicated erroneous lines that were introduced during the edit.

### No Issues Found
- **Category 2** (apart from the SSH package fix) – all other files modified by the role belong to applications that the role ensures are installed.
- **Category 3** – all command/module usage is idempotent.
- **Category 5** – no invalid module parameters detected.
- **Category 6** – argument specifications are complete and accurate.

### Molecule Test Generation

**Status:** generation_failed_unverified

Static generation/validation failed: Molecule must use Ansible-native playbooks, not a driver plugin

### Partial Checklist

## Checklist: nginx_multisite

### Templates
- [x] cookbooks/nginx-multisite/templates/default/fail2ban.jail.local.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/fail2ban.jail.local.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/nginx.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/nginx.conf.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/security.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/security.conf.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/site.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/site.conf.j2 (complete)
- [x] cookbooks/nginx-multisite/templates/default/sysctl-security.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/templates/sysctl-security.conf.j2 (complete)

### Recipes → Tasks
- [x] cookbooks/nginx-multisite/recipes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/default.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/security.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/security.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/nginx.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/nginx.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/ssl.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/ssl.yml (complete)
- [x] cookbooks/nginx-multisite/recipes/sites.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/tasks/sites.yml (complete)

### Attributes → Variables
- [x] cookbooks/nginx-multisite/attributes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/defaults/main.yml (complete)

### Structure Files
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/meta/main.yml (complete) - Created standard meta/main.yml
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/handlers/main.yml (complete)
- [x] defaults/main.yml → ansible/collections/ansible_collections/x2a/project/roles/nginx_multisite/meta/argument_specs.yml (complete)

### Molecule Testing
- [ ] N/A → ansible/run_nginx_multisite.yml (pending)
- [ ] N/A → ansible/molecule/requirements.yml (pending)
- [ ] N/A → ansible/molecule/README.md (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/molecule.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/inventory/hosts.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/create.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/destroy.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/prepare.yml (pending)
- [ ] N/A → ansible/molecule/nginx_multisite/converge.yml (pending)
- [!] N/A → ansible/molecule/nginx_multisite/verify.yml (error) - Molecule must use Ansible-native playbooks, not a driver plugin


## Telemetry

```
Phase: migrate
Duration: 0.00s

Agent Metrics:
  AAP Collection Discovery: 30.14s
    Tokens: 31909 in, 717 out
    Tools: aap_list_collections: 2, aap_search_collections: 2
    collections_found: 0
  Credential Extractor: 7.69s
    Tokens: 10599 in, 87 out
  Export Planner: 128.05s
    Tokens: 135085 in, 3243 out
    Tools: add_checklist_task: 14, list_checklist_tasks: 2
  Ansible Role Writer: 549.31s
    Tokens: 995326 in, 12873 out
    Tools: ansible_write: 9, copy_file: 3, file_search: 1, list_checklist_tasks: 2, list_directory: 1, read_file: 9, update_checklist_task: 13, write_file: 5
    attempts: 1
    complete: True
    files_created: 14
    files_total: 24
  ReviewAgent: 200.59s
    Tokens: 155578 in, 5124 out
    Tools: ansible_write: 2, file_search: 2, list_directory: 7, read_file: 10
  Molecule Test Generator: 463.52s
    Tokens: 169383 in, 11575 out
    Tools: ansible_lint: 7, ansible_role_check: 3, write_file: 5
```