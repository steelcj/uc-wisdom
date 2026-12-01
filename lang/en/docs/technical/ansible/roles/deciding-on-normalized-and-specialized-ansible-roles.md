# Deciding on Normalized and Specialized Ansible Roles

## Principle

**Normalize** = the irreducible set that is safe and beneficial on every node, whether it becomes a headless server or a laptop someone interacts with. If a role produces reports nobody reads on a desktop, forces a reboot the user didn't choose, or conflicts with the other family's tooling, it doesn't belong here.

**Specialize** = the family baseline (server or desktop additions) plus the application layer, composed as one role per target.

---

## Normalize: revised role list

| Role | Status | Reasoning |
|---|---|---|
| `robertdebock.selinux` | **Keep** (RedHat conditional) | Already guarded. |
| `robertdebock.sysctl` | **Keep** | Basic network hardening is safe on desktops too; the baseline doc recommends it for both. |
| `robertdebock.hostname` | **Keep** | Universal. |
| `robertdebock.ca_certificates` | **Add** | Every node needs trusted CAs for TLS. Lightweight, no side effects. |
| `robertdebock.auto_update` | **Add** | Security patches are universal. Set `auto_update_reboot_allowed: false` in desktop group_vars so the user chooses when to restart. |
| `robertdebock.apt_autostart` | **Add** | Prevents a newly installed package from starting before it's configured. Zero downside. |
| `robertdebock.umask` | **Add** | Prevents world-readable files by default. Safe everywhere. |
| `robertdebock.ntp` | **Add** (or `geerlingguy.ntp`) | Time sync is universal. Robert's lists Ubuntu 22.04 only; Geerling's covers 24.04 (Mint 22 base). Pick one and test on Mint. |
| `robertdebock.auditd` | **Remove** | Server-only. Adds load, produces reports a desktop user can't act on. |
| `robertdebock.rsyslog` | **Remove** | Forwarding needs a central server. Desktops don't have one. |
| `uc_firewall` | **Remove** | Servers use Foomuuri, desktops use ufw. Two different tools can't share one unconditional call. Move to specialize per-family. |

The resulting normalize is six unconditional roles plus the SELinux conditional. Small, fast, safe for every node.

---

## Specialize: Caddy static site server

Create role **`uc_caddy_static`** (or `uc_webserver`). It owns the server baseline and the application:

### Server baseline (imported or depended-on by `uc_caddy_static`)

