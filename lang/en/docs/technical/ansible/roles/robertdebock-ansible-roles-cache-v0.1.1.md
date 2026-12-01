---
name: robertdebock-ansible-roles-cache
org: universal-cake
lang: en
type: reference
version: 0.1.1
date: 2026-11-29
---

# Robert de Bock Ansible Roles, Local Cache

Version: 0.1.1
Status: Draft

A local list of every Ansible role created and maintained by Robert de Bock, in a single table, so a role can be looked up without going to the web. Consult it before a new role, playbook or task is written for uc-gradus. Find a candidate here, then read its repository before deciding, because the repository is the authority on what a role can do.

## How this cache was made

| Item | Value |
|---|---|
| Role list | The roles table at https://robertdebock.nl/ansible.html, read on 2026-11-29 (172 entries), plus the 175 roles in `github.com/robertdebock/ansible-collection-roles` version 1.8.3 |
| Roles listed | 178: 177 roles and the `skeleton` template |
| Descriptions and platforms | Read from each role's own repository (`meta/main.yml`, default branch) on 2026-11-29, not from the collection |
| Latest tag | The highest version tag in each repository on 2026-11-29 |
| Last commit | The date of the newest commit on each repository's default branch on 2026-11-29 |
| Collection status | Still at version 1.8.3, last commit 2025-08-29. The individual repositories are much newer, so the collection is not a reliable picture of the roles any more. |
| Not covered | Roles that are neither on the robertdebock.nl list nor in the collection |

## Ansible requirements

| Item | Value | Source |
|---|---|---|
| Tested with | `ansible-core` 2.22 | robertdebock.nl |
| Minimum | `ansible-core` 2.20 (`min_ansible_version` in 171 roles) | robertdebock.nl and role metadata |
| Python on the control machine | 3.13 for `ansible-core` 2.22 | robertdebock.nl |
| Effect for uc-gradus | Debian 13 ships Python 3.13 and can be the control machine as is. A control machine on Linux Mint 22 (Ubuntu 24.04 base, Python 3.12) needs a separate Python 3.13 environment for Ansible, or role versions old enough for an older `ansible-core`. | This cache |

## Naming

| Thing | Pattern | Example |
|---|---|---|
| Repository | `github.com/robertdebock/ansible-role-<name>` | `github.com/robertdebock/ansible-role-firewall` |
| Role name for `ansible-galaxy` | `robertdebock.<name>` | `robertdebock.firewall` |
| Role name inside the collection | `robertdebock.roles.<name>` | `robertdebock.roles.firewall` |

## Roles by need

A starting point for the needs uc-gradus has met so far. Every name is in the full table below.

| Need | Candidate roles |
|---|---|
| Make a raw node manageable | `bootstrap`, `core_dependencies`, `python_pip` |
| Users, groups, keys and sudo | `users` |
| SSH server | `openssh` |
| Firewall | Servers: Foomuuri, no role exists. Desktops, later: `firewall` (ufw) |
| Repeated failed logins | `fail2ban` |
| Updates and reboots | `update`, `upgrade`, `auto_update`, `reboot` |
| Services starting on install | `apt_autostart` |
| Umask and limits | `umask`, `ulimit` |
| Kernel and system settings | `sysctl`, `kernel`, `modprobe`, `grub` |
| Files and mounts | `mount`, `mount_options`, `filesystem`, `storage`, `unowned_files`, `luks`, `lvm`, `swap` |
| Audit, integrity and benchmarks | `auditd`, `aide`, `cis`, `fips` |
| Time, name and locale | `ntp`, `hostname`, `locale`, `dns` |
| Logs | `rsyslog`, `logrotate`, `logwatch` |
| Health checks and history | `diskspace`, `sysstat`, `earlyoom`, `maintenance` |
| Secrets | `openbao_server`, `openbao_agent` (preferred), `vault` and its related roles |
| Scheduled jobs | `cron`, `at` |
| Certificates | `ca_certificates`, `ca`, `certbot`, `openssl` |
| Web servers | `httpd`, `nginx`, `haproxy` |
| Containers | `docker`, `docker_ce`, `docker_compose`, `podman` (no longer Debian) |
| Desktop environments | `gnome`, `mate`, `xrdp`, `tigervnc` |
| Developer tools | `git`, `buildtools`, `code`, `npm`, `java`, `cargo`, `molecule`, `vagrant`, `terraform` |
| Backup and restore | `backup`, `restore` |
| Services and software in general | `service`, `software`, `systemd`, `apt_repository`, `alternatives`, `environment` |
| Writing a new role | `skeleton` |

