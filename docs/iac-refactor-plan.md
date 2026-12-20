# Infrastructure-as-Code Refactor Plan

## Purpose

This document describes a staged refactor of the `serverconfig` repository. The
goal is to make it straightforward to manage:

- Proxmox itself.
- Ubuntu virtual machines hosted by Proxmox.
- The separate `/srv` virtual disks attached to those VMs.
- Existing and future x86-64 bare-metal Ubuntu servers.
- The ARM-based NVIDIA GB10 host (`ai1`).
- Docker installations managed by Ansible.
- The NVIDIA-managed Docker installation on `ai1`, which Ansible must not
  reinstall or reconfigure.
- Host-specific Docker Compose application stacks.

The refactor should be incremental. Each stage should leave the repository and
running infrastructure in a valid state, should be independently reviewable,
and should have a clear rollback path.

## Current environment

### Hosts

| Host | Platform | Architecture | Provisioning | Docker ownership | Application stack |
| --- | --- | --- | --- | --- | --- |
| `pve1` | Proxmox bare metal | x86-64 | Existing Proxmox host | Not applicable | Proxmox |
| `srv1` | Proxmox VM | x86-64 | Packer + Terraform | Ansible-managed | Traefik, Open WebUI, Cloudflare tunnel, static site |
| `srv2` | Proxmox VM | x86-64 | Packer + Terraform | Ansible-managed | None currently |
| `ai1` | NVIDIA GB10 bare metal | ARM64 | NVIDIA OS image | NVIDIA-managed | vLLM and LiteLLM |

### Existing tool boundaries

- Packer builds the Ubuntu template used for Proxmox VMs.
- Terraform clones and configures the Proxmox VMs and attaches a separate data
  disk.
- Ansible configures the Proxmox host, prepares the VM data disks, installs
  Docker on the VMs, and deploys application stacks.
- `apps/<hostname>/` is the canonical source for each host's Compose stack.

These boundaries are good and should remain. The refactor is primarily about
making the assumptions between these layers explicit.

## Progress and priority summary

Priority ratings reflect a single-operator, 4-host homelab (`pve1`, `srv1`,
`srv2`, `ai1`):

- **Done** — Implemented and verified on live hosts.
- **Required / Recommended** — Fixes a real operational or data-loss risk now.
- **When Needed** — Good practice, but wait until a concrete trigger (e.g.,
  adding a bare-metal x86 host or a 3rd VM).
- **Overkill for Homelab** — Enterprise polish with low return at current scale;
  safe to skip.

| Stage | Area | Status | Homelab Priority | Notes |
| --- | --- | --- | --- | --- |
| 0 | Record baseline | Done | Required | Host state, mounts, Docker roots, and Terraform plan verified. |
| 1 | Dependencies & offline CI/lint | Not started | Overkill for Homelab | Low value for 4 hosts; `terraform fmt`/`plan` and `--syntax-check` on demand are enough. |
| 2 | Capability inventory groups | Partially done (`06b96fb`) | When Needed | Added `app_hosts` and `traefik_hosts`. Defer `baremetal_x86` / `docker_managed` split until a bare-metal x86 host exists. |
| 3 | `group_vars` / `host_vars` | Not started | When Needed | Useful once host count grows or bare-metal x86 hosts need different `docker_data_root` defaults. |
| 4 | Split storage from Docker role | Not started | When Needed | Currently `proxmox_vms.yml` only targets Proxmox VMs; split when adding a non-Proxmox Docker host. |
| 5 | Stable data-disk identity | Done (`06b96fb`) | Required | Uses Proxmox's built-in `/dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi1` and `LABEL=srv-data` in `/etc/fstab` (no Terraform churn needed). |
| 6 | Harden Docker role | Not started | When Needed | Add `arch` map and structured `daemon.json` when adding non-x86 or custom-configured managed Docker hosts. |
| 7 | Refactor Compose deployment | Partially done (`fcc40df`, `06b96fb`) | Remaining parts: Overkill | Scoped to `app_hosts`, isolated idempotent `acme.json` to `traefik_hosts`, and switched `litellm` to a directory bind mount. Defer `compose_app` role / `docker_compose_v2`. |
| 8 | Explicit Terraform VM definitions | Partially done (`a0b5d5e`) | Remaining parts: When Needed | Pinned `vm_id` (`100`, `101`). Defer typed variables, `prevent_destroy`, and module extraction until VM #3+. |
| 9 | Remote Terraform state (R2) | Not started | Required / Recommended | Local `terraform.tfstate` is a single point of failure; Cloudflare R2 takes ~5 minutes to set up. |
| 10 | Versioned Packer templates | Not started | Overkill for Homelab | Revisit only when rebuilding the Ubuntu template for a new release. |
| 11 | Encrypt application secrets | Not started | Required / Recommended | Workstation-only `.env` files are easy to lose, and `sk-1234` is currently committed in plaintext. |

## Design principles

### Model capabilities separately from machine type

A host's topology, architecture, installed capabilities, and workload are
different dimensions.

For example:

- `ai1` is ARM64 and bare metal.
- It is a Docker host.
- It is not a host on which Ansible should manage Docker.
- It is an application host.
- It is an NVIDIA host.

Using overlapping inventory groups expresses this more safely than conditionals
such as `when: inventory_hostname != "ai1"`.

### Default to exclusion for invasive roles

Roles that install Docker, alter storage, format disks, or replace daemon
configuration must target an explicitly selected group. They should never run
against all Linux hosts and then exclude special cases.

### Keep the NVIDIA Docker installation untouched

No Ansible role intended for ordinary Ubuntu Docker installation should run on
`ai1`. In particular, Ansible must not:

- Add or replace Docker apt repositories on `ai1`.
- Install or downgrade Docker or containerd packages on `ai1`.
- Replace `/etc/docker/daemon.json` on `ai1`.
- Change NVIDIA container runtime configuration.
- Move Docker's data root on `ai1`.

Ansible may perform read-only validation of Docker and the NVIDIA runtime there.

### Handle NVIDIA kernel upgrades carefully (`ai1`)

