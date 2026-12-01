Two layers do the work: family and protect. The platform and application layers may have nothing to do on this node. Before any layer runs, though, the node has to get through the earlier stages, and Mint hasn't been run through them yet.

## Layers for this workstation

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

`uc_desktop_baseline` itself is a wrapper role that also needs creating.

## What has to work first

Mint has never been taken through the pipeline, and four things stand in the way:

1. **Raw node contract.** Mint doesn't install an SSH server by default. uc-node has to bring the node up to the contract, with sshd, the `initial` user and the controller's key, before admission.
2. **Family set at admission.** The node must be in `desktops` before `10_onboard.yml` runs, because onboard picks the firewall. The current onboard firewall may be Foomuuri for every node, so check `main` for how onboard chooses the firewall. Desktops should get ufw, which Mint already ships, along with gufw.
3. **Normalize roles on Mint.** None of Robert's roles list Linux Mint as a tested platform. Mint reports itself as part of the Debian family, which most of his roles key on. Roles that key on the distribution name could still fail. Time sync is the known risk: his `ntp` role lists Ubuntu 22.04 only.
4. **Desktop behaviour in normalize.** Desktops need `hostname_reboot: false` and no forced reboots from `auto_update`, set in the `desktops` group variables.

## Three answers I need before the plan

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

With those answered, the implementation plan can go in this order:

1. Fix whatever stops Mint at the earlier stages.
2. Build the family layer from the available roles, then the three quick roles: screen lock, privacy defaults and browser policies.
3. Add protect once the backup destination is settled.
