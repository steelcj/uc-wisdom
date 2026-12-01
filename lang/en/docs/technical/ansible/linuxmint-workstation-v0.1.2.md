---
dcterms:title: "Linux Mint Workstation: Minimal Configuration"
dcterms:identifier: linuxmint-workstation
dcterms:version: "0.1.2"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Linux Mint Workstation: Minimal Configuration

The layers a Linux Mint 22.3 workstation needs when it is used by a general user rather than a developer, and the plan for a minimal first version. It follows the layered design <a id="cite-design"></a>([Universal Cake, 2026a](#ref-design)). The node is a physical machine with only Linux Mint installed.

<a id="navigation"></a>
## Navigation

- [Layers for this workstation](#layers-for-this-workstation)
- [What the desktop baseline holds](#what-the-desktop-baseline-holds)
- [What has to work first](#what-has-to-work-first)
- [Questions and answers](#questions-and-answers)
- [Decisions](#decisions)
- [Points to settle](#points-to-settle)
- [Minimal implementation plan](#minimal-implementation-plan)
- [References](#references)

<a id="layers-for-this-workstation"></a>
## Layers for this workstation

Two layers do the work: family and protect. The platform and application layers may have nothing to do on this node. Before any layer runs, though, the node has to get through the earlier stages, and Mint hasn't been run through them yet.

| Layer          | Needed       | Group       | Roles                                                        |
| -------------- | ------------ | ----------- | ------------------------------------------------------------ |
| 30 Family      | Yes          | `desktops`  | `uc_desktop_baseline`                                        |
| 40 Platform    | No           | None        | Nothing to host, so it leaves the node alone                 |
| 50 Application | Probably not | None yet    | Mint already ships Firefox, LibreOffice and the everyday desktop apps. Add an application group only if this person needs something beyond those. |
| 60 Protect     | Yes          | `backed_up` | `roles-ansible.restic`, `uc_restore_test`                    |

The map only needs two entries. The platform and application playbooks still run, but find nothing to do for this node.

```yaml
layer_roles:
  family:
    desktops: [uc_desktop_baseline]
  protect:
    backed_up: [roles-ansible.restic, uc_restore_test]
```

[Return to navigation](#navigation)

<a id="what-the-desktop-baseline-holds"></a>
## What the desktop baseline holds

This version is for a general user, not a developer.

| Implement | Role                    | Status              | Notes                                           |
| --------- | ----------------------- | ------------------- | ----------------------------------------------- |
| N         | `robertdebock.sysctl`   | Available           | Owns the kernel network settings on desktops    |
| N         | `uc_screen_lock`        | To create           | Cinnamon settings through dconf                 |
| N         | `uc_privacy_defaults`   | To create           | Turns off crash and usage reporting             |
| N         | `uc_browser_policies`   | To create           | Firefox `policies.json`                         |
| N         | `uc_fwupd`              | To create           | Firmware updates, if the machine is physical    |
| N         | `uc_smartmontools`      | To create           | Disk health, if the machine is physical         |
| Y         | `robertdebock.earlyoom` | Available, optional | Only if the machine is older or short on memory |
| N         | `robertdebock.powertop` | Available, optional | Laptops only                                    |

`uc_desktop_baseline` is a wrapper role for when the baseline grows. A wrapper is only worth writing when its roles need a fixed order or a condition the map cannot express. The first version has one role and no conditions, so the map names `robertdebock.earlyoom` directly, and the wrapper waits.

[Return to navigation](#navigation)

<a id="what-has-to-work-first"></a>
## What has to work first

Mint has never been taken through the pipeline, and four things stand in the way:

1. **Raw node contract.** Mint doesn't install an SSH server by default. uc-node has to bring the node up to the contract, with sshd, the `initial` user and the controller's key, before admission.
2. **Family set at admission.** The node must be in `desktops` before `10_onboard.yml` runs, because onboard picks the firewall. The current onboard firewall may be Foomuuri for every node, so check `main` for how onboard chooses the firewall. Desktops should get ufw, which Mint already ships, along with gufw.
3. **Normalize roles on Mint.** None of Robert's roles list Linux Mint as a tested platform. Mint reports itself as part of the Debian family, which most of his roles key on. Roles that key on the distribution name could still fail. Time sync is the known risk: his `ntp` role lists Ubuntu 22.04 only.
4. **Desktop behaviour in normalize.** Desktops need `hostname_reboot: false` and no forced reboots from `auto_update`, set in the `desktops` group variables.

[Return to navigation](#navigation)

<a id="questions-and-answers"></a>
## Questions and answers

- **Physical or virtual?** If physical, `uc_fwupd` and `uc_smartmontools` belong in the baseline. If it's a VM, they drop out.
  - Physical
- **Where do backups go, and how does the node get the repository password?** The protect layer can't be built without a destination. The password is a secret, so it ties in with the vault and OpenBao plans.
  - 1 backup to local host using restic
    - Same password as initial user
      - ~/backups/restic/<hostname>
  - 1 backup to local host using rclone
    - ~/backups/rclone/<hostname>
- **Is the person who uses it an administrator?** Under the privileged-access policy, the usual answer is a standard account for daily use, with sudo kept for `admin`. That decides what the `users` role sets up on this node.
  - Yes

[Return to navigation](#navigation)

<a id="decisions"></a>
## Decisions

| Decision | Value |
|---|---|
| Machine | Physical. `uc_fwupd` and `uc_smartmontools` wait for a later version. |
| Family layer, first version | `robertdebock.earlyoom`, named directly in the map |
| Platform and application layers | None |
| Protect layer | A restic backup to `~/backups/restic/<hostname>` and an rclone copy to `~/backups/rclone/<hostname>` |
| Daily user | An administrator |

[Return to navigation](#navigation)

<a id="points-to-settle"></a>
## Points to settle

Four answers raise a point to settle before the protect layer is built. The rest of the plan does not wait for them.

### The restic password

The `initial` account is a temporary bootstrap account, removed during onboarding or normalization. Its sudo password is the raw batch passphrase, which every node in the batch shares <a id="cite-handoff"></a>([Universal Cake, 2026b](#ref-handoff)). Using it as the restic password means anyone with the batch passphrase can read every node's backups, and the backups depend on a password meant to be retired.

Proposal: the controller generates one restic password per node and keeps it in the vault, moving to OpenBao with the other secrets. A lost restic password is a lost backup, so it also goes in the password manager.

### Where "local host" is

The answer can be read two ways, and they lead to different designs.

- **The workstation itself.** Simple, and it protects against deleted or damaged files. It does not protect against a failed disk, theft or fire.
- **The controller, with a folder per host.** The `<hostname>` folder suggests this reading. It protects against losing the workstation, but the workstation must be able to write to the controller. A login from a managed node into the controller reverses the trust between them, so a compromised workstation could reach the controller.

For the second reading, restic's REST server is the safer route. In append-only mode it accepts new backups but refuses to delete or change existing ones, and with private repositories each node can only reach its own folder <a id="cite-rest-server"></a>([restic authors, n.d.](#ref-rest-server)).

### The rclone copy

rclone copies files as they are: there is no history, a deletion or damage on the workstation reaches the copy at the next run, and the copy is not encrypted. With `--backup-dir`, files that a sync would overwrite or delete are moved into a separate folder instead <a id="cite-rclone"></a>([rclone, n.d.](#ref-rclone)). If the purpose is a plain copy that can be read without restic, that is a good second copy. No role for it was found among the authors checked so far, so a small `uc_rclone_copy` role is needed.

### The daily user is an administrator

The privileged-access policy keeps sudo for the `admin` account. Recording this node in the exceptions register in uc-contracts keeps the policy and the node in agreement.

[Return to navigation](#navigation)

<a id="minimal-implementation-plan"></a>
## Minimal implementation plan

Each phase ends with a check. Changes are in uc-controller unless a phase says otherwise.

### Phase 0: Confirm the current main

The layered design was checked against uc-controller 0.1.5. Read `10_onboard.yml`, `20_normalize.yml`, the shared roles and `scripts/check_inventory.py` on `main`, and note how onboard picks the firewall, whether `uc_firewall` still exists, and which guard tasks the playbooks import.

Check: a short note of any difference from the design, read before Phase 2.

### Phase 1: Prepare the Mint machine

Done by hand and through uc-node, not uc-controller.

- Take a Timeshift snapshot first. Mint includes Timeshift, and on a physical machine it stands in for the Incus `raw` snapshot. Take another after each later phase.
- Install `openssh-server` by hand, since Mint has none.
- Bring the node up to the raw node contract through uc-node's ssh platform. Mint locks the root account, so check that the ssh platform can work through a sudo user instead of root.
- Admit the node into `desktops` and `backed_up`.

Check: the controller reaches the node as `initial` with its key, and the node is listed in `desktops` and `backed_up`.

### Phase 2: Onboard a desktop

- Set `firewall_role` per family: `steelcj.foomuuri` for `servers`, and `uc_firewall` for `desktops`. `uc_firewall` already reads `firewall_rules` and uses ufw on the Debian family <a id="cite-controller"></a>([Universal Cake, 2026c](#ref-controller)), which settles the desktop firewall open check in the layered design.
- On desktops, skip `robertdebock.ntp` and keep the time sync Mint already runs. Check that `systemd-timesyncd` is active.

Check: onboard finishes with `failed=0`, ufw is active with the SSH rule, and the clock is synchronized.

### Phase 3: Normalize every family

- Move the server-only roles out of normalize: `auditd`, `rsyslog` and `sysctl` go into a new `uc_server_baseline` wrapper, which keeps the container condition on `auditd`, so servers lose nothing.
- Add the exactly one family check before promotion.
- Set `hostname_reboot: false` for `desktops`.
- Leave `ca_certificates`, `auto_update` and `apt_autostart` for a later version. Before adding `auto_update` to desktops, check how it would work alongside Mint's own Update Manager, which can also update automatically.

Check: normalize finishes on the Mint node with no reboot, and on `deb13` and `ubu2404` from `10-onboarded` as before.

### Phase 4: The layer mechanism

- Add the map, the shared task file `converge/tasks/apply_layer.yml`, the four numbered playbooks and the new `site.yml` imports, as in the layered design.
- Map entries for this version: `family` gives `servers` the `uc_server_baseline` wrapper and `desktops` `robertdebock.earlyoom`. `application` moves the existing web server test from `specialize_role` to a group entry. `protect` stays empty until Phase 6.
- Collect firewall rules by name, rename `firewall_rules_specialize` to a per-group name, and retire `uc_firewall_stages`, `uc_firewall_interim.yml`, `30_specialize.yml` and `specialize_role`.
- Add the two cheapest map checks to `check_inventory.py`: layer names and group names. The other four checks can follow.

Check: on `deb13` and `ubu2404` from `20-normalized`, the four layers finish with `failed=0`, and the web server test still serves its page.

### Phase 5: The family layer on the workstation

Run the four layer playbooks against the Mint node. Only the family layer changes it.

Check: `earlyoom` is installed and running, and the platform and application layers report no changes.

### Phase 6: The protect layer

Starts once the [points to settle](#points-to-settle) are decided. Add `roles-ansible.restic` and the new `uc_rclone_copy` to the map under `backed_up`, with the restic password from the vault. `uc_restore_test` waits for a later version, and a restore is checked by hand meanwhile.

Check: one restic snapshot and one rclone copy exist, and a file restored by hand from each matches the original.

### Done

The workstation is minimally configured when it is in the normalized inventory, ufw is active with the SSH rule, `earlyoom` is running, and both backups have been restored from once by hand.

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-rclone"></a>
rclone. (n.d.). *Documentation*. Retrieved November 30, 2026, from https://rclone.org/docs/

[Return to citation](#cite-rclone)

<a id="ref-rest-server"></a>
restic authors. (n.d.). *rest-server* [Computer software]. GitHub. Retrieved November 30, 2026, from https://github.com/restic/rest-server

[Return to citation](#cite-rest-server)

<a id="ref-design"></a>
Universal Cake. (2026a). *Applying layers: A simpler interpretation* (Version 0.1.2) [Internal reference]. [Original](claude-interpretation-v0.1.2.md).

[Return to citation](#cite-design)

<a id="ref-handoff"></a>
Universal Cake. (2026b). *Raw node handoff, inventories and secrets* (Version 0.1.0) [Internal reference]. [Original](raw-node-handoff-inventories-and-secrets-v0.1.0.md).

[Return to citation](#cite-handoff)

<a id="ref-controller"></a>
Universal Cake. (2026c). *uc-controller* (Version 0.1.5) [Internal reference]. [Original](uc-controller-v0.1.5.md).

[Return to citation](#cite-controller)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.2 (2026-11-30):** Added the front matter, title and navigation, the decisions from the answers, four points to settle before the protect layer, and a minimal implementation plan in seven phases. The first family layer names `robertdebock.earlyoom` directly, without the wrapper.

**0.1.1 (2026-11-30):** Implement column and answers to the three questions added by the owner.

**0.1.0 (2026-11-30):** First version: the layers for a general-use Linux Mint workstation, the desktop baseline, what has to work first, and three questions.

[Return to navigation](#navigation)
