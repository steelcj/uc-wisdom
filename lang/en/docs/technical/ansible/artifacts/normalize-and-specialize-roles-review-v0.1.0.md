---
dcterms:title: "Review: Deciding on Normalized and Specialized Ansible Roles"
dcterms:identifier: normalize-and-specialize-roles-review
dcterms:version: "0.1.0"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Review: Deciding on Normalized and Specialized Ansible Roles

A review of the proposal for which Ansible roles belong in the normalize stage and which in the specialize stage of uc-controller <a id="cite-proposal"></a>([Universal Cake, 2026b](#ref-proposal)). It records where the proposal is sound, where it conflicts with the existing onboard stage or with the rule that one role owns each setting, and a stage layout that resolves those conflicts.

<a id="navigation"></a>
## Navigation

- [Summary](#summary)
- [Points of agreement](#points-of-agreement)
- [Strong disagreements](#strong-disagreements)
- [Smaller points](#smaller-points)
- [Resulting layout](#resulting-layout)
- [References](#references)

<a id="summary"></a>
## Summary

The proposal's principle is sound: normalize holds only what is safe and useful on every node, servers and desktops alike. This also matches the rule that the normalized stage carries nothing about what a node is for. Five parts of the proposal conflict with that principle, with the onboard stage, or with the rule that one role owns each setting <a id="cite-baseline"></a>([Universal Cake, 2026a](#ref-baseline)). The main structural change is a separate family baseline stage between normalize and specialize.

[Return to navigation](#navigation)

<a id="points-of-agreement"></a>
## Points of agreement

- Normalize is the set of roles that is safe on every node.
- `robertdebock.auditd` and `robertdebock.rsyslog` move out of normalize. Audit reports suit servers, and log forwarding needs a central log server.
- The unconditional firewall call at the end of `30_specialize.yml` is removed.
- The priorities for the new roles to create are unchanged.

[Return to navigation](#navigation)

<a id="strong-disagreements"></a>
## Strong disagreements

### The family baseline lives in each application role

The proposal has `uc_caddy_static` bring the whole server baseline with it. Every new server application would have to import the same baseline again, a node running two applications would run it twice, and `specialize_role` takes only one role. Server or desktop is a property of the node, not of the application.

A family baseline stage between normalize and specialize, chosen by inventory group, fixes this. It runs a `uc_server_baseline` role on the `servers` group and a `uc_desktop_baseline` role on the `desktops` group. Specialize then installs only applications, and can take a list of roles instead of one.

### `sysctl` in normalize and `os_hardening` on servers

Both roles write the same kernel settings, so on servers each would undo the other on every run. The proposal notes the clash but leaves it open. One owner per family resolves it:

- Servers: `os_hardening` owns the kernel settings, and `sysctl` does not run there.
- Desktops: `sysctl` owns them.

`sysctl` therefore moves from normalize to the desktop baseline.

### SSH hardening is placed in server specialize

Every node is managed over SSH after onboarding, desktops included, so SSH hardening is not server-only. `robertdebock.openssh` already writes `sshd_config` in `10_onboard.yml`, and adding `ssh_hardening` in specialize gives that file two owners. Either `ssh_hardening` replaces `openssh` in onboard, or it is not used.

### The firewall choice is made too late

`10_onboard.yml` already installs a firewall on every node, with the SSH rule. A desktop that gets Foomuuri at onboard and ufw at specialize ends up with two firewall managers, and removing the firewall from normalize does not change that. The node's family must be known at onboard, so onboard installs the right firewall. Later stages only add rules to it.

### `umask` and `ntp` are listed as additions

Onboard already runs both.

- `umask`: onboard uses `steelcj.umask`, a fork of Robert de Bock's role that adds a system-wide setting. It must run before users are created, so home directories are made with mode 0750. A second umask role in normalize would give the setting two owners.
- `ntp`: this could reasonably move from onboard to normalize, keeping onboard to the connection contract. The time sync choice is still open, though, because Debian 13 no longer ships the `ntp` package <a id="cite-controller"></a>([Universal Cake, 2026c](#ref-controller)).

[Return to navigation](#navigation)

<a id="smaller-points"></a>
## Smaller points

### Hostname reboots

The proposal says normalize must not force a reboot the user did not choose, but `robertdebock.hostname` reboots the node whenever the hostname changes. That is fine during provisioning. The `desktops` group should set `hostname_reboot: false` so a later hostname change does not restart someone's machine.

### Names to check

`auto_update_reboot_allowed` and `uc_firewall_stages` may not exist and need checking against the roles. `uc_firewall` has since been released as `steelcj.foomuuri`.

### `diskspace` and `sysstat`

Both are cheap and useful without anyone reading their output, so they could go on desktops too. Keeping them on servers only is also defensible.

[Return to navigation](#navigation)

<a id="resulting-layout"></a>
## Resulting layout

| Stage | Roles |
|---|---|
| Onboard | The connection contract: `bootstrap`, `steelcj.umask`, `users`, SSH with one owner, `fail2ban`, and the firewall chosen by family |
| Normalize | `selinux` (Red Hat family only), `hostname`, `ca_certificates`, `auto_update`, `apt_autostart`, time sync |
| Family baseline | Servers: `os_hardening`, `mount_options`, `auditd`, `aide`, `unowned_files`, logs and mail, `restic`, `reboot`. Desktops: `sysctl`, `earlyoom`, and the screen lock, privacy defaults and browser policies roles still to be created |
| Specialize | Applications only, such as `uc_caddy`, the developer tools and `uc_incus` |

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-baseline"></a>
Universal Cake. (2026a, November 29). *Secure baseline roles for servers and desktops* (Version 0.1.0) [Internal reference]. [Original](secure-baseline-roles-v0.1.0.md).

[Return to citation](#cite-baseline)

<a id="ref-proposal"></a>
Universal Cake. (2026b). *Deciding on normalized and specialized Ansible roles* [Internal draft]. [Original](deciding-on-normalized-and-specialized-ansible-roles.md).

[Return to citation](#cite-proposal)

<a id="ref-controller"></a>
Universal Cake. (2026c). *uc-controller* (Version 0.1.4) [Internal reference]. [Original](uc-controller-v0.1.4.md).

[Return to citation](#cite-controller)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.0 (2026-11-30):** First version. Review of the normalize and specialize proposal, with five strong disagreements, three smaller points and a four-stage layout.

[Return to navigation](#navigation)
