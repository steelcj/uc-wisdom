---
dcterms:title: "Role Layers: From a Normalized Node to a Caddy Host and a Developer Workstation"
dcterms:identifier: role-layers-caddy-host-and-dev-workstation
dcterms:version: "0.1.0"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Role Layers: From a Normalized Node to a Caddy Host and a Developer Workstation

How uc-controller applies Ansible roles in layers to take a normalized node to a goal. Two goals are worked through: a static website host running Caddy on Debian 13, and a developer workstation running Linux Mint 22.3 with Incus. This is a guiding design document, adjusted as the work shows what fits. The chart is an overview, and the text below it holds the details.

A layer is a set of roles applied to a node because the node belongs to an inventory group. A goal is therefore not one role but a set of group memberships. This replaces the earlier idea of a single specialize role per node, and builds on the review of the normalize and specialize proposal <a id="cite-review"></a>([Universal Cake, 2026d](#ref-review)).

<a id="navigation"></a>
## Navigation

- [Layer flow](#layer-flow)
- [The layers](#the-layers)
- [Rules for layers](#rules-for-layers)
- [Caddy static site host](#caddy-static-site-host)
- [Developer workstation](#developer-workstation)
- [Mapping to playbooks](#mapping-to-playbooks)
- [Open points](#open-points)
- [References](#references)

<a id="layer-flow"></a>
## Layer flow

The chart reads from top to bottom. The top is a node that has already been onboarded and normalized. Solid lines show the layers each goal passes through. The dotted lines show Incus instances leaving the workstation as new raw nodes and coming back through the pipeline. The chart is written as a Mermaid flowchart <a id="cite-mermaid"></a>([Mermaid, n.d.](#ref-mermaid)).

```mermaid
---
title: "Role Layers: Normalized Node to Caddy Host and Developer Workstation"
config:
  theme: dark
  flowchart:
    curve: basis
    nodeSpacing: 40
    rankSpacing: 45
---
flowchart TB
  norm("Normalized node<br/>hostname, ca_certificates, auto_update,<br/>apt_autostart, time sync, selinux (Red Hat only)")

  subgraph L1["Layer 1: Family baseline (group: servers or desktops)"]
    direction LR
    srv1("Server family<br/>os_hardening, mount_options, auditd, aide,<br/>unowned_files, journald, logrotate,<br/>diskspace, sysstat")
    dsk1("Desktop family<br/>sysctl, earlyoom, powertop,<br/>uc_screen_lock, uc_privacy_defaults,<br/>uc_browser_policies, uc_fwupd, uc_smartmontools")
  end

  subgraph L2["Layer 2: Platform (group: incus_hosts)"]
    dsk2("uc_incus<br/>Btrfs storage pool, bridge network,<br/>default profile, bridge firewall rules")
  end

  subgraph L3["Layer 3: Application (group per goal)"]
    direction LR
    srv3("caddy_static<br/>uc_caddy, uc_static_site,<br/>firewall rules for 80 and 443")
    dsk3("dev_workstations<br/>git, code, buildtools, npm,<br/>python_pip, molecule")
  end

  subgraph L4["Layer 4: Protection (group: backed_up)"]
    direction LR
    srv4("restic for the site and Caddyfile,<br/>uc_restore_test, reboot in a maintenance window")
    dsk4("restic for home directories,<br/>uc_restore_test, no forced reboot")
  end

  caddy(["Caddy static site host<br/>Debian 13"])
  dev(["Developer workstation<br/>Linux Mint 22.3"])

  norm --> srv1
  norm --> dsk1
  srv1 -->|no platform layer| srv3
  dsk1 --> dsk2
  dsk2 --> dsk3
  srv3 --> srv4
  dsk3 --> dsk4
  srv4 --> caddy
  dsk4 --> dev

  newraw(["uc-node: each Incus instance<br/>is a new raw node"])
  dsk2 -.->|creates instances| newraw
  newraw -.->|onboard, then normalize| norm

  classDef normal fill:#25263a,stroke:#6366f1,stroke-width:2px,color:#a5b4fc
  classDef family fill:#1c2b26,stroke:#10b981,stroke-width:2px,color:#6ee7b7
  classDef platform fill:#332a1c,stroke:#f59e0b,stroke-width:2px,color:#fcd34d
  classDef app fill:#352222,stroke:#ef4444,stroke-width:2px,color:#fca5a5
  classDef protect fill:#2a2233,stroke:#a855f7,stroke-width:2px,color:#d8b4fe
  classDef goal fill:#1f2937,stroke:#e5e7eb,stroke-width:2px,color:#f9fafb
  classDef loop fill:#1f1f1f,stroke:#9ca3af,stroke-width:1px,stroke-dasharray:4 3,color:#d1d5db

  class norm normal
  class srv1,dsk1 family
  class dsk2 platform
  class srv3,dsk3 app
  class srv4,dsk4 protect
  class caddy,dev goal
  class newraw loop
```

The `config:` block at the top of the chart needs Mermaid 10.5 or later. For an older renderer, remove it and put `%%{init: {"theme": "dark", "flowchart": {"curve": "basis"}}}%%` on the first line instead.

[Return to navigation](#navigation)

<a id="the-layers"></a>
## The layers

| Layer | Question it answers | Chosen by |
|---|---|---|
| Normalized | What does every node need? | Every admitted node |
| Layer 1: Family baseline | Does a person sit at this machine, or does it run unattended? | The `servers` or `desktops` group |
| Layer 2: Platform | Does this machine host other things? | The `incus_hosts` group, optional |
| Layer 3: Application | What is this machine for? | One group per goal, such as `caddy_static` or `dev_workstations` |
| Layer 4: Protection | What must survive a loss? | The `backed_up` group |

### Normalized

The roles that are safe and useful on every node, server or desktop: `hostname`, `ca_certificates`, `auto_update`, `apt_autostart`, time sync, and `selinux` on the Red Hat family only. Onboard runs before this and sets up the connection contract, with `bootstrap`, `steelcj.umask`, `users`, SSH, `fail2ban` and the firewall for the node's family. The normalized stage carries nothing about what the node is for.

### Family baseline

The server family gets the hardening, audit and log roles from the secure baseline <a id="cite-baseline"></a>([Universal Cake, 2026a](#ref-baseline)), with `devsec.hardening.os_hardening` owning kernel, limits and login settings. The desktop family gets protection that stays out of the user's way: `sysctl` owns the kernel settings, and the screen lock, privacy defaults, browser policies, firmware update and disk health roles are still to be created.

### Platform

Roles that let a machine host other systems. Today that is only `uc_incus`, which is still to be created, with `debops.lxd` as its starting point. A machine that hosts nothing skips this layer.

### Application

The reason the machine exists. Each goal is one inventory group, and a node may belong to more than one.

### Protection

Backups, restore tests and reboots. This layer comes last on purpose: what to back up is only known once the application layer has decided what the machine stores.

[Return to navigation](#navigation)

<a id="rules-for-layers"></a>
## Rules for layers

### Each layer depends only on layers above it

A role may rely on anything an earlier layer set up, and nothing a later layer will set up. A layer can be skipped, as the Caddy host skips the platform layer, without breaking the layers below it.

### One role owns each setting

Two roles that write the same file undo each other on every run <a id="cite-baseline-2"></a>([Universal Cake, 2026a](#ref-baseline)). Ownership is decided per family, so `os_hardening` owns kernel settings on servers and `sysctl` owns them on desktops.

### The firewall is installed once

Onboard installs the firewall for the node's family: Foomuuri on servers through `steelcj.foomuuri`, and ufw on desktops through `robertdebock.firewall`. Later layers only add their own rules, such as the Incus bridge in the platform layer and ports 80 and 443 in the application layer.

### Node creation stays with uc-node

The workstation's platform layer creates Incus instances, but creating nodes is uc-node's job. Each instance is a new raw node that enters the pipeline at the top and is onboarded and normalized like any other. uc-controller does not configure instances through their host.

[Return to navigation](#navigation)

<a id="caddy-static-site-host"></a>
## Caddy static site host

A Debian 13 server that serves static websites.

| Layer | Groups | Roles |
|---|---|---|
| Family baseline | `servers` | `os_hardening`, `mount_options`, `auditd`, `aide`, `unowned_files`, `journald`, `logrotate`, `diskspace`, `sysstat` |
| Platform | None | Skipped |
| Application | `caddy_static` | `uc_caddy`, `uc_static_site`, firewall rules for ports 80 and 443 |
| Protection | `backed_up` | `restic` for the site root and Caddyfile, `uc_restore_test`, `reboot` in a maintenance window |

No Caddy role exists from any author checked so far <a id="cite-cache"></a>([Universal Cake, 2026b](#ref-cache)), so `uc_caddy` is the main role to create for this goal. Caddy obtains its own TLS certificates, so no separate certificate role is needed. `nullmailer` and `logwatch` join the family baseline once a mail relay exists.

[Return to navigation](#navigation)

<a id="developer-workstation"></a>
## Developer workstation

A laptop running Linux Mint 22.3, which is built on Ubuntu 24.04, and hosting Incus.

| Layer | Groups | Roles |
|---|---|---|
| Family baseline | `desktops` | `sysctl`, `earlyoom`, `powertop`, `uc_screen_lock`, `uc_privacy_defaults`, `uc_browser_policies`, `uc_fwupd`, `uc_smartmontools` |
| Platform | `incus_hosts` | `uc_incus`, with a Btrfs storage pool, a bridge network, the default profile and the bridge's firewall rules |
| Application | `dev_workstations` | `git`, `code`, `buildtools`, `npm`, `python_pip`, `molecule` |
| Protection | `backed_up` | `restic` for home directories, `uc_restore_test`, no forced reboot |

The developer tools come from Robert de Bock's roles <a id="cite-cache-2"></a>([Universal Cake, 2026b](#ref-cache)). `cargo`, `java` and `terraform` can be added to the application layer when needed.

[Return to navigation](#navigation)

<a id="mapping-to-playbooks"></a>
## Mapping to playbooks

Each layer is one playbook that targets that layer's groups, and `site.yml` chains them. This replaces `30_specialize.yml` and its single `specialize_role` <a id="cite-controller"></a>([Universal Cake, 2026c](#ref-controller)).

| Playbook | Layer | Incus test snapshot |
|---|---|---|
| `10_onboard.yml` | Onboard | `10-onboarded` |
| `20_normalize.yml` | Normalized | `20-normalized` |
| `30_family.yml` | Family baseline | `30-family` |
| `40_platform.yml` | Platform | `40-platform` |
| `50_application.yml` | Application | `50-application` |
| `60_protect.yml` | Protection | `60-protect` |

The snapshot names follow the existing Incus naming convention, where numbered stage snapshots match the playbooks.

[Return to navigation](#navigation)

<a id="open-points"></a>
## Open points

| Point | Notes |
|---|---|
| Time sync on Mint 22.3 | Robert's `ntp` role lists Ubuntu 22.04 only, and Debian 13 no longer ships the `ntp` package <a id="cite-controller-2"></a>([Universal Cake, 2026c](#ref-controller)). Choose and test a time sync role before the normalized layer relies on it. |
| An existing Incus setup | The workstation already runs the test nodes, so `uc_incus` must recognize an existing storage pool and bridge and leave them alone, not re-initialize them. |
| Family known at onboard | The firewall choice needs the `servers` or `desktops` group to be set before onboarding. |
| SSH ownership | One role owns `sshd_config`: either `devsec.hardening.ssh_hardening` replaces `robertdebock.openssh` in onboard, or it is not used. |

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-mermaid"></a>
Mermaid. (n.d.). *Flowcharts: Basic syntax*. Retrieved November 30, 2026, from https://mermaid.js.org/syntax/flowchart.html

[Return to citation](#cite-mermaid)

<a id="ref-baseline"></a>
Universal Cake. (2026a, November 29). *Secure baseline roles for servers and desktops* (Version 0.1.0) [Internal reference]. [Original](secure-baseline-roles-v0.1.0.md).

[Return to citation](#cite-baseline)

[Return to citation](#cite-baseline-2)

<a id="ref-cache"></a>
Universal Cake. (2026b, November 29). *Robert de Bock Ansible roles, local cache* (Version 0.1.1) [Internal reference]. [Original](robertdebock-ansible-roles-cache-v0.1.1.md).

[Return to citation](#cite-cache)

[Return to citation](#cite-cache-2)

<a id="ref-controller"></a>
Universal Cake. (2026c). *uc-controller* (Version 0.1.5) [Internal reference]. [Original](uc-controller-v0.1.5.md).

[Return to citation](#cite-controller)

[Return to citation](#cite-controller-2)

<a id="ref-review"></a>
Universal Cake. (2026d, November 30). *Review: Deciding on normalized and specialized Ansible roles* (Version 0.1.0) [Internal reference]. [Original](normalize-and-specialize-roles-review-v0.1.0.md).

[Return to citation](#cite-review)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.0 (2026-11-30):** First version. Four role layers after the normalized stage, with a top to bottom layer flow chart and the layers for a Caddy static site host and a Linux Mint 22.3 developer workstation with Incus.

[Return to navigation](#navigation)