On `ai1` (NVIDIA DGX Spark OS), kernel upgrades must use `apt full-upgrade`
rather than plain `apt upgrade`. A plain `apt upgrade` can install a new kernel
image (e.g., `7.0.0-1027-nvidia`) while holding back the matching
`linux-modules-nvidia-*-open-*` package, leaving the NVIDIA driver unloaded
after reboot (`failed to initialize NVML: Driver Not Loaded`). Any future
patching automation should exclude `nvidia_hosts` or explicitly require
`full-upgrade` followed by `nvidia-smi` verification.

### Make destructive operations positively identify their target

Disk formatting must use a stable device identity and must validate that
identity before acting. `/dev/sdb` is not a sufficiently stable identifier.

### Prefer small, reviewable migrations

Avoid combining inventory restructuring, role rewrites, storage changes,
Terraform module extraction, secrets migration, and remote-state migration into
one change. Each stage below includes an intended commit boundary.

## Target Ansible inventory model

The inventory should contain orthogonal groups.

```ini
[proxmox_hosts]
pve1 ansible_host=10.87.10.1 ansible_user=root

[proxmox_guests]
srv1 ansible_host=10.87.30.1
srv2 ansible_host=10.87.30.2

[baremetal_x86]
# Future Ansible-managed x86-64 Ubuntu servers

[nvidia_hosts]
ai1 ansible_host=10.87.20.1

[docker_managed:children]
proxmox_guests
baremetal_x86

[docker_hosts:children]
docker_managed
nvidia_hosts

[app_hosts]
srv1
ai1

[linux_servers:children]
proxmox_guests
baremetal_x86
nvidia_hosts

[linux_servers:vars]
ansible_user=ops
ansible_become=true
ansible_become_method=sudo
```

### Group meanings

`proxmox_hosts`
: Physical Proxmox servers managed by the Proxmox-specific playbook.

`proxmox_guests`
: VMs created through the Proxmox Terraform configuration. These receive the
  separate virtual data-disk setup.

`baremetal_x86`
: Future ordinary Ubuntu x86-64 servers. These can receive the common baseline
  and Ansible-managed Docker without receiving Proxmox guest storage tasks.

`nvidia_hosts`
: NVIDIA systems whose OS image already owns Docker and GPU runtime
  configuration.

`docker_managed`
: Hosts on which Ansible installs and configures Docker.

`docker_hosts`
: Hosts on which applications may use Docker, regardless of who installed it.
  This includes `ai1`.

`app_hosts`
: Hosts with a canonical `apps/<inventory_hostname>/` directory.

`linux_servers`
: Hosts that may receive a conservative, common Linux baseline.

### Migration compatibility

The existing `proxmox_vms` name can temporarily remain as an alias while
playbooks are migrated:

```ini
[proxmox_vms:children]
proxmox_guests
```

Remove that alias only after all playbooks and operator commands use the new
name.

## Target Ansible repository layout

```text
ansible/
  ansible.cfg
  inventory.ini
  requirements.yml
  site.yml
  baseline.yml
  docker.yml
  proxmox_guest_storage.yml
  deploy_apps.yml
  proxmox_host.yml
  group_vars/
    all.yml
    docker_managed.yml
    proxmox_guests.yml
    nvidia_hosts.yml
  host_vars/
    ai1.yml
    srv1.yml
    srv2.yml
  roles/
    baseline/
      defaults/main.yml
      tasks/main.yml
      handlers/main.yml
    docker/
      defaults/main.yml
      tasks/main.yml
      templates/daemon.json.j2
      handlers/main.yml
    proxmox_guest_storage/
      defaults/main.yml
      tasks/main.yml
    compose_app/
      defaults/main.yml
      tasks/main.yml
```

Not every file must be created immediately. This is the desired end state.

## Variable organization

### `group_vars/all.yml`

Only values that truly apply to every ordinary Linux server should live here:

```yaml
---
admin_user: ops
internal_domain: home.fortknocks.net
compose_deploy_root: /srv/deploy
```

Do not put Docker installation variables here because `ai1` is intentionally
not Docker-managed.

### Docker role defaults

The Docker role should default to the conventional location:

```yaml
docker_user: ops
docker_data_root: /var/lib/docker
docker_daemon_config: {}
```

### `group_vars/proxmox_guests.yml`

Proxmox guests override only the behavior associated with their data disk:

```yaml
---
srv_mount_path: /srv
srv_filesystem_type: ext4
srv_filesystem_label: srv-data
docker_data_root: /srv/docker
```

The stable device path should be added after its exact value has been confirmed
on both existing VMs.

### `group_vars/nvidia_hosts.yml`

This group should document ownership explicitly:

```yaml
---
docker_installation_managed_by_ansible: false
nvidia_container_runtime_expected: true
```

These variables are documentation and may drive validation tasks. They must not
be used to make the ordinary Docker role conditionally skip most of its work;
the stronger protection is that `nvidia_hosts` is not a child of
`docker_managed`.

### Host variables

Use host variables only for genuine exceptions or workload-specific
preparation. For example, `srv1` may need Traefik state directories while
`ai1` does not.

Avoid embedding a large list of tasks in host variables. Host variables should
provide data to a role, not become another programming language.

## Target playbook structure

### `site.yml`

The site playbook provides a predictable full configuration order:

```yaml
---
- import_playbook: baseline.yml
- import_playbook: proxmox_guest_storage.yml
- import_playbook: docker.yml
- import_playbook: deploy_apps.yml
```

The Proxmox host playbook should remain separate because it manages a different
operating system and has a different risk profile.

### `baseline.yml`

```yaml
---
- name: Apply common Linux baseline
  hosts: linux_servers
  become: true
  roles:
    - baseline
```

Initially, the baseline should be deliberately small. Good initial candidates
are:

- Assert that the distribution is supported.
- Ensure the `ops` account exists.
- Install a small set of common operational packages.
- Configure time synchronization if necessary.
- Apply consistent locale/timezone settings if desired.

Do not begin by adding unattended broad upgrades or aggressive security
hardening. Those deserve separate rollout decisions, especially on `ai1`.

### `proxmox_guest_storage.yml`

```yaml
---
- name: Configure Proxmox guest data storage
  hosts: proxmox_guests
  become: true
  roles:
    - proxmox_guest_storage
```

### `docker.yml`

