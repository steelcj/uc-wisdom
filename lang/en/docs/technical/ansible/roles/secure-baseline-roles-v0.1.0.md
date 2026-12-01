---
dcterms:title: "Secure Baseline Roles for Servers and Desktops"
dcterms:identifier: secure-baseline-roles
dcterms:version: "0.1.0"
dcterms:created: 2026-11-29
dcterms:modified: 2026-11-29
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Secure Baseline Roles for Servers and Desktops

The Ansible roles to apply to every uc-gradus server and desktop for security, privacy and long-term maintenance. Each need is listed whether or not a role exists for it. Where no suitable role exists, the need is marked as a gap, a role that needs to be created.

Robert de Bock's roles are the starting point <a id="cite-cache"></a>([Universal Cake, 2026](#ref-cache)). Where another author does the job better, or covers a need he does not, that author's role is proposed instead. Every role recommended here was checked on 2026-11-29: the repository exists, has commits in 2026, and lists Debian or Ubuntu as a tested platform, unless a note says otherwise. Read each role's repository before adopting it, following the consultation procedure in the Ansible Roles document.

<a id="navigation"></a>
## Navigation

- [How to read the tables](#how-to-read-the-tables)
- [Role authors](#role-authors)
- [Server baseline](#server-baseline)
- [Desktop baseline](#desktop-baseline)
- [Beyond the baseline: containers](#beyond-the-baseline-containers)
- [Gaps: roles to create](#gaps-roles-to-create)
- [Rules for combining authors](#rules-for-combining-authors)
- [Open questions](#open-questions)
- [References](#references)

<a id="how-to-read-the-tables"></a>
## How to read the tables

| Status | Meaning |
|---|---|
| Available | A role from Robert de Bock covers the need. |
| Available, other author | No suitable role from Robert, or another author's role is clearly stronger. The author is named in the Source column. |
| Not a role | The need is met at install time or by the distribution's default, not by Ansible. |
| Gap: role to create | No suitable role was found among the authors in this document. uc-gradus writes its own, starting from Robert's `skeleton` template. |

The Source column uses the role name as written in `requirements.yml` or as the collection-qualified name.

[Return to navigation](#navigation)

<a id="role-authors"></a>
## Role authors

| Author | What they are strong at | Licence | Fit for uc-gradus |
|---|---|---|---|
| Robert de Bock, `robertdebock.*` | Over 170 small, single-purpose roles, each tested across many distributions with Molecule. Consistent structure and naming. | Apache 2.0 | The plumbing: bootstrap, users, updates, logs, audit tools. |
| DevSec Hardening Framework, `devsec.hardening` <a id="cite-devsec"></a>([DevSec Hardening Framework, 2026](#ref-devsec)) | Security hardening as its whole purpose: `os_hardening` and `ssh_hardening`, based on published hardening guides, with matching automated tests. Tested on Debian 12 and 13 and Ubuntu 22.04 and 24.04. | Apache 2.0 | The hardening layer on servers, especially SSH. |
| DebOps, `debops.debops` <a id="cite-debops"></a>([DebOps, 2026](#ref-debops)) | A large Debian-focused collection covering many system details others skip, such as AppArmor, etckeeper, journald and send-only mail. Its roles can be used standalone, but some need DebOps helper roles such as `debops.secret` <a id="cite-debopsfaq"></a>([DebOps, n.d.](#ref-debopsfaq)). | GPL 3.0 | Fills several of Robert's gaps on Debian servers. |
| Ansible Lockdown, `DEBIAN13-CIS`, `UBUNTU24-CIS` <a id="cite-lockdown"></a>([Ansible Lockdown, 2026](#ref-lockdown)) | Full CIS benchmark implementations, including the CIS Debian 13 Benchmark v1.0.0. | MIT | Compliance checking. Heavy, so use it to audit rather than to configure. |
| konstruktoid, `konstruktoid.hardening` <a id="cite-konstruktoid"></a>([konstruktoid, 2026](#ref-konstruktoid)) | One thorough hardening role for Debian and Ubuntu, closely maintained. | Apache 2.0 | Lists only Debian 13 and Ubuntu 26.04, so not Mint 22. Keep in view as an alternative to `os_hardening`. |
| Jeff Geerling, `geerlingguy.*` <a id="cite-geerling"></a>([Geerling, 2026](#ref-geerling)) | Widely used, clearly documented roles with simple variables. `security` covers SSH hardening, fail2ban, sudoers and automatic updates in one role. `ntp` is tested on every Debian and Ubuntu release. | BSD or MIT | `ntp` for Mint desktops. `security` as a one-role option for small machines. His `firewall` role uses iptables, so it does not fit Foomuuri. |
| PyratLabs <a id="cite-pyratlabs"></a>([PyratLabs, n.d.](#ref-pyratlabs)) | `ansible-role-k3s`, a well-regarded role for single k3s servers and high-availability clusters, updated in 2026. | BSD 3-Clause | Not part of the baseline. Use if uc-gradus ever runs Kubernetes. Its `ansible-role-restic` has not been updated since 2021, so the Roles Ansible restic role is preferred. |
| Roles Ansible, `roles-ansible.restic` <a id="cite-restic"></a>([Roles Ansible, 2026](#ref-restic)) | restic backups: encrypted, deduplicated, and able to resume over a slow or interrupted connection. | MIT | Backups for servers and desktops. |
| Robert Wimmer (githubixx), `githubixx.ansible_role_wireguard` <a id="cite-wireguard"></a>([Wimmer, 2026](#ref-wireguard)) | WireGuard networks between hosts, maintained for years, tested on Debian 12 and 13 and Ubuntu 22.04 and 24.04. | GPL 3.0 or later | Private administration access without a commercial coordination service. |

[Return to navigation](#navigation)

<a id="server-baseline"></a>
## Server baseline

For Debian 13 servers. Everything here is part of the baseline unless the Notes say "optional".

### Access and identity

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Make the node manageable | `bootstrap`, `core_dependencies` | Robert de Bock | Available | Already used by `onboard.yml`. |
| Users, groups, keys and sudo | `users` | Robert de Bock | Available | Sets sudo options per group and manages authorized keys. |
| SSH server hardening | `ssh_hardening` | DevSec | Available, other author | Preferred over `robertdebock.openssh` because hardened defaults are the role's whole purpose. Key-only login, no root login, modern ciphers. |
| Repeated failed logins | `fail2ban` | Robert de Bock | Available | |
| Private administration network | `ansible_role_wireguard` | githubixx | Available, other author | Optional. Lets SSH be reachable only over WireGuard. |

### Network protection

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Firewall | Foomuuri | None | Gap: role to create | Owner decision. The only existing role found is part of a router collection for Armbian with one star and no documented release <a id="cite-clammy"></a>([lanefu, 2025](#ref-clammy)). Read it as prior art, then write a general role. |

### Patching

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Apply updates | `update` | Robert de Bock | Available | |
| Automatic security updates | `auto_update` | Robert de Bock | Available | Uses unattended-upgrades on Debian. `debops.unattended_upgrades` is a richer alternative. |
| Scheduled reboots after kernel updates | `reboot` | Robert de Bock | Available | Run in a maintenance window so fixes actually take effect. |
| Services stay off when first installed | `apt_autostart` | Robert de Bock | Available | Closes the window where a new service runs before it is configured. |

### System hardening

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Kernel, login, umask, limits and PAM hardening | `os_hardening` | DevSec | Available, other author | Covers what `robertdebock.sysctl`, `umask` and `ulimit` would. Use one or the other, not both. |
| Safe mount options on `/tmp`, `/var/tmp` and `/dev/shm` | `mount_options` | Robert de Bock | Available | Check for overlap with `os_hardening` first. |
| Hide other users' processes | `proc_hidepid` | DebOps | Available, other author | Optional. For servers with more than one login user. |
| Mandatory access control | `apparmor` | DebOps | Available, other author | AppArmor is on by default in Debian, so this role is for changing profiles, not for turning it on. |

### Time and trust

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Time sync and timezone | `ntp` | Robert de Bock | Available | Also sets the timezone. |
| Trusted certificate authorities | `ca_certificates` | Robert de Bock | Available | |

### Audit and integrity

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Record who did what | `auditd` | Robert de Bock | Available | |
| Detect changed files | `aide` | Robert de Bock | Available | Tune what it watches before relying on its reports. |
| Find files with no owner | `unowned_files` | Robert de Bock | Available | |
| Track every change to `/etc` | `etckeeper` | DebOps | Available, other author | Keeps `/etc` in Git, so any change can be seen and undone. |
| Compliance check against CIS | `DEBIAN13-CIS` | Ansible Lockdown | Available, other author | Optional. Run in audit mode to report, not to configure. |

### Logs and alerts

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Journal size and retention | `journald` | DebOps | Available, other author | Debian 13 logs to the journal by default. Limiting retention keeps less personal data. |
| Rotate text logs | `logrotate` | Robert de Bock | Available | |
| Forward logs to a central server | `rsyslog` | Robert de Bock | Available | Optional. Only when a central log server exists. |
| Send-only mail for alerts | `nullmailer` | DebOps | Available, other author | Simpler than a full `postfix` setup when the server only sends. |
| Daily summary | `logwatch` | Robert de Bock | Available | Needs the send-only mail above. |
| Fail before disks fill up | `diskspace` | Robert de Bock | Available | |
| Performance history | `sysstat` | Robert de Bock | Available | |
| Disk health warnings | smartmontools | None | Gap: role to create | Physical servers only. |

### Recovery

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Encrypted, deduplicated backups | `restic` | Roles Ansible | Available, other author | Preferred over `robertdebock.backup`, which makes plain local archives. |
| Regular restore test | Restore test | None | Gap: role to create | Restore a sample from the latest backup on a schedule and report the result. |

[Return to navigation](#navigation)

<a id="desktop-baseline"></a>
## Desktop baseline

For Linux Mint 22 (Ubuntu 24.04 base) and Debian desktops. The goal is protection that does not get in the user's way.

### Access and identity

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Make the machine manageable | `bootstrap`, `core_dependencies` | Robert de Bock | Available | |
| Users and groups | `users` | Robert de Bock | Available | |
| Remote administration | `ssh_hardening` and `fail2ban` | DevSec, Robert de Bock | Available | Optional. Only if the machine is managed remotely. Otherwise leave SSH uninstalled. `geerlingguy.security` does both in one role, but it also manages automatic updates, so turn that off if `auto_update` is used. |
| Private administration network | `ansible_role_wireguard` | githubixx | Available, other author | Optional, with remote administration. |

### Network protection

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Firewall the user can manage | `firewall` | Robert de Bock | Available | Uses ufw and removes firewalld. The user can manage it with gufw. |

### Patching

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Apply updates | `update` | Robert de Bock | Available | |
| Automatic security updates | `auto_update` | Robert de Bock | Available | No forced reboots. The user chooses when to restart. |
| Firmware updates | fwupd | None | Gap: role to create | Firmware fixes matter on laptops. The role installs fwupd and enables its refresh timer. |

### System hardening

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Kernel network settings | `sysctl` | Robert de Bock | Available | Network settings only. Full `os_hardening` is too strict for a desktop. |
| Private default file permissions | `umask` | Robert de Bock | Available | |
| Mandatory access control | AppArmor | Distribution default | Not a role | On by default in Mint and Debian. |
| Screen lock and idle timeout | Screen lock | None | Gap: role to create | Set through dconf, with defaults per desktop environment (Cinnamon, MATE, GNOME). |

### Privacy

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Full-disk encryption | Installer | Ventoy automated install | Not a role | Done at install time. Robert's `luks` role is only for extra data drives. |
| Reporting and telemetry off by default | Privacy defaults | None | Gap: role to create | Turns off crash reporting and usage reporting packages, with the user's choice recorded. |
| Browser privacy settings | Browser policies | None | Gap: role to create | Firefox enterprise policies: tracking protection, telemetry off, no saved passwords in the browser. |

### Time and trust

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Time sync | `ntp` | Jeff Geerling | Available, other author | Tested on every Ubuntu release, so it suits Mint 22. Robert's `ntp` lists Ubuntu 22.04 only. |
| Trusted certificate authorities | `ca_certificates` | Robert de Bock | Available | |

### Maintenance and recovery

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| Stay responsive on low memory | `earlyoom` | Robert de Bock | Available | Most useful on older machines. |
| Disk health warnings | smartmontools | None | Gap: role to create | The same role as for servers, with desktop notifications. |
| Encrypted backups | `restic` | Roles Ansible | Available, other author | Resumes over slow or interrupted connections. |
| Regular restore test | Restore test | None | Gap: role to create | The same role as for servers. |

### Left off desktops on purpose

`auditd` and `aide` produce reports an ordinary user cannot act on, and add load on older hardware. `noexec` on `/tmp` breaks some installers and updaters. `logwatch` needs outgoing mail that a home desktop usually cannot send. These belong on servers, where someone reads the results.

[Return to navigation](#navigation)

<a id="beyond-the-baseline-containers"></a>
## Beyond the baseline: containers

Only for machines that host containers, such as the workstation, which already runs Incus.

| Need | Role | Source | Status | Notes |
|---|---|---|---|---|
| LXC containers | `lxc` | DebOps | Available, other author | Debian-focused. |
| LXD containers | `lxd` | DebOps | Available, other author | |
| Incus containers and virtual machines | Incus | None | Gap: role to create | Incus is a community fork of LXD, so `debops.lxd` is the closest starting point. |
| Lightweight Kubernetes | `ansible-role-k3s` | PyratLabs | Available, other author | Optional. Only if Kubernetes is ever needed. |

[Return to navigation](#navigation)

<a id="gaps-roles-to-create"></a>
## Gaps: roles to create

In order of priority. Each starts from Robert's `skeleton` template, so it matches his structure and can be offered upstream.

| Role to create | Used on | Why it matters | Starting point |
|---|---|---|---|
| Foomuuri | Servers | The chosen firewall has no general-purpose role. | The `foomuuri` role in `lanefu/ansible-collection-clammy`, as prior art. |
| Incus | Container hosts | Incus has no role from any author in this document, and the workstation already uses it. | `debops.lxd`, adapted to Incus. |
| Restore test | Servers and desktops | A backup is only trusted after a restore has been tested. | restic's `restore` and `check` commands. |
| fwupd | Desktops, physical servers | Firmware fixes for security flaws reach machines without manual work. | The `fwupd` package and its refresh timer. |
| smartmontools | Physical servers and desktops | Warns of a failing disk before data is lost. | The `smartmontools` package and `smartd.conf`. |
| Privacy defaults | Desktops | Reporting stays off unless the user chooses it. | The distribution's reporting packages. |
| Browser policies | Desktops | Private browsing settings are applied the same way on every machine. | Firefox `policies.json`. |
| Screen lock | Desktops | An unattended machine locks itself. | dconf settings per desktop environment. |

[Return to navigation](#navigation)

<a id="rules-for-combining-authors"></a>
## Rules for combining authors

### One role owns each setting

Two roles that write the same file undo each other's work on every run. Decide which role owns sysctl, umask, limits, PAM and SSH settings, and turn the other roles off for those settings. On servers, `devsec.hardening` owns them. On desktops, Robert's `sysctl` and `umask` own them.

### One firewall manager per host

Servers use Foomuuri and desktops use ufw through the `firewall` role, chosen by inventory group.

### Pin every role

Every role, whatever its author, is pinned in `requirements.yml` and updated deliberately after testing in dev. Collections such as `devsec.hardening` and `debops.debops` are pinned as collections.

### Prefer the narrower role

When two authors cover the same need, prefer the role that does one thing. It is easier to read, test and replace.

[Return to navigation](#navigation)

<a id="open-questions"></a>
## Open questions

| Question | Options or recommendation |
|---|---|
| Adopt `devsec.hardening` on servers, or stay with Robert's `sysctl`, `umask` and `openssh`? | Recommended: `devsec.hardening`. Hardening is its whole purpose, and it is tested on Debian 13. |
| DebOps roles need some DebOps helper roles. Is that acceptable for `apparmor`, `etckeeper`, `journald` and `nullmailer`? | Test each standalone in dev. If a role pulls in too much, write a small role instead and record it as a gap. |
| DebOps is licensed GPL 3.0. Does that suit uc-gradus? | Using a role does not change uc-gradus's own licence. Copying its code into uc-gradus roles would. Owner decision. |
| Use `DEBIAN13-CIS` as a regular audit? | Recommended: yes, in audit mode on a test server first, to measure the baseline against a published benchmark. |

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-lockdown"></a>
Ansible Lockdown. (2026). *DEBIAN13-CIS* (Version 1.1.1) [Computer software]. GitHub. https://github.com/ansible-lockdown/DEBIAN13-CIS

[Return to citation](#cite-lockdown)

<a id="ref-debops"></a>
DebOps. (2026). *DebOps* (Version 3.4.1) [Computer software]. GitHub. https://github.com/debops/debops

[Return to citation](#cite-debops)

<a id="ref-debopsfaq"></a>
DebOps. (n.d.). *Frequently asked questions*. Retrieved November 29, 2026, from https://docs.debops.org/en/latest/introduction/faq.html

[Return to citation](#cite-debopsfaq)

<a id="ref-devsec"></a>
DevSec Hardening Framework. (2026). *ansible-collection-hardening* (Version 11.0.0) [Computer software]. GitHub. https://github.com/dev-sec/ansible-collection-hardening

[Return to citation](#cite-devsec)

<a id="ref-geerling"></a>
Geerling, J. (2026). *ansible-role-security* (Version 3.1.0) and *ansible-role-ntp* (Version 4.0.1) [Computer software]. GitHub. https://github.com/geerlingguy

[Return to citation](#cite-geerling)

<a id="ref-konstruktoid"></a>
konstruktoid. (2026). *ansible-role-hardening* (Version 4.7.0) [Computer software]. GitHub. https://github.com/konstruktoid/ansible-role-hardening

[Return to citation](#cite-konstruktoid)

<a id="ref-clammy"></a>
lanefu. (2025). *ansible-collection-clammy* [Computer software]. GitHub. https://github.com/lanefu/ansible-collection-clammy

[Return to citation](#cite-clammy)

<a id="ref-pyratlabs"></a>
PyratLabs. (n.d.). *PyratLabs* [GitHub organization]. Retrieved November 29, 2026, from https://github.com/PyratLabs

[Return to citation](#cite-pyratlabs)

<a id="ref-restic"></a>
Roles Ansible. (2026). *ansible_role_restic* (Version 0.9.4) [Computer software]. GitHub. https://github.com/roles-ansible/ansible_role_restic

[Return to citation](#cite-restic)

<a id="ref-cache"></a>
Universal Cake. (2026, November 29). *Robert de Bock Ansible roles, local cache* (Version 0.1.1) [Internal reference]. [Original](robertdebock-ansible-roles-cache-v0.1.1.md).

[Return to citation](#cite-cache)

<a id="ref-wireguard"></a>
Wimmer, R. (2026). *ansible-role-wireguard* (Version 19.2.0) [Computer software]. GitHub. https://github.com/githubixx/ansible-role-wireguard

[Return to citation](#cite-wireguard)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.0 (2026-11-29):** First version. Server and desktop baselines with every need listed, gaps marked as roles to create, and roles from DevSec, DebOps, Ansible Lockdown, konstruktoid, Jeff Geerling, PyratLabs, Roles Ansible and githubixx where they cover a gap or do the job better.

[Return to navigation](#navigation)
