---
dcterms:title: "Linux Mint 22.3: What We Have Confirmed"
dcterms:identifier: linuxmint-22-3-wisdom
dcterms:version: "0.1.0"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Linux Mint 22.3: What We Have Confirmed

What is known about Linux Mint 22.3 as a node for uc-controller, and how sure we are of each point. It separates what a source confirms from what was only reasoned out, so that nothing reasoned is mistaken for tested. Each point ends with what it means for the pipeline.

<a id="navigation"></a>
## Navigation

- [How to read this](#how-to-read-this)
- [The release](#the-release)
- [How Ansible sees it](#how-ansible-sees-it)
- [Access](#access)
- [Firewall](#firewall)
- [Time sync](#time-sync)
- [Rollback with Timeshift](#rollback-with-timeshift)
- [Compliance](#compliance)
- [Checks to run on the node](#checks-to-run-on-the-node)
- [Not yet known](#not-yet-known)
- [References](#references)

<a id="how-to-read-this"></a>
## How to read this

| Status | Meaning |
|---|---|
| Confirmed | Checked against the cited source on 2026-11-30 |
| Operator | Seen by the operator on our Mint node |
| Inferred | Follows from confirmed points, but not yet seen on a node |
| Believed | Widely held, but not checked against a source here |

[Return to navigation](#navigation)

<a id="the-release"></a>
## The release

| Point | Status |
|---|---|
| Linux Mint 22.3, "Zena", is built on Ubuntu 24.04.3 LTS, and is the last release in the 22 series <a id="cite-omg"></a>([OMG! Ubuntu, 2026](#ref-omg)). | Confirmed |
| It ships the 6.14 HWE kernel from Ubuntu and receives security updates until 2029 <a id="cite-heise"></a>([heise online, 2026](#ref-heise)). | Confirmed |
| Firefox and Thunderbird come as deb packages, and snaps are not installable unless support is turned on by hand <a id="cite-omg-2"></a>([OMG! Ubuntu, 2026](#ref-omg)). | Confirmed |
| LibreOffice is installed by default. | Believed |

What it means: Ubuntu 24.04 ("noble") package names and versions apply to Mint 22.3, so a role tested on Ubuntu 24.04 is the closest match. Because Firefox is a deb package, browser policies go to the system-wide policy location, not into a snap.

[Return to navigation](#navigation)

<a id="how-ansible-sees-it"></a>
## How Ansible sees it

| Point | Status |
|---|---|
| Ansible reports the distribution as `Linux Mint`, read from `/etc/os-release` <a id="cite-ansible-mint"></a>([Ansible community, 2019](#ref-ansible-mint)). | Confirmed |
| Ansible puts Linux Mint in the `Debian` OS family, with Debian and Ubuntu <a id="cite-oneuptime"></a>([OneUptime, 2026](#ref-oneuptime)). | Confirmed, secondary source |
| The major version Ansible reports is `22`, Mint's own number, not Ubuntu's `24`. | Inferred |
| None of Robert de Bock's roles lists Linux Mint as a tested platform <a id="cite-cache"></a>([Universal Cake, 2026a](#ref-cache)). | Confirmed |

What it means: a role that chooses by OS family treats Mint like Ubuntu. A role that chooses by distribution name or by Ubuntu version number does not recognise Mint, and falls back to its defaults. That fallback is what happens with Robert's `ntp` role (see [Time sync](#time-sync)).

[Return to navigation](#navigation)

<a id="access"></a>
## Access

| Point | Status |
|---|---|
| Mint does not install an SSH server by default <a id="cite-mint-ssh"></a>([Linux Mint Community, n.d.](#ref-mint-ssh)). | Confirmed |
| The root account is disabled, and administration is done through `sudo` from the first user <a id="cite-lacroix"></a>([LaCroix, 2014](#ref-lacroix)). | Confirmed, older source |
| uc-node prepared our node for SSH access and handled the locked root account, and uc-controller confirmed the connection. | Operator |

What it means: a Mint node needs `openssh-server` and a path that does not depend on logging in as root before it can meet the raw node contract. uc-node handles both.

[Return to navigation](#navigation)

<a id="firewall"></a>
## Firewall

| Point | Status |
|---|---|
| Mint ships ufw, installed but turned off, along with the GUFW graphical front end <a id="cite-cloudhouse"></a>([Cloud House Technologies, 2026](#ref-cloudhouse)). | Confirmed |
| Onboard installed Foomuuri on our node. | Operator |
| ufw and GUFW are probably still installed next to Foomuuri, so an administrator could switch ufw on from GUFW and add a second set of rules. | Inferred |

What it means: while Foomuuri owns the firewall on a Mint node, decide what happens to ufw and GUFW. Removing them, or at least checking that ufw stays inactive, keeps one firewall manager per host.

[Return to navigation](#navigation)

<a id="time-sync"></a>
## Time sync

| Point | Status |
|---|---|
| Ubuntu used `systemd-timesyncd` for time sync by default until 25.10, when chrony replaced it <a id="cite-ubuntu-time"></a>([Canonical, n.d.](#ref-ubuntu-time)). Mint 22.3, built on 24.04, therefore starts with `systemd-timesyncd`. | Confirmed for Ubuntu, inferred for Mint |
| Robert's `ntp` role removes `systemd-timesyncd` first on the Debian family, installs the `ntp` package by default, and only chooses `ntpsec` on Debian 13 <a id="cite-ntp-role"></a>([de Bock, n.d.](#ref-ntp-role)). | Confirmed |
| In Ubuntu 24.04, `ntp` is an empty transitional package that installs NTPsec <a id="cite-launchpad"></a>([Launchpad, n.d.](#ref-launchpad)). | Confirmed |
| On Mint 22.3, the role therefore replaces `systemd-timesyncd` with NTPsec, and writes its configuration where the classic `ntp` daemon expects it, not where NTPsec reads it. The role's settings, such as a chosen time server, may have no effect. | Inferred |

What it means: on Mint, the `ntp` role swaps a working service for one it may not configure. The simplest course is to skip `robertdebock.ntp` for Mint and keep `systemd-timesyncd`, which is also what the CIS benchmark expects (see [Compliance](#compliance)). Onboard has already run on our node, so check what it left behind before changing anything.

[Return to navigation](#navigation)

<a id="rollback-with-timeshift"></a>
## Rollback with Timeshift

| Point | Status |
|---|---|
| Timeshift is installed by default in Linux Mint <a id="cite-itsfoss"></a>([It's FOSS, n.d.](#ref-itsfoss)). | Confirmed |
| Timeshift protects system files and settings only, leaving out user files such as documents and pictures <a id="cite-timeshift"></a>([Linux Mint, n.d.](#ref-timeshift)). | Confirmed |
| Snapshots are saved on the system partition by default, under `/timeshift` <a id="cite-timeshift-2"></a>([Linux Mint, n.d.](#ref-timeshift)). | Confirmed |
| `sudo timeshift --create --comments "<label>"` takes a snapshot from the command line. | Believed |

What it means: Timeshift suits rolling a node back between stages, but it is not a backup and does not count towards the protect layer. Snapshots fill the system partition, so watch its free space. A restore does not roll back the controller's inventory, so demote the node there too.

[Return to navigation](#navigation)

<a id="compliance"></a>
## Compliance

| Point | Status |
|---|---|
| CIS has a Linux Mint 22 Benchmark, version 1.0.0, with a Level 1 Workstation profile. Its checks include that `systemd-timesyncd` is enabled and running, or masked if another time service is in use <a id="cite-cis-time"></a>([Tenable, n.d.-a](#ref-cis-time)). | Confirmed |
| The same profile checks that GUFW is installed <a id="cite-cis-gufw"></a>([Tenable, n.d.-b](#ref-cis-gufw)) and that the ufw service is enabled <a id="cite-cis-ufw"></a>([Tenable, n.d.-c](#ref-cis-ufw)). | Confirmed |

What it means: the benchmark is a ready-made audit for Mint desktops, in line with the goal of following CIS where possible. Keeping `systemd-timesyncd` agrees with it. Using Foomuuri on a Mint desktop departs from its firewall checks, so record that in the exceptions register if the benchmark is adopted.

[Return to navigation](#navigation)

<a id="checks-to-run-on-the-node"></a>
## Checks to run on the node

All read only. They settle the inferred points above.

```sh
cat /etc/os-release                               # NAME, VERSION_ID, UBUNTU_CODENAME
timedatectl                                       # System clock synchronized: yes
systemctl is-active systemd-timesyncd ntpsec ntp  # which service keeps time
ls -l /etc/ntp.conf /etc/ntpsec/ntp.conf          # where the ntp role wrote its settings
sudo ufw status                                   # want: inactive, while Foomuuri owns the firewall
dpkg -l ufw gufw foomuuri | grep ^ii              # which firewall packages are installed
timeshift --help | grep -e --create               # the command-line snapshot option
df -h /                                           # room for Timeshift snapshots
```

From the controller, `ansible <node> -m ansible.builtin.setup -a 'filter=ansible_distribution*,ansible_os_family'` shows the facts roles choose by.

[Return to navigation](#navigation)

<a id="not-yet-known"></a>
## Not yet known

| Question | How to settle it |
|---|---|
| Is the clock on our node synchronized after onboard, and by which service? | The time sync checks above |
| Does `steelcj.foomuuri` remove or disable ufw? | Read the role, and check `ufw status` on the node |
| Does `robertdebock.earlyoom` work on Mint? | The family layer run. Its role lists every Ubuntu release, so it is likely. |
| Where does Mint's deb Firefox read enterprise policies? | Check before writing `uc_browser_policies` |
| Is LibreOffice installed by default? | `dpkg -l libreoffice-core` on the node |

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-ansible-mint"></a>
Ansible community. (2019). *Distribution: Add support for Linux Mint 18.3 (#52224)* [Source code commit]. Mirror of community.general. Retrieved November 30, 2026, from https://git.lsit.ucsb.edu/ansible-collections/community.general/commit/fad6443e581f02c9577d13e16bd78c61df8590b0

[Return to citation](#cite-ansible-mint)

<a id="ref-ubuntu-time"></a>
Canonical. (n.d.). *Synchronize time using timedatectl and timesyncd*. Ubuntu Server documentation. Retrieved November 30, 2026, from https://documentation.ubuntu.com/server/how-to/networking/timedatectl-and-timesyncd

[Return to citation](#cite-ubuntu-time)

<a id="ref-cloudhouse"></a>
Cloud House Technologies. (2026, June 21). *How to enable and configure UFW firewall on Linux Mint (2026 guide)*. Retrieved November 30, 2026, from https://cloudhousetechnologies.com/blog/linux-mint-ufw-firewall-setup-guide-2026

[Return to citation](#cite-cloudhouse)

<a id="ref-ntp-role"></a>
de Bock, R. (n.d.). *ansible-role-ntp: vars/main.yml* [Computer software]. GitHub. Retrieved November 30, 2026, from https://raw.githubusercontent.com/robertdebock/ansible-role-ntp/master/vars/main.yml

[Return to citation](#cite-ntp-role)

<a id="ref-heise"></a>
heise online. (2026). *Linux Mint: Version 22.3 "Zena" with a long support period*. Retrieved November 30, 2026, from https://heise.de/-11146072

[Return to citation](#cite-heise)

<a id="ref-itsfoss"></a>
It's FOSS. (n.d.). *Backup and restore Linux system settings with Timeshift*. Retrieved November 30, 2026, from https://itsfoss.com/backup-restore-linux-timeshift

[Return to citation](#cite-itsfoss)

<a id="ref-lacroix"></a>
LaCroix, J. (2014). *Linux Mint essentials*. Packt Publishing. https://www.oreilly.com/library/view/linux-mint-essentials/9781782168157/

[Return to citation](#cite-lacroix)

<a id="ref-launchpad"></a>
Launchpad. (n.d.). *ntp binary package in Ubuntu Noble amd64*. Retrieved November 30, 2026, from https://blueprints.launchpad.net/ubuntu/noble/amd64/ntp

[Return to citation](#cite-launchpad)

<a id="ref-timeshift"></a>
Linux Mint. (n.d.). *Timeshift* [Computer software]. GitHub. Retrieved November 30, 2026, from https://github.com/linuxmint/timeshift

[Return to citation](#cite-timeshift)

[Return to citation](#cite-timeshift-2)

<a id="ref-mint-ssh"></a>
Linux Mint Community. (n.d.). *How to enable SSH in Linux Mint and discover online systems*. Retrieved November 30, 2026, from https://community.linuxmint.com/tutorial/view/2370

[Return to citation](#cite-mint-ssh)

<a id="ref-omg"></a>
OMG! Ubuntu. (2026). *Linux Mint 22.3 released*. Retrieved November 30, 2026, from https://www.omgubuntu.co.uk/2026/01/linux-mint-22-3-released

[Return to citation](#cite-omg)

[Return to citation](#cite-omg-2)

<a id="ref-oneuptime"></a>
OneUptime. (2026, February 21). *How to use Ansible when with ansible_os_family*. Retrieved November 30, 2026, from https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-when-with-ansible-os-family/view

[Return to citation](#cite-oneuptime)

<a id="ref-cis-time"></a>
Tenable. (n.d.-a). *2.3.2.2 Ensure systemd-timesyncd is enabled and running* [CIS Linux Mint 22 v1.0.0 L1 Workstation audit]. Retrieved November 30, 2026, from https://www.tenable.com/audits/items/CIS_Linux_Mint_22_v1.0.0_L1_Workstation.audit:baf9fa12ae6fa846c0f32ffe517a5102

[Return to citation](#cite-cis-time)

<a id="ref-cis-gufw"></a>
Tenable. (n.d.-b). *4.1.1 Ensure gufw package is installed* [CIS Linux Mint 22 v1.0.0 L1 Workstation audit]. Retrieved November 30, 2026, from https://www.tenable.com/audits/items/CIS_Linux_Mint_22_v1.0.0_L1_Workstation.audit:417a4be8eb71a75932de49485deb2d9f

[Return to citation](#cite-cis-gufw)

<a id="ref-cis-ufw"></a>
Tenable. (n.d.-c). *4.1.2 Ensure ufw service is enabled* [CIS Linux Mint 22 v1.0.0 L1 Workstation audit]. Retrieved November 30, 2026, from https://www.tenable.com/audits/items/CIS_Linux_Mint_22_v1.0.0_L1_Workstation.audit:839a94b77f7b8b83eca1d9e7dab82419

[Return to citation](#cite-cis-ufw)

<a id="ref-cache"></a>
Universal Cake. (2026a, November 29). *Robert de Bock Ansible roles, local cache* (Version 0.1.1) [Internal reference]. [Original](robertdebock-ansible-roles-cache-v0.1.1.md).

[Return to citation](#cite-cache)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.0 (2026-11-30):** First version. The release, Ansible facts, access, firewall, time sync, Timeshift and the CIS Linux Mint 22 benchmark, each marked confirmed, operator, inferred or believed, with read-only checks for the node and the open questions.

[Return to navigation](#navigation)