```yaml
---
- name: Install and configure managed Docker engines
  hosts: docker_managed
  become: true
  roles:
    - docker
```

This targeting is the primary guarantee that `ai1` remains untouched.

### `deploy_apps.yml`

```yaml
---
- name: Deploy host application stacks
  hosts: app_hosts
  become: true
  roles:
    - compose_app
```

This avoids attempting to copy a nonexistent `apps/srv2` directory during a
full deployment.

## Proxmox guest storage role

### Problem with the current implementation

The current role assumes the data disk is always `/dev/sdb`. Device letters can
change when:

- The virtual controller configuration changes.
- A disk is added or removed.
- The kernel enumerates devices differently.
- A rescue or installation device is attached.

Formatting the wrong blank disk is an unacceptable failure mode.

### Terraform-side stable identity (implemented via Proxmox default serial)

> **Status (Done — `06b96fb`):** Inspection of `srv1` and `srv2` confirmed that
> Proxmox QEMU automatically assigns `SERIAL=drive-scsi1` to `interface = "scsi1"`
> and exposes `/dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi1`. Because
> this stable hardware path already exists, [proxmox_vms.yml](../ansible/proxmox_vms.yml)
> now validates it, ensures the ext4 label `srv-data` via `e2label`, and mounts
> `/srv` in `/etc/fstab` using `LABEL=srv-data`—achieving stable disk identity
> with zero Terraform changes or VM downtime.

If a custom serial is ever desired in Terraform, it can still be set:

```hcl
disk {
  datastore_id = local.storage_pool
  interface    = "scsi1"
  size         = each.value.data_gb
  file_format  = "raw"
  serial       = "srv-data"
}
```

Note that changing `serial` on an existing running Proxmox VM requires a full
**VM stop and start** (not just a guest reboot) before QEMU exposes the new
`/dev/disk/by-id/` symlink.

### Role safety checks

The storage role should:

1. Assert that the stable device path exists.
2. Resolve the symlink to the underlying device.
3. Gather its serial, size, filesystem, and mount information.
4. Assert that the serial matches the Terraform value.
5. Assert that the device is not the block device backing `/`.
6. Assert that it is not mounted somewhere unexpected.
7. If unformatted, create the expected filesystem and label.
8. If formatted, assert that its filesystem type and label match expectations.
9. Mount it using `LABEL=srv-data` or `UUID=<uuid>`, not `/dev/sdb`.
10. Assert that `/srv` is a mount point after the task.

The formatting task should never use `force: true`.

### Docker dependency

Before setting Docker's data root to `/srv/docker`, the Docker role should
assert (gated so bare-metal hosts using `/var/lib/docker` are not affected):

```yaml
- name: Verify the Docker data filesystem is mounted
  ansible.builtin.assert:
    that:
      - ansible_mounts | selectattr('mount', 'equalto', '/srv') | list | length == 1
  when: docker_data_root.startswith('/srv')
```

This prevents Docker data from being written into the root filesystem beneath
an unmounted `/srv` directory.

### Existing-host migration

Because `srv1` and `srv2` already use `/srv`, the first storage-role refactor
should be run in check mode and then against one VM at a time:

```bash
ansible-playbook proxmox_guest_storage.yml -l srv2 --check --diff
ansible-playbook proxmox_guest_storage.yml -l srv2
ansible-playbook proxmox_guest_storage.yml -l srv1 --check --diff
ansible-playbook proxmox_guest_storage.yml -l srv1
```

Acceptance criteria:

- No filesystem is recreated.
- `/etc/fstab` changes only from a device path to a stable label or UUID.
- `/srv` remains mounted.
- Docker containers remain visible after a restart.

## Docker role refactor

### Role scope

The role should own Docker only on `docker_managed` hosts.

It should:

- Install the official Docker packages.
- Add the correct repository for the host architecture.
- Ensure the Docker service is enabled and running.
- Add the intended administrative user to the Docker group.
- Manage a declared Docker daemon configuration.

It must never run on `ai1`.

### Architecture handling

The current repository definition hard-codes `amd64`. For managed hosts, use an
explicit mapping:

```yaml
docker_apt_arch_map:
  x86_64: amd64
  aarch64: arm64
```

Resolve the architecture with an assertion that rejects unknown values. This
does not mean the role should be applied to `ai1`; it merely avoids embedding
an unnecessary x86-only assumption in a reusable role.

### Daemon configuration ownership

Instead of hard-coding a one-key JSON file, render a dictionary:

```yaml
docker_daemon_config_effective: >-
  {{
    docker_daemon_config
    | combine({'data-root': docker_data_root})
  }}
```

Render it with `to_nice_json` through a template. This makes future additions
such as log rotation explicit and reviewable.

Do not attempt to merge or manage the NVIDIA daemon configuration on `ai1`.

### Data-root migration safety

Changing Docker's data root on an existing machine can make existing images,
containers, and volumes appear to disappear. The role should distinguish:

- A new installation, where the configured data root can be established before
  Docker starts.
- An existing installation already using the desired root.
- An existing installation using a different nonempty root, which should fail
  with instructions rather than automatically moving data.

Automatic recursive moves of Docker state should not be part of the initial
role.

### Suggested validation

After applying the role:

```bash
docker info --format '{{json .DockerRootDir}}'
docker compose version
systemctl is-enabled docker
systemctl is-active docker
```

For `ai1`, use a separate read-only validation play:

```bash
docker info
docker info --format '{{json .Runtimes}}'
nvidia-smi
docker run --rm --runtime=nvidia <approved-test-image> ...
```

The GPU container test should be opt-in because it may pull a large image.

## Application deployment refactor

### Scope

Only `app_hosts` should receive application deployment tasks. Every member must
have:

```text
apps/<inventory_hostname>/docker-compose.yml
```

Current intended membership:

- `srv1`
- `ai1`

Do not add `srv2` until it has a real stack directory.

### Separate generic and workload-specific preparation

The generic Compose role should not create Traefik or Let's Encrypt paths on
every host.

Possible approaches:

1. A small `traefik_data` role applied to a `traefik_hosts` group.
2. A declared list of required directories in `host_vars/srv1.yml`.
3. A srv1-specific preparation playbook followed by the generic deployment.