## Needs with no role

These names were checked on 2026-11-29 and no repository exists for them: `caddy`, `incus`, `nftables`, `foomuuri`, `wireguard`, `sshguard`, `cinnamon`, `apparmor`, `sudo`, `timezone`, `unattended_upgrades`, `pam`, `motd`, `limits`, `chrony`. Some are met by a role with another name: `sudo` by `users`, `timezone` by `ntp`, `unattended_upgrades` by `auto_update`, `sshguard` by `fail2ban`, and possibly `limits` by `ulimit`.

## Changes since 0.1.0

| Change | Roles |
|---|---|
| New roles, not in the collection | `openbao_agent`, `openbao_server` |
| New template, not a role | `skeleton` |
| Not on the robertdebock.nl list, and still at `ansible-core` 2.12 while other roles moved to 2.20. The repositories are still updated, so treat them as possibly retired, not gone. | `cis`, `cisco_anyconnect`, `cve_2024_3094`, `owncloud`, `tfe`, `vault_snapshot` |
| Debian support dropped | `podman`, now EL 9 and Fedora only |
| Debian support added | `apt_repository` |
| Description changed | `openbao` |
| Pinned uc-gradus roles behind the latest tag | `bootstrap` pinned 7.1.7, latest 7.3.1. `users` pinned 6.1.8, latest 6.2.1. |

## All roles

How to read the columns:

- **Debian** and **Ubuntu** come from the role's `meta/main.yml`. "All" means every release, a number means only those releases (Debian 12 is bookworm, 13 is trixie), and "No" means the platform is not in the role's test list. Ubuntu matters for Linux Mint, which uses Ubuntu 24.04 as its base for Mint 22.
- **Latest tag** is the version to pin in `requirements.yml` after testing.
- **Suggested baseline** is a draft suggestion from 2026-11-29 and has not been decided by the owner. "Every system" covers security, "Privacy and integrity" covers hardening and data protection, and "Maintenance" covers long-term health.