| Need | Role | Source |
|---|---|---|
| Firewall (Foomuuri) | `uc_firewall` | Your role, with `uc_firewall_stages: [onboard, normalize, specialize]` |
| SSH hardening | `devsec.ssh_hardening` | DevSec collection |
| Kernel/login/PAM hardening | `devsec.os_hardening` | DevSec collection (replaces sysctl+umask+ulimit on servers — they're already in normalize for the universal subset, so tune DevSec to not conflict, or skip `os_hardening` and keep the normalize roles) |
| `noexec` on `/tmp`, `/var/tmp`, `/dev/shm` | `robertdebock.mount_options` | |
| Audit | `robertdebock.auditd` | Moved from normalize |
| Integrity | `robertdebock.aide` | |
| Unowned files | `robertdebock.unowned_files` | |
| `/etc` in Git | `debops.etckeeper` | Optional, test standalone |
| Journal retention | `debops.journald` | Optional |
| Log rotation | `robertdebock.logrotate` | |
| Central syslog | `robertdebock.rsyslog` | Moved from normalize; only when a log server exists |
| Send-only mail | `debops.nullmailer` | For alerts |
| Daily summary | `robertdebock.logwatch` | Needs nullmailer |
| Disk space alarm | `robertdebock.diskspace` | |
| Performance history | `robertdebock.sysstat` | |
| Backups | `roles-ansible.restic` | |
| Scheduled reboots | `robertdebock.reboot` | Maintenance window |

### Application layer (the reason this node exists)

| Need | Role | Status |
|---|---|---|
| Install and configure Caddy | **`uc_caddy`** | **Gap: create** |
| Static site deployment | Part of `uc_caddy` or a separate `uc_static_site` | Depends on your deploy method (git pull, rsync, or a CI hook) |
| TLS | Built into Caddy's ACME | No extra role needed |

**`uc_caddy` should do:**
- Install Caddy (official apt repo or package)
- Manage the Caddyfile (template with site blocks from group/host vars)
- Enable and start the service
- Open the right ports via `uc_firewall` stage vars
- Optionally: configure a `caddy` user, set web root ownership, reload on config change

This is the one genuinely new role needed for this target. Everything else is existing roles composed together.

---

## Specialize: Mint Cinnamon developer workstation

Create role **`uc_dev_workstation`**:

### Desktop baseline

| Need | Role | Source |
|---|---|---|
| Firewall (ufw) | `robertdebock.firewall` | Replaces `uc_firewall` for desktops. The user can manage it with gufw. |
| Low-memory guard | `robertdebock.earlyoom` | Optional; useful on older hardware |
| Power optimization | `robertdebock.powertop` | Optional; laptops |
| Screen lock / idle timeout | **`uc_screen_lock`** | **Gap: create** (dconf settings per DE) |
| Privacy defaults | **`uc_privacy_defaults`** | **Gap: create** (disable telemetry/crash reporting) |
| Browser policies | **`uc_browser_policies`** | **Gap: create** (Firefox `policies.json`) |
| Firmware updates | **`uc_fwupd`** | **Gap: create** (install fwupd, enable timer) |
| Disk health | **`uc_smartmontools`** | **Gap: create** (physical machines only) |

### Development tools

| Need | Role | Source |
|---|---|---|
| Git | `robertdebock.git` | |
| VS Code | `robertdebock.code` | |
| Build tools | `robertdebock.buildtools` | |
| Node/npm | `robertdebock.npm` | |
| Python/pip | `robertdebock.python_pip` | |
| Rust/cargo | `robertdebock.cargo` | Optional |
| Java | `robertdebock.java` | Optional |
| Terraform | `robertdebock.terraform` | If applicable |
| Molecule (Ansible dev) | `robertdebock.molecule` | If developing roles on this machine |

### Container host (your workstation runs Incus)

| Need | Role | Status |
|---|---|---|
| Incus | **`uc_incus`** | **Gap: create** |

**`uc_incus` should do:**
- Install Incus (official repo or package)
- Initialize the daemon (storage pool: Btrfs per your setup, bridge network)
- Configure the default profile
- Optionally: set up the REST API listener for remote management
- Start and enable services

Start from `debops.lxd` as prior art, adapt to Incus's command structure and config format.

---

## New roles to create (priority order)

| Role | Target | Why | Complexity |
|---|---|---|---|
| `uc_caddy` | Web servers | No role exists for Caddy anywhere. This is the core of your static hosting product. | Medium |
| `uc_incus` | Workstations, container hosts | You already use Incus; no role exists. | Medium-High |
| `uc_screen_lock` | Desktops | Quick win. dconf write, per-DE defaults. | Low |
| `uc_privacy_defaults` | Desktops | Quick win. Remove/disable reporting packages. | Low |
| `uc_browser_policies` | Desktops | Quick win. Write `policies.json`. | Low |
| `uc_fwupd` | Desktops, physical servers | Package install + systemd timer. | Low |
| `uc_smartmontools` | Physical servers and desktops | Package + `smartd.conf` template. | Low |
| `uc_restore_test` | Servers and desktops | Cron job: `restic restore` a sample, report success/failure. | Low-Medium |

The three "quick win" desktop roles (screen lock, privacy, browser) can each be done in under an hour and immediately make the workstation specialize target complete.

---

## One structural change to `specialize.yml`

Remove the unconditional `uc_firewall` call at the bottom. Each specialize role brings its own firewall (servers: `uc_firewall`/Foomuuri; desktops: `robertdebock.firewall`/ufw). The stage-namespaced vars already support this — the firewall rules for the specialize stage live in `normalized/<env>/group_vars/<group>.yml`, which is exactly where the group-specific rules belong.

This keeps `specialize.yml` as the thin wrapper it already is: assert the role exists, include it. The role itself decides what it needs.