For the present repository, a `traefik_hosts` group and focused role are the
clearest option.

### Compose deployment flow

> **Current state (`fcc40df`, `06b96fb`):** `deploy_apps.yml` now targets
> `app_hosts`, scopes `/srv/letsencrypt` and an idempotent `acme.json` task to
> `traefik_hosts`, and `apps/ai1/docker-compose.yml` mounts `/srv/deploy/litellm`
> as a read-only directory (`/app/config:ro`) to avoid single-file bind-mount
> stale-inode issues when Ansible replaces `config.yaml`.

Note on `community.docker.docker_compose_v2`: `ai1` runs Docker Compose v5.2.0
(from NVIDIA's OS image). The Ansible `docker_compose_v2` module has
historically been sensitive to Compose CLI output changes and adds collection
versioning overhead. Keeping plain `docker compose up -d --remove-orphans`
via `ansible.builtin.command` is simpler and more resilient for this homelab
until a concrete need arises.

If a reusable `compose_app` role is eventually desired, it can:

1. Assert that Docker is installed and reachable.
2. Assert that the local app source directory exists.
3. Create the remote deployment directory with explicit ownership/mode.
4. Copy configuration with intentional file modes.
5. Render encrypted secrets separately.
6. Run `docker compose config --quiet` remotely.
7. Deploy via `docker compose up -d --remove-orphans` (or `community.docker.docker_compose_v2` once verified against Compose v5).
8. Wait for services that declare health checks.

### Remote layout

The current one-stack-per-host layout at `/srv/deploy` is adequate. If hosts
later run multiple independently deployed stacks, migrate to:

```text
/srv/deploy/<stack-name>/
```

and represent stacks as data in host variables. Do not add that abstraction
until a host actually needs independently managed stacks.

### File reconciliation

`ansible.builtin.copy` adds and updates files but does not necessarily remove
files deleted from the repository. Choose and document one policy:

- Conservative: retain unknown remote files and periodically audit them.
- Authoritative: synchronize the directory with deletion after a dry-run.
- Release directory: upload to a versioned directory and switch an atomic
  symlink.

The conservative policy is safest initially. Do not enable synchronize/delete
without reviewing how ignored secret files are delivered.

### Compose image policy

Decide explicitly for each service whether it follows:

- A pinned release tag.
- An immutable digest.
- A deliberately rolling tag such as `latest`.

Application services should generally use release tags. Infrastructure agents
that intentionally auto-update may use rolling tags, but that should be a
documented choice rather than an accident.

## Terraform refactor

### Near-term: keep one root module

With two VMs, a separate module is optional. First make the existing
configuration safer and more explicit.

Introduce a typed VM variable:

```hcl
variable "vms" {
  type = map(object({
    vm_id       = number
    hostname    = string
    ip          = string
    memory_mb   = number
    data_gb     = number
    template_id = number
  }))
}
```

Retain the common CPU policy:

```hcl
cpu {
  type    = "host"
  cores   = 2
  sockets = 1
}
```

The user-selected policy is that Proxmox VMs always use `host`, so a per-VM CPU
type override is not needed.

### Explicit VM IDs

Record the existing IDs:

```hcl
srv1 = {
  vm_id = 100
  # ...
}

srv2 = {
  vm_id = 101
  # ...
}
```

Adding the already-existing IDs should produce an in-place/no-op plan. Confirm
that before applying.

Benefits:

- Easier recovery and imports.
- Predictable monitoring and backup identifiers.
- Less dependence on Proxmox's next-free-ID allocation.

### Stable resource keys

The `for_each` map keys are part of Terraform resource addresses. Changing
`srv1` to another key can cause a destroy/create plan unless a `moved` block or
`terraform state mv` is used.

Treat map keys as stable machine identities. A hostname rename should be a
planned state migration, not a casual map-key edit.

### Destruction protection

Evaluate both layers:

```hcl
lifecycle {
  prevent_destroy = true
}
```

and the provider's Proxmox VM protection setting.

Before enabling protection, test the normal update workflow. Document the
deliberate procedure required to remove a VM.

### Data-disk safety

Set explicit disk properties:

- Interface.
- Datastore.
- Size.
- File format.
- Serial.
- Backup policy.
- Replication policy.
- Discard behavior where supported.

Be careful when changing `for_each` keys or disk block identity: the provider
may interpret a disk as removed and another as added. Every storage-related
plan should be reviewed for the exact disk path and action.

### Optional module extraction

Extract `modules/proxmox_ubuntu_vm` when the third VM is added or when the
resource grows substantially.

Suggested interface:

```text
modules/proxmox_ubuntu_vm/
  main.tf
  variables.tf
  outputs.tf
```

Inputs:

- VM ID and name.
- Proxmox node and datastore.
- Template ID.
- IP, gateway, DNS, and domain.
- Memory.
- Data-disk size.
- Administrative user and SSH keys.

The module can keep CPU type `host` as an internal policy.

Outputs:

- VM ID.
- VM name.
- IPv4 address.
- MAC address if useful.

Bare-metal systems should not be represented by this module. They belong only
in Ansible inventory unless another provisioning system is introduced.

## Terraform state and operational safety

### Current risk

Local state (`terraform/core/terraform.tfstate`) is correctly ignored by Git,
but it lives only on the controller workstation and is a single point of
failure. State may also contain sensitive values and should never be committed
in plaintext.

### Target backend: Cloudflare R2

Because Cloudflare is already used in this environment, **Cloudflare R2**
(free tier up to 10 GB/month, encrypted at rest, S3-compatible, independent of
home Proxmox hardware) is the recommended backend. With Terraform v1.10+
(currently **v1.17.3** locally), native S3 lockfiles (`use_lockfile = true`)
provide state locking without DynamoDB.

Avoid storing the only copy of state on `srv1` or `srv2`; that creates a
recovery dependency on infrastructure described by the lost state.

### Cloudflare R2 setup instructions

1. **Create the bucket in the Cloudflare Dashboard:**
   - Go to **R2 Object Storage** (Cloudflare may prompt for a payment method on
     file to activate R2 even on the free tier).
   - Create a private bucket (e.g., `serverconfig-tfstate`) with public access
     disabled.
   - Copy your **Account ID** from the R2 Overview page. Your S3 endpoint is
     `https://<ACCOUNT_ID>.r2.cloudflarestorage.com`.

2. **Create a scoped R2 API token:**
   - Go to **Manage R2 API Tokens → Create API Token**.
   - Set **Permissions** to `Object Read & Write`.
   - Restrict **Specify bucket(s)** to `serverconfig-tfstate` only.
   - Save the generated **Access Key ID** and **Secret Access Key** (shown once).

3. **Add credentials to `terraform/core/.env` (gitignored):**
   ```bash
   AWS_ACCESS_KEY_ID="<r2-access-key-id>"
   AWS_SECRET_ACCESS_KEY="<r2-secret-access-key>"
   ```
   Terraform's `s3` backend reads these environment variables automatically, so
   no credentials are committed to Git.

4. **Add the `backend "s3"` block to `terraform/core/provider.tf`:**
   ```hcl
   terraform {
     backend "s3" {
       bucket                      = "serverconfig-tfstate"
       key                         = "core/terraform.tfstate"
       region                      = "auto"
       endpoints                   = { s3 = "https://<ACCOUNT_ID>.r2.cloudflarestorage.com" }
       use_lockfile                = true
       skip_credentials_validation = true
       skip_region_validation      = true
       skip_requesting_account_id  = true
       skip_metadata_api_check     = true
       skip_s3_checksum            = true
     }

     required_providers {
       proxmox = {
         source  = "bpg/proxmox"
         version = "0.111.0"
       }
     }
   }
   ```

### Migration procedure

1. Copy `terraform/core/terraform.tfstate` to a safe temporary backup outside
   the repo and record its SHA-256 checksum.
2. Add the `backend "s3"` block to `terraform/core/provider.tf` without
   changing any resources.
3. Source `terraform/core/.env` and migrate state:
   ```bash
   set -a; source terraform/core/.env; set +a
   terraform -chdir=terraform/core init -migrate-state
   ```
   Confirm `yes` when prompted to copy existing state to the new backend.
4. Run a full `terraform -chdir=terraform/core plan` and require `No changes`.
5. Confirm `core/terraform.tfstate` exists in the R2 bucket in the Cloudflare
   Dashboard.
6. Remove the stale local `terraform/core/terraform.tfstate` and
   `terraform.tfstate.backup` files once remote state is verified, and keep an
   encrypted offline backup according to a documented policy.

### Normal apply procedure

Use saved plans for infrastructure changes:

```bash
terraform fmt -check
terraform validate
terraform plan -out=change.tfplan
terraform show change.tfplan
terraform apply change.tfplan
terraform plan
```

The final plan should be clean.

Targeted applies should remain exceptional and should always be followed by a
full plan.

## Packer template lifecycle

### Keep the template minimal

The current approach of placing only the basic OS, SSH access, cloud-init, and
QEMU guest agent in the image is appropriate.

Do not bake Docker into the general VM template. Docker remains an Ansible
capability, which allows future non-Docker VMs and keeps the NVIDIA host
separate.

### Version templates

Avoid silently replacing template ID `9000` forever. Introduce a versioned
template policy, for example:

```text
ubuntu-2404-2026-07
ubuntu-2404-2026-10
```

Possible ID allocation:

```text
9000 -> original template
9001 -> next validated template
9002 -> later template
```

Existing VMs are full clones and do not need to be rebuilt simply because a
new template exists.

Each VM definition should retain the template ID from which it was created.
New VMs can use the newest validated template. Do not update every existing
VM's `template_id` without checking whether Terraform proposes replacement.

### Template validation

Before declaring a template usable:

- Boot a temporary clone.
- Confirm cloud-init completes.
- Confirm machine ID and SSH host keys are unique.
- Confirm QEMU guest agent connectivity.
- Run the Ansible baseline in check mode and normal mode.
- Run it a second time and confirm idempotence.
- Confirm shutdown/reboot operations from Proxmox work.

### Plugin and endpoint consistency

- Pin the Packer Proxmox plugin to a controlled compatible range.
- Commit any supported plugin lock metadata.
- Document why Packer, Terraform, and Ansible use particular Proxmox endpoints
  if they differ.
- Replace TLS verification bypasses with a trusted certificate when practical.

## Secrets management

### Current concerns

Ignored `.env` and `*.secrets.env` files keep secrets out of Git, which is good,
but they depend on a particular controller workstation and are easy to lose.

The LiteLLM `master_key` is committed in plaintext. Even if called a dummy key,
it is the real credential accepted by the proxy.

### Target approach

Use either:

- SOPS with age keys, or
- Ansible Vault.

SOPS is attractive when secrets should remain encrypted as structured YAML or
environment files. Ansible Vault is sufficient if Ansible is the only secret
delivery path.

### Migration order

1. Inventory every secret consumed by each stack.
2. Choose the encryption system and document key recovery.
3. Encrypt existing values without rotating them.
4. Render secret `.env` files through Ansible with mode `0600`.
5. Validate applications.
6. Only then rotate credentials deliberately.

Do not combine secret-delivery migration with credential rotation; separating
them simplifies rollback.

### Secret ownership

Define a single source for values shared by applications. For example, the
LiteLLM master key and Open WebUI API key should derive from one encrypted
variable rather than two manually synchronized plaintext strings.

## Ansible dependency management

Add `ansible/requirements.yml` with pinned or tightly bounded versions for:

```yaml
---
collections:
  - name: ansible.posix
    version: "<selected-version>"
  - name: community.general
    version: "<selected-version>"
  - name: community.docker
    version: "<selected-version>"
```

Choose versions compatible with the installed Ansible Core release. Update them
through reviewed dependency changes rather than implicitly relying on whatever
is installed on the controller.

Also document the supported Ansible Core version, either in a Python
requirements file, `pipx` instructions, or a dev-tool configuration.

## Validation and continuous integration

### Local validation commands

Provide a Makefile or task runner with targets such as:

```text
make fmt
make validate
make lint
make plan
```

The validation suite should include:

```bash
terraform fmt -check -recursive terraform/
terraform -chdir=terraform/core validate
packer fmt -check -recursive packer/
packer validate packer/ubuntu-2404/ubuntu.pkr.hcl
ansible-playbook --syntax-check ansible/site.yml
ansible-playbook --syntax-check ansible/proxmox_host.yml
ansible-lint ansible/
docker compose -f apps/srv1/docker-compose.yml config --quiet
docker compose -f apps/ai1/docker-compose.yml config --quiet
```

Commands that need credentials or network access should be separate from
offline validation.

### Idempotence testing

For non-destructive Ansible roles:

1. Apply once.
2. Apply again.
3. Require zero changes on the second run.

Some tasks, such as `file: state=touch`, always report changed. Replace those
patterns with idempotent file creation so that changed counts remain useful.

### Deployment health checks

After Compose deployment:

- Run `docker compose ps`.
- Require declared health checks to become healthy.
- Test required local endpoints.
- Test proxy routes from an appropriate network location.
- Test required cross-host dependencies, such as `srv1` reaching
  `ai1:4000/v1/models`.

## Security improvements

These should be staged independently from the structural refactor:

1. Enable SSH host-key checking and manage known hosts.
2. Replace Proxmox TLS verification bypasses with a trusted certificate chain.
3. Use least-privilege Proxmox API tokens for Terraform and Packer.
4. Review whether unrestricted passwordless sudo for `ops` remains desired.
5. Ensure Compose secrets are mode `0600`.
6. Avoid exposing management APIs on all interfaces unless required.
7. Pin important application images to releases or digests.

Security changes should not be hidden inside file moves or inventory renames.

## Staged implementation roadmap

## Stage 0: Record the baseline

- **Status:** Done
- **Homelab Priority:** Required
- **Notes:** Baseline verified across `srv1`, `srv2`, and `ai1` (including disk
  layouts, `/srv` mounts, NVIDIA driver/runtime state, and clean `terraform plan`).

### Changes

- Add this document.
- Document current inventory and operational commands.
- Record current Terraform plan output.
- Record current mount, Docker root, and Compose status on each host.

### Evidence to capture

```bash
terraform -chdir=terraform/core plan
ansible all -m ping
ansible proxmox_guests -b -m shell -a 'lsblk -f; findmnt /srv; docker info'
ansible ai1 -b -m shell -a 'docker info; nvidia-smi'
```

### Acceptance criteria

- Terraform reports no changes.
- All intended hosts are reachable.
- `/srv` and Docker root locations are known.
- The NVIDIA runtime is known to work before any refactor.

### Suggested commit

`Document current infrastructure baseline`

## Stage 1: Declare dependencies and offline checks

- **Status:** Not started
- **Homelab Priority:** Overkill for Homelab
- **Notes:** A full `Makefile` + `ansible-lint` + `requirements.yml` pipeline
  adds maintenance overhead for 4 hosts. Running `terraform plan` and
  `ansible-playbook --syntax-check` directly is sufficient until multiple
  controllers or contributors are involved.

### Changes

- Add `ansible/requirements.yml`.
- Add validation commands through a Makefile or task runner.
- Fix existing formatting and syntax warnings separately.

### Acceptance criteria

- A fresh controller can install the declared collections.
- Terraform, Packer, Ansible, and Compose offline validation passes.
- No remote hosts change.

### Suggested commit

`Add IaC dependency and validation tooling`

## Stage 2: Introduce capability-based inventory groups

- **Status:** Partially done (`06b96fb`)
- **Homelab Priority:** Done for current hosts; remaining groups are **When Needed**
- **Notes:** Added `[app_hosts]` (`srv1`, `ai1`) and `[traefik_hosts]` (`srv1`)
  in `ansible/inventory.ini`. Defer adding `baremetal_x86`, `docker_managed`,
  and `proxmox_guests` aliases until a bare-metal x86 host is actually added.

### Changes

- Add `proxmox_guests`, `baremetal_x86`, `nvidia_hosts`,
  `docker_managed`, `docker_hosts`, and `app_hosts`.
- Temporarily retain `proxmox_vms` as an alias if needed.
- Do not change playbook targeting yet unless a plan/check confirms
  equivalence.

### Verification

```bash
ansible-inventory --graph
ansible-inventory --host srv1
ansible-inventory --host srv2
ansible-inventory --host ai1
```

### Acceptance criteria

- `srv1` and `srv2` are in `docker_managed`.
- `ai1` is in `docker_hosts` but not `docker_managed`.
- Only `srv1` and `ai1` are in `app_hosts`.
- Inventory membership matches the table at the beginning of this document.

### Suggested commit

`Organize inventory by host capabilities`

## Stage 3: Add group and host variables

- **Status:** Not started
- **Homelab Priority:** When Needed
- **Notes:** Current inline playbook/role defaults are short and easy to read.
  Introduce `group_vars/` and `host_vars/` when a second class of Docker host
  (e.g., `baremetal_x86` using `/var/lib/docker`) actually needs different
  defaults.

### Changes

- Move common values into `group_vars/all.yml`.
- Move Proxmox guest values into `group_vars/proxmox_guests.yml`.
- Add NVIDIA ownership documentation to `group_vars/nvidia_hosts.yml`.
- Add only necessary host-specific values to `host_vars`.

### Verification

Use `ansible-inventory --host` to inspect effective variables. Do not run
configuration playbooks until unexpected precedence conflicts are resolved.

### Acceptance criteria

- `ai1` receives no Docker-install variables that trigger configuration.
- Proxmox guests resolve `docker_data_root` to `/srv/docker`.
- Future bare-metal Docker hosts would default to `/var/lib/docker`.

### Suggested commit

`Move host configuration into inventory variables`

## Stage 4: Split Proxmox storage from Docker

- **Status:** Not started
- **Homelab Priority:** When Needed
- **Notes:** Currently `proxmox_vms.yml` only targets `proxmox_vms` (`ai1` is
  already excluded). Extracting `proxmox_guest_storage` into its own role and
  playbook is only necessary once you manage Docker on a non-Proxmox Ubuntu
  host.

### Changes

- Extract storage tasks into `proxmox_guest_storage`.
- Change the Docker play to target `docker_managed`.
- Retain current device behavior temporarily if necessary; do not combine the
  role split with the stable-device migration unless both changes are easily
  reviewable.

### Verification order

1. Syntax check.
2. Check mode against `srv2`.
3. Normal run against `srv2`.
4. Second run against `srv2`, expecting no changes.
5. Repeat for `srv1`.
6. Confirm no play targets `ai1` with the Docker role.

### Acceptance criteria

- No running containers disappear.
- Docker remains rooted at `/srv/docker` on both VMs.
- `ai1` has no package or daemon configuration changes.

### Suggested commits

- `Extract Proxmox guest storage role`
- `Target Docker role by managed capability`

## Stage 5: Make data-disk identity stable

- **Status:** Done (`06b96fb`)
- **Homelab Priority:** Required
- **Notes:** Implemented in `ansible/proxmox_vms.yml` using Proxmox's existing
  `/dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi1` path, `e2label`
  (`srv-data`), and `LABEL=srv-data` in `/etc/fstab` on both `srv1` and `srv2`
  (verified idempotent, zero downtime, no Terraform disk changes needed).

### Changes

- Add a disk serial in Terraform.
- Apply it to one VM and inspect the generated stable path.
- Update the storage role to validate and use that identity.
- Change `/etc/fstab` to use a label or UUID.

### Rollout

Use `srv2` first because it currently has no application stack. After
successful reboot and idempotence checks, roll out to `srv1`.

### Acceptance criteria

- Terraform does not replace any disk.
- `/srv` survives a reboot.
- Device-letter changes would not break mounting.
- The role refuses to format an unexpected device.
- Docker containers and volumes remain intact.

### Rollback

- Restore the previous `/etc/fstab` entry if the stable identifier is wrong.
- Do not remove the existing filesystem.
- Revert the Ansible change before rerunning the role.

### Suggested commits

- `Assign stable serials to VM data disks`
- `Mount Proxmox guest data disks by stable identity`

## Stage 6: Harden the Docker role

- **Status:** Not started
- **Homelab Priority:** When Needed (partially **Overkill for Homelab**)
- **Notes:** `arch=amd64` and the minimal `daemon.json` work fine for current
  x86-64 Proxmox VMs. Add the arch map, templated `daemon.json`, and
  `when: docker_data_root.startswith('/srv')` mount assertion when adding
  ARM/bare-metal managed Docker hosts or extra daemon options (like log
  rotation). Automated data-root migration guards are overkill for now.

### Changes

- Add architecture mapping.
- Render a structured daemon configuration.
- Assert the configured data filesystem is mounted.
- Ensure Docker is enabled and active.
- Refuse automatic migration from an unexpected existing data root.

### Acceptance criteria

- Two consecutive runs are idempotent.
- Docker root remains `/srv/docker` on Proxmox guests.
- No Docker task runs on `ai1`.
- Existing containers remain available.

### Suggested commit

`Harden managed Docker installation role`

## Stage 7: Refactor Compose deployment

- **Status:** Partially done (`fcc40df`, `06b96fb`)
- **Homelab Priority:** Core cleanup **Done**; remaining abstractions are **Overkill for Homelab**
- **Notes:** `deploy_apps.yml` now targets `app_hosts` (`srv2` skipped), scopes
  Let's Encrypt and an idempotent `acme.json` to `traefik_hosts`, and
  `apps/ai1/docker-compose.yml` uses a read-only directory bind mount for
  `litellm` (`/srv/deploy/litellm:/app/config:ro`) to prevent stale-inode
  issues. Extracting a `compose_app` role, switching to `docker_compose_v2`
  (risky against Compose v5.2.0 on `ai1`), and building custom config-reconcile
  automation are overkill while the playbook is ~50 lines.

### Changes

- Target `app_hosts`.
- Add a `compose_app` role.
- Move Traefik preparation to a focused role/group.
- Validate Compose before applying.
- Use `community.docker.docker_compose_v2`.
- Add post-deployment health verification.

### Rollout

Test independently:

```bash
ansible-playbook deploy_apps.yml -l srv1
ansible-playbook deploy_apps.yml -l ai1
```

Then test an unrestricted `deploy_apps.yml` run and confirm it targets only
those hosts.

### Acceptance criteria

- `srv2` is skipped because it is not an app host.
- Traefik-specific paths are created only on `srv1`.
- `ai1` retains NVIDIA Docker configuration.
- Both stacks validate and start successfully.
- A second deployment is idempotent.

### Suggested commits

- `Add reusable Compose application role`
- `Scope Traefik storage preparation to edge hosts`

## Stage 8: Make Terraform definitions explicit

- **Status:** Partially done (`a0b5d5e`)
- **Homelab Priority:** Explicit `vm_id` **Done**; remaining items are **When Needed / Overkill**
- **Notes:** Pinned explicit `vm_id` (`100` for `srv1`, `101` for `srv2`) in
  `terraform/core/main.tf` and verified `terraform plan` reports no changes.
  Defer typed `variable "vms"`, `prevent_destroy`, explicit `memory` overrides,
  and module extraction until you add a 3rd+ VM or want stricter guardrails.

### Changes

- Add explicit current VM IDs.
- Introduce typed VM input data.
- Add disk serial and explicit disk policies if not already done.
- Add destruction protection after validating the workflow.

### Acceptance criteria

- A full plan shows no replacement of VM 100 or 101.
- Disk actions are absent unless deliberately planned.
- After apply, a full plan reports no changes.

### Suggested commits

- `Define typed Proxmox VM inventory`
- `Protect managed Proxmox VMs from accidental destruction`

## Stage 9: Migrate Terraform state

- **Status:** Not started
- **Homelab Priority:** Required / Recommended
- **Notes:** Local `terraform.tfstate` is a real single point of failure if the
  workstation is lost. Follow the Cloudflare R2 setup instructions in
  [Terraform state and operational safety](#terraform-state-and-operational-safety)
  above (~5 minutes, free tier, native `use_lockfile = true`).

### Changes

- Select an independent encrypted remote backend.
- Back up and migrate state.
- Document backend recovery.

### Acceptance criteria

- `terraform plan` reports no changes after migration.
- State version history is available.
- A recovery test can retrieve an earlier version.
- No plaintext state is committed.

### Suggested commit

`Configure remote Terraform state backend`

Do not include backend credentials in the commit.

## Stage 10: Version the Packer template lifecycle

- **Status:** Not started
- **Homelab Priority:** Overkill for Homelab
- **Notes:** Only worth revisiting when you actually need to build a newer
  Ubuntu template (e.g., Ubuntu 26.04 LTS). Existing VMs are full clones and
  are updated in place.

### Changes

- Pin plugin compatibility.
- Create a new versioned template rather than overwriting the current template.
- Validate a temporary clone.
- Allow new VM definitions to select the new template.

### Acceptance criteria

- Existing VMs have no Terraform changes.
- A test clone completes cloud-init and Ansible configuration.
- Template provenance and build date are documented.

### Suggested commit

`Version Proxmox Ubuntu template builds`

## Stage 11: Encrypt application secrets

- **Status:** Not started
- **Homelab Priority:** Required / Recommended
- **Notes:** Worth doing soon because `.env` and `*.secrets.env` currently live
  only on one workstation, and `sk-1234` is committed in plaintext in both
  `apps/ai1/litellm/config.yaml` and `apps/srv1/docker-compose.yml`. Keep it
  simple: pick one tool (SOPS+age if you also want to encrypt Terraform/Compose
  `.env` files directly; Ansible Vault if you prefer zero extra binaries).

### Changes

- Select SOPS or Ansible Vault.
- Encrypt existing values without rotating them.
- Render environment/configuration files through Ansible.
- Remove tracked plaintext credentials.
- Rotate credentials in a later, separate operation.

### Acceptance criteria

- A new authorized controller can deploy using documented key recovery.
- Git contains no plaintext operational credentials.
- Open WebUI can list models from LiteLLM.
- vLLM can access required model resources.
- Repeated deployment does not expose secrets in logs.

### Suggested commits

- `Add encrypted Ansible secret workflow`
- `Render application secrets during deployment`
- `Remove plaintext application credentials`

## Adding future hosts

### New Proxmox VM

1. Add a stable Terraform VM entry with an explicit VM ID.
2. Review and apply the Terraform plan.
3. Add the host to `proxmox_guests`.
4. It inherits `docker_managed` and `linux_servers`.
5. Run baseline, storage, and Docker playbooks.
6. Add it to `app_hosts` only after creating `apps/<hostname>/`.
7. Deploy and validate its stack.

### New x86-64 bare-metal Ubuntu server

1. Install Ubuntu and establish the `ops` account/SSH access.
2. Add it to `baremetal_x86`.
3. It inherits `linux_servers` and `docker_managed`.
4. Do not add it to `proxmox_guests`.
5. Keep Docker at `/var/lib/docker` unless that server has a deliberately
   designed data filesystem.
6. If it has special storage, create a separate storage group or host-specific
   role rather than pretending it has the Proxmox disk layout.
7. Add it to `app_hosts` only when an application stack exists.

### New NVIDIA system

1. Add it to `nvidia_hosts`.
2. Confirm it inherits `docker_hosts` and `linux_servers`.
3. Confirm it does not inherit `docker_managed`.
4. Run read-only NVIDIA/Docker validation.
5. Add it to `app_hosts` only after creating its stack.
6. Never use the ordinary Docker role unless ownership of the NVIDIA Docker
   installation is deliberately changed.

## Rollback principles

- Inventory and variable refactors should be reversible by reverting their
  commit; they should not change machines until a playbook is run.
- Role extractions should retain behavior before adding new behavior.
- Storage changes must never destroy or recreate a filesystem as rollback.
- Terraform changes should use saved plans and must be rejected if they show
  unexpected replacement.
- Secret-delivery changes should preserve current secret values until the new
  path is validated.
- Application deployment changes should preserve persistent volumes and data
  paths.
- Apply high-risk changes to `srv2` before `srv1` when possible.

## Definition of done

### Core homelab goals (required / recommended)

- [x] `ai1` cannot receive the Ansible Docker role through group inheritance.
- [x] Proxmox VM storage uses a stable device identity (`/dev/disk/by-id/...drive-scsi1`) and `LABEL=srv-data` in `/etc/fstab`.
- [x] Application deployment targets only `app_hosts` (`srv1`, `ai1`).
- [x] Traefik-specific preparation (`acme.json`) is scoped to `traefik_hosts` and is idempotent.
- [x] LiteLLM config uses a directory bind mount to avoid stale-inode issues on Ansible file replacement.
- [x] Terraform VM IDs are explicit (`100`, `101`) and `terraform plan` reports no drift.
- [ ] Terraform state is migrated to Cloudflare R2 (see Stage 9).
- [ ] Operational secrets are encrypted into Git and tracked plaintext keys (`sk-1234`) are removed (see Stage 11).

### Deferred / scale-driven goals (do only when needed)

- [ ] Add `baremetal_x86` / `docker_managed` groups and split `proxmox_guest_storage` from `docker` (when adding a bare-metal x86 Docker host).
- [ ] Move defaults into `group_vars/` and `host_vars/`, and harden the `docker` role for multi-arch / custom `daemon.json` (when host diversity grows).
- [ ] Extract a Terraform VM module and add `prevent_destroy` / typed inputs (when adding VM #3+).
- [ ] Version Packer templates (when building the next Ubuntu LTS template).
- [ ] Add `ansible/requirements.yml`, `Makefile`, and offline lint/CI checks (if managing from multiple controllers or with collaborators).

## Decisions to make during implementation

The following choices should be made explicitly at the relevant stage rather
than assumed now:

1. Whether to use SOPS or Ansible Vault (remaining high-priority decision).
2. ~~Which remote Terraform backend to use~~ — **Decided: Cloudflare R2 (`backend "s3"` with `use_lockfile = true`).**
3. Whether to enable both Terraform `prevent_destroy` and Proxmox protection (defer until needed).
4. Whether Compose deployment should retain or delete unknown remote files.
5. Whether to introduce a Terraform module immediately or when the third VM is
   added.
6. Which baseline tasks are safe for the NVIDIA OS image.
7. Whether future Proxmox hosts will have sufficiently identical CPUs to retain
   the `host` CPU policy and migration compatibility.
8. How frequently Packer templates and application images should be reviewed
   and updated.