| Role | Description | Debian | Ubuntu | Latest tag | Last commit | Suggested baseline | Notes | Repository |
|---|---|---|---|---|---|---|---|---|
| `aide` | Install and configure aide on your system. | All | 22.04, 24.04 | 2.2.0 | 2026-11-20 | Privacy and integrity |  | https://github.com/robertdebock/ansible-role-aide |
| `alternatives` | Set alternatives | All | 22.04, 24.04 | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-alternatives |
| `apt_autostart` | Enable or disable automatic starting of services upon installation of packages. | All | 22.04, 24.04 | 3.1.0 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-apt_autostart |
| `apt_repository` | Manage apt repositor(y\|ies). | All | 22.04, 24.04 | 2.1.0 | 2026-11-20 |  | Debian added since the 1.8.3 snapshot. | https://github.com/robertdebock/ansible-role-apt_repository |
| `artifactory` | Install and configure artifactory on your system. | No | No | 5.4.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-artifactory |
| `at` | Install and configure at on your system. | All | 22.04, 24.04 | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-at |
| `auditd` | Install and configure auditd on your system. | All | 22.04, 24.04 | 3.3.1 | 2026-11-20 | Privacy and integrity |  | https://github.com/robertdebock/ansible-role-auditd |
| `auto_update` | Install and configure automatic package updates on your system. | All | 22.04, 24.04 | 3.2.0 | 2026-11-20 | Every system | Uses unattended-upgrades on Debian and Ubuntu. | https://github.com/robertdebock/ansible-role-auto_update |
| `autofs` | Install and configure autofs on your system. | All | 22.04, 24.04 | 2.2.1 | 2026-11-21 |  |  | https://github.com/robertdebock/ansible-role-autofs |
| `awx_configuration` | Configure AWX. | All | 22.04, 24.04 | 1.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-awx_configuration |
| `azure_cli` | Install and configure azure_cli on your system. | 12, 13 | No | 4.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-azure_cli |
| `backup` | The purpose of this role is to make backups of your system. | All | All | 3.2.0 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-backup |
| `bareos_console` | Install and configure [Bareos](https://www.bareos.com/) Console (bconsole) on your system. | All | 22.04 | 4.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-bareos_console |
| `bareos_dir` | Install and configure [Bareos](https://www.bareos.com/) Director. | All | 22.04 | 71.5.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-bareos_dir |
| `bareos_fd` | Install and configure [Bareos](https://www.bareos.com/) File Daemon. | All | 22.04 | 4.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-bareos_fd |
| `bareos_repository` | Setup the [Bareos](https://www.bareos.com/) repositories. | All | 22.04 | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-bareos_repository |
| `bareos_sd` | Install and configure [Bareos](https://www.bareos.com/) Storage Daemon. | All | 22.04 | 3.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-bareos_sd |
| `bareos_webui` | Install and configure [Bareos](https://www.bareos.com/) WebUI on your system. | All | 22.04 | 2.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-bareos_webui |
| `bootstrap` | Prepare your system to be managed by Ansible. | All | All | 7.3.1 | 2026-11-21 | Every system |  | https://github.com/robertdebock/ansible-role-bootstrap |
| `buildtools` | Install buildtools on your system. | All | All | 24.15.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-buildtools |
| `ca` | Install and configure a certificate authority on your system. | All | 22.04, 24.04 | 5.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-ca |
| `ca_certificates` | Install common CA certificates on your system. | All | All | 2.2.0 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-ca_certificates |
| `cargo` | Install cargo on your system. | All | All | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-cargo |
| `certbot` | Install and configure certbot on your system. | All | 22.04, 24.04 | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-certbot |
| `cis` | Apply and/or check recommendations from the CIS benchmarks. | No | No | none | 2026-11-16 |  | EL only. Not on the robertdebock.nl list, and still requires ansible-core 2.12 where other roles require 2.20. Treat as possibly retired. | https://github.com/robertdebock/ansible-role-cis |
| `cisco_anyconnect` | Install and configure Cisco AnyConnect Secure Mobility Client. | All | All | 1.1.2 | 2026-11-17 |  | Not on the robertdebock.nl list, and still requires ansible-core 2.12 where other roles require 2.20. Treat as possibly retired. | https://github.com/robertdebock/ansible-role-cisco_anyconnect |
| `clamav` | Install and configure clamav on your system. | All | All | 3.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-clamav |
| `cntlm` | Install and configure cntlm on your system. | All | All | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-cntlm |
| `code` | Install visual studio code on your system. | All | All | 1.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-code |
| `collabora_online` | Install and configure Collabora Online CODE on your system. | No | No | 2.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-collabora_online |
| `collectd` | Install and configure collectd on your system. | All | No | 3.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-collectd |
| `common` | The purpose of this role is to configure common things on your system. | All | All | 4.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-common |
| `consul` | Install and configure consul on your system. | All | 22.04, 24.04 | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-consul |
| `container_docs` | Change package manager configuration to install docs and manpages. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-container_docs |
| `core_dependencies` | Install dependecies to support the Ansible core modules. | All | All | 2.3.0 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-core_dependencies |
| `cron` | Install cron and scedule jobs on your system. | All | All | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-cron |
| `cve_2024_3094` | Check xz vulnerability (cve_2024_3094) on your system. | All | All | 1.2.3 | 2026-11-17 |  | Not on the robertdebock.nl list, and still requires ansible-core 2.12 where other roles require 2.20. Treat as possibly retired. | https://github.com/robertdebock/ansible-role-cve_2024_3094 |
| `debug` | Show variable per host. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-debug |
| `dhcpd` | Install and configure dhcpd on your system. | All | All | 4.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-dhcpd |
| `digitalocean_agent` | Install digitalocean agent on your system. | All | All | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-digitalocean_agent |
| `diskspace` | Check diskspace (or inodes) available, fail if too low. | All | All | 1.1.0 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-diskspace |
| `dns` | Install and configure dns on your system. | All | All | 4.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-dns |
| `dnsmasq` | Install and configure dnsmasq on your system. | All | All | 2.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-dnsmasq |
| `docker` | Install and configure Docker (non-CE) on your system. | All | All | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-docker |
| `docker_ce` | Install and configure Docker CE on your system. | All | 22.04 | 3.5.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-docker_ce |
| `docker_compose` | Install docker_compose. | All | All | 2.4.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-docker_compose |
| `dovecot` | Install and configure dovecot on your system. | All | All | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-dovecot |
| `dryrun` | Try a few things with Ansible. | All | All | 1.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-dryrun |
| `dsvpn` | Install and configure DSVPN on your system. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-dsvpn |
| `earlyoom` | Install and configure Early Out Of Memory Killer on your system. | All | All | 2.2.0 | 2026-11-20 | Maintenance | Most useful on older or low-memory machines. | https://github.com/robertdebock/ansible-role-earlyoom |
| `eclipse` | Install eclipse and plugins on your system. | All | All | 2.5.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-eclipse |
| `enpass` | Install the Enpass password manager on your system. | All | All | 1.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-enpass |
| `environment` | Set system-wide variables. | All | All | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-environment |
| `epel` | Install epel on your system. | No | No | 4.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-epel |
| `facts` | Place custom facts for Ansible on a system. | All | All | 2.2.0 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-facts |
| `fail2ban` | Install and configure fail2ban on your system. | All | All | 5.1.0 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-fail2ban |
| `filesystem` | Make filesystems. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-filesystem |
| `fips` | Install and configure fips on your system. | No | No | 1.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-fips |
| `firewall` | Manage firewall ports on all (known) Linux operating systems. | All | All | 5.3.1 | 2026-11-20 | Desktops, later | Uses ufw on Debian and Ubuntu and removes firewalld. Not used on servers, which use Foomuuri. | https://github.com/robertdebock/ansible-role-firewall |
| `forensics` | Install and configure forensics on your system. | All | All | 2.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-forensics |
| `functions` | Try all kinds of functions. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-functions |
| `git` | Install and configure git on your system. | All | All | 4.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-git |
| `gitea` | Install gitea on your system. | All | All | 2.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-gitea |
| `gitlab` | Install and configure GitLab on your system. | No | No | 1.15.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-gitlab |
| `gitlab_runner` | Install and configure gitlab-runner on your system. | No | No | 6.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-gitlab_runner |
| `glusterfs` | Install and configure glusterfs on your system. | All | All | 3.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-glusterfs |
| `gnome` | Install Gnome on your system. | All | No | 2.4.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-gnome |
| `grub` | Configure grub on your system. | All | All | 2.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-grub |
| `haproxy` | Install and configure haproxy on your system. | All | 22.04, 24.04 | 4.11.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-haproxy |
| `harbor` | Install and configure harbor on your system. | All | All | 1.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-harbor |
| `hashicorp` | Install HashiCorp products using packages. | All | 22.04, 24.04 | 3.6.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-hashicorp |
| `haveged` | Install and configure haveged on your system. | All | No | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-haveged |
| `hostname` | Install dependencies and configure the hostname on your system. | All | All | 3.3.0 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-hostname |
| `httpd` | Install and configure httpd on your system. | All | 22.04, 24.04 | 7.8.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-httpd |
| `investigate` | Install and configure investigation tools on your system. | All | All | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-investigate |
| `java` | Install and configure java on your system. | All | All | 5.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-java |
| `jenkins` | Install and configure jenkins on your system. | 13 | All | 4.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-jenkins |
| `jitsi` | Install and configure jitsi on your system. | All | No | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-jitsi |
| `keepalived` | Install and configure keepalived | All | All | 2.5.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-keepalived |
| `kernel` | Build and install a kernel | No | All | 2.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-kernel |
| `locale` | Configure locale on your system. | All | All | 3.4.1 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-locale |
| `logrotate` | Install and configure logrotate on your system. | All | All | 2.12.0 | 2026-11-20 | Privacy and integrity |  | https://github.com/robertdebock/ansible-role-logrotate |
| `logwatch` | Install and configure logwatch on your system. | All | All | 2.2.0 | 2026-11-20 | Maintenance | Needs a way to send mail, for example `postfix`. | https://github.com/robertdebock/ansible-role-logwatch |
| `luks` | Create encrypted devices using luks and open them at boot. | All | All | 3.1.0 | 2026-11-20 | Privacy and integrity | For data volumes. Encrypt the root disk at install time instead. | https://github.com/robertdebock/ansible-role-luks |
| `lvm` | Configure Logical Volumes Management (lvm), group and volumes. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-lvm |
| `maintenance` | Maintain your system by cleaning up. | All | All | 2.2.0 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-maintenance |
| `mate` | Install MATE on your system. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-mate |
| `mediawiki` | Install and configure mediawiki on your system. | All | 24.04 | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-mediawiki |
| `memcached` | Install and configure Memcached on your system. | All | All | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-memcached |
| `microsoft_repository_keys` | Trust microsofts gpg keys | All | All | 2.4.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-microsoft_repository_keys |
| `mitogen` | Install and configure mitogen on your system. | All | All | 3.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-mitogen |
| `modprobe` | Load modules. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-modprobe |
| `molecule` | Install Molecule on your system. | No | No | 4.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-molecule |
| `mongodb` | Install and configure mongodb on your system. | 12 | All | 1.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-mongodb |
| `mount` | Configure mounts | All | All | 2.4.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-mount |
| `mount_options` | Install and configure mount_options on your system. | All | All | 1.1.0 | 2026-11-20 | Privacy and integrity |  | https://github.com/robertdebock/ansible-role-mount_options |
| `mysql` | Install and configure mysql on your system. | All | All | 4.5.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-mysql |
| `nextcloud` | Install and configure Nextcloud on your system. | No | 22.04, 24.04 | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-nextcloud |
| `nfsserver` | Setup exports on an nfs server | All | All | 2.5.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-nfsserver |
| `nginx` | Install and configure nginx on your system. | All | All | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-nginx |
| `nomad` | Install and configure Nomad. | All | 22.04, 24.04 | 2.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-nomad |
| `npm` | Install npm on your system. | All | All | 3.4.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-npm |
| `ntp` | Install and configure ntp on your system. | All | 22.04 | 3.3.0 | 2026-11-20 | Every system | Also sets the timezone (`ntp_timezone`, default `Etc/UTC`). Ubuntu support lists 22.04 only, so test it on Mint 22 (24.04 base) before use there. | https://github.com/robertdebock/ansible-role-ntp |
| `obsproject` | Install obsproject on your system. | All | All | 2.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-obsproject |
| `openbao` | Install OpenBao on your system. | All | 22.04, 24.04 | 3.2.0 | 2026-11-20 |  | Description changed to "Install OpenBao". Prefer OpenBao over `vault` for secrets. | https://github.com/robertdebock/ansible-role-openbao |
| `openbao_agent` | Configure OpenBao Agent on your system. | All | 22.04, 24.04 | 1.2.0 | 2026-11-20 |  | New since the 1.8.3 snapshot. | https://github.com/robertdebock/ansible-role-openbao_agent |
| `openbao_server` | Configure OpenBao (server) on your system. | All | 22.04, 24.04 | 1.3.0 | 2026-11-20 |  | New since the 1.8.3 snapshot. Open source fork of HashiCorp Vault. | https://github.com/robertdebock/ansible-role-openbao_server |
| `openssh` | Install and configure openssh on your system. | All | All | 5.1.0 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-openssh |
| `openssl` | Make openssl certificates. | All | 22.04, 24.04 | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-openssl |
| `openvpn` | Install and configure openvpn server or client on your system. | All | No | 4.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-openvpn |
| `oracle_instant_client` | Install oracle_instant_client on your system. | All | 22.04 | 1.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-oracle_instant_client |
| `owncloud` | Install and configure owncloud on your system. | All | 22.04, 24.04 | 4.1.6 | 2026-11-18 |  | Not on the robertdebock.nl list, and still requires ansible-core 2.12 where other roles require 2.20. Treat as possibly retired. | https://github.com/robertdebock/ansible-role-owncloud |
| `php` | Install and configure php on your system. | All | 22.04 | 4.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-php |
| `php_fpm` | The purpose of this role is to install and configure php_fpm on your system. | All | All | 3.4.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-php_fpm |
| `phpmyadmin` | Install and configure phpmyadmin on your system. | All | 22.04, 24.04 | 5.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-phpmyadmin |
| `podman` | Install and configure Podman on your system. | No | No | 1.2.0 | 2026-11-20 |  | Debian and Ubuntu dropped since the 1.8.3 snapshot. Now EL 9 and Fedora only. | https://github.com/robertdebock/ansible-role-podman |
| `postfix` | Install and configure postfix on your system. | All | All | 6.4.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-postfix |
| `postgres` | Install and configure postgres on your system. | All | All | 3.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-postgres |
| `powertop` | Install powertop on your system and optimize at boot. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-powertop |
| `prosody` | Install and configure prosody on your system. | All | All | 1.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-prosody |
| `python_pip` | Install pythons pip on your system. | All | All | 5.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-python_pip |
| `reboot` | The purpose of this role is to reboot your system. | All | All | 3.4.1 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-reboot |
| `redis` | Install and configure redis on your system. | All | All | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-redis |
| `remi` | Install and enable remi yum repositories on your system. | No | No | 3.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-remi |
| `restore` | The purpose of this role is to restore objects to your system. | All | All | 3.2.1 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-restore |
| `revealmd` | Install and configure revealmd on your system. | All | No | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-revealmd |
| `roundcubemail` | Install and configure roundcubemail on your system. | All | 22.04, 24.04 | 4.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-roundcubemail |
| `rsyslog` | Install and configure rsyslog on your system. | All | All | 5.2.1 | 2026-11-21 | Maintenance |  | https://github.com/robertdebock/ansible-role-rsyslog |
| `rundeck` | Install and configure rundeck on your system. | All | All | 5.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-rundeck |
| `scl` | Install SCL on your system. | All | All | 3.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-scl |
| `scripts` | Place scripts on your system. | All | All | 1.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-scripts |
| `selinux` | Install and configure selinux and its required libraries on your system. | All | All | 3.2.0 | 2026-11-20 |  | Not used on Debian, which uses AppArmor. | https://github.com/robertdebock/ansible-role-selinux |
| `service` | Add custom services to your Linux system. | All | All | 3.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-service |
| `skeleton` | Role skeleton (template). | n/a | n/a | 3.1.3 | 2024-07-02 |  | Template for new roles, used with `ansible-galaxy init --role-skeleton`. Not a role. Start uc-gradus roles from it. | https://github.com/robertdebock/ansible-role-skeleton |
| `snmpd` | Install and configure snmpd on your system. | All | All | 2.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-snmpd |
| `software` | Install or uninstall software on your system. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-software |
| `sosreport` | Install, run and collect sosreports from your systems. | No | No | 2.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-sosreport |
| `spamassassin` | Install and configure spamassassin on your system. | All | All | 4.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-spamassassin |
| `squid` | Install and configure squid on your system | All | All | 4.4.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-squid |
| `storage` | Create partitions, volume groups, volumes, filesystems and mounts | All | All | 7.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-storage |
| `subversion` | Install subversion and create repositories on your system. | All | All | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-subversion |
| `swap` | Configure swap files on your system. | All | All | 2.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-swap |
| `sysctl` | Configure sysctl on your system. | All | All | 2.2.0 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-sysctl |
| `sysstat` | Install, start and enable sysstat on your system. | All | All | 3.1.0 | 2026-11-20 | Maintenance |  | https://github.com/robertdebock/ansible-role-sysstat |
| `systemd` | Set default target and configure systemd. | All | All | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-systemd |
| `tailscale` | Install and configure tailscale on your system. | All | All | 1.5.1 | 2026-11-20 |  | Depends on a commercial coordination service. | https://github.com/robertdebock/ansible-role-tailscale |
| `terraform` | Install and configure terraform on your system. | All | All | 4.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-terraform |
| `terraform_agent` | Install and configure Terraform Agent (for TFC or TFE) on your system. | All | All | 1.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-terraform_agent |
| `tfe` | Install and configure tfe on your system. | All | All | 1.6.5 | 2026-11-17 |  | Not on the robertdebock.nl list, and still requires ansible-core 2.12 where other roles require 2.20. Treat as possibly retired. | https://github.com/robertdebock/ansible-role-tfe |
| `tftpd` | Install and configure tftpd on your system. | All | All | 4.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-tftpd |
| `tigervnc` | Install and configure tigervnc on your system. | No | No | 3.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-tigervnc |
| `tomcat` | Install and configure tomcat on your system. | All | All | 7.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-tomcat |
| `tune2fs` | tune ext3 and ext4 filesystems using tune2fs. | All | All | 2.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-tune2fs |
| `types` | Try variables for their type. | All | All | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-types |
| `ulimit` | Configure ulimit on your system. | All | All | 2.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-ulimit |
| `umask` | Install and configure umask on your system. | All | All | 2.2.0 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-umask |
| `unowned_files` | Install and configure unowned_files on your system. | All | All | 2.3.0 | 2026-11-20 | Privacy and integrity |  | https://github.com/robertdebock/ansible-role-unowned_files |
| `update` | Install updates on your system. | All | All | 3.3.1 | 2026-11-20 | Every system |  | https://github.com/robertdebock/ansible-role-update |
| `update_pip_packages` | Find and update pip packages. | All | No | 1.5.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-update_pip_packages |
| `upgrade` | Upgrade a package only if it is installed otherwise do nothing. | All | All | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-upgrade |
| `users` | The purpose of this role is to add users and groups on your system. | All | All | 6.2.1 | 2026-11-20 | Every system | Also sets sudo options per group and manages authorized keys, which covers the missing `sudo` role. | https://github.com/robertdebock/ansible-role-users |
| `vagrant` | Install vagrant on your system. | All | All | 5.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vagrant |
| `vault` | Install Hashicorp Vault, either a package or a binary. | All | 22.04, 24.04 | 6.3.1 | 2026-11-20 |  | HashiCorp Vault. Prefer the OpenBao roles. | https://github.com/robertdebock/ansible-role-vault |
| `vault_agent` | Install and configure HashiCorp Vault Agent on your system. | All | 22.04, 24.04 | 1.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vault_agent |
| `vault_auditdevice` | Install and configure vault_auditdevice on your system. | All | 22.04, 24.04 | 1.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vault_auditdevice |
| `vault_autosnapshot` | Configure vault_autosnapshot on your system. | All | 22.04, 24.04 | 1.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vault_autosnapshot |
| `vault_configuration` | Configure HashiCorp Vault on your system. | All | 22.04, 24.04 | 5.4.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vault_configuration |
| `vault_initialize` | Initialize and unseal HashiCorp Vault. | All | 22.04, 24.04 | 1.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vault_initialize |
| `vault_oracle_plugin` | Installs the vault_plugin-database-oracle on your system. | All | 22.04 | 1.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vault_oracle_plugin |
| `vault_snapshot` | Configure vault_snapshot on Vault. | All | 22.04, 24.04 | 1.0.5 | 2026-11-17 |  | Not on the robertdebock.nl list, and still requires ansible-core 2.12 where other roles require 2.20. Treat as possibly retired. | https://github.com/robertdebock/ansible-role-vault_snapshot |
| `virtualbox` | Install and configure virtualbox on your system. | All | No | 3.1.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-virtualbox |
| `vsftpd` | Install and configure vsftpd on your system. | All | All | 1.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-vsftpd |
| `xrdp` | Install and configure xrdp on your system. | All | All | 2.3.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-xrdp |
| `zabbix_agent` | Install and configure zabbix_agent on your system. | All | No | 4.3.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-zabbix_agent |
| `zabbix_proxy` | Install and configure zabbix-proxy on your system. | All | No | 4.2.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-zabbix_proxy |
| `zabbix_repository` | Install and configure zabbix_repository on your system. | All | No | 5.4.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-zabbix_repository |
| `zabbix_server` | Install and configure zabbix_server on your system. | All | 22.04, 24.04 | 4.2.1 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-zabbix_server |
| `zabbix_web` | Install and configure zabbix_web on your system. | All | 22.04, 24.04 | 5.1.0 | 2026-11-20 |  |  | https://github.com/robertdebock/ansible-role-zabbix_web |

## Changelog

| Version | Status | Notes |
|---------|--------|-------|
| 0.1.1 | Draft | Rebuilt from each role's own repository and the robertdebock.nl list on 2026-11-29. 178 entries in one table, with Ubuntu support, latest tag, last commit, a draft baseline suggestion and notes. Added the Ansible requirements, the firewall decision (Foomuuri on servers, `firewall` with ufw later for desktops), and the changes since 0.1.0. |
| 0.1.0 | Draft | First cache: 175 roles from the roles collection at version 1.8.3, with repository links confirmed on 2026-11-10 |
