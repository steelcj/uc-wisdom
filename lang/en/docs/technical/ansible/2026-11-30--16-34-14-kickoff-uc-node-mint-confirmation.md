---
title: "Kickoff: The Raw Node Confirmation on Linux Mint"
description: A short draft Claude Code kickoff for uc-node, to use the confirmation the handoff branch already writes on Linux Mint, with the Mint SSH fix, and to settle Mint's packaged NOPASSWD rules.
version: 0.1.0
status: draft
date: 2026-11-30
language: en-CA
---

# Kickoff: The Raw Node Confirmation on Linux Mint

## Where things stand

- **The confirmation is already written on `handoff`.** `build.yml` there imports `tasks/confirmation.yml` after the reboot. It measures the node, writes `/var/lib/raw-node/confirmation.yml` from `templates/confirmation.yml.j2`, reads it back, and checks it with uc-controller's checker when `UC_CONTROLLER` is set. Then the build writes a candidate. `main` has none of this, so do not write it again.
- **The Mint fix is not on `handoff`.** The `openssh_service` override is an uncommitted change to `build.yml` in the main checkout. A dry run on 2026-11-30 showed that it applies to `handoff` cleanly.
- **Linux Mint's own packages break RN-ACC-07.** In the Mint 22.3 packages checked, `mintupdate` 7.1.4 and `mintdrivers` 1.8.8 each install a file in `/etc/sudoers.d/` with two `NOPASSWD` rules for every user. RN-ACC-07 allows no such rule, whatever the command. With those rules in place, an accurate confirmation says `sudo_nopasswd: true`, and admission refuses the node.
- **uc-node and uc-controller share `~/.ansible/roles` but pin different versions.** On 2026-11-30, `bootstrap`, `hostname`, `epel`, `users` and `openssh` were installed there at uc-controller's versions, not at uc-node's.

## Before starting the session

Leave the main checkout as it is. This makes a worktree from `handoff` and copies the Mint fix into it:

```bash
cd ~/areas/development/uc-node
git status
git worktree add -b feat/mint-confirmation ../uc-node-mint-confirmation handoff
git diff -- build.yml > /tmp/uc-node-mint-openssh.patch
cd ../uc-node-mint-confirmation
git apply --check /tmp/uc-node-mint-openssh.patch && git apply /tmp/uc-node-mint-openssh.patch
git diff
```

`git diff` should show only the `openssh_service` override. Activate the Ansible virtual environment and start `claude`.

## Prompt

Copy everything below this line into the session.

> Work only in this worktree, on `feat/mint-confirmation`, which branches from `handoff`. Never change ~/areas/development/uc-node, its branch or its uncommitted files. Never push or merge.

### Goal

A uc-node build of a Linux Mint 22.3 node on the ssh platform ends with a measured confirmation that passes uc-controller's checker, and with its candidate. Reuse the confirmation on this branch. Change it only where a test shows that Mint needs it.

### Out of scope

- A second confirmation task or template, or moving this one to `main`.
- Any change to uc-controller or uc-contracts, and admission itself.
- Writing a value the node did not measure, skipping the checker, or leaving some `NOPASSWD` rules out of the search.
- Real client inventories, `~/.private/`, `~/.secrets/` and real nodes, unless a step says I have approved it.

### Step one: Check and report

Read only.

1. Read the raw node contract 0.3.1 in uc-contracts: RN-REP-01, all of its Confirmation section, and RN-ACC-07. Compare them with `tasks/confirmation.yml`, `templates/confirmation.yml.j2`, uc-controller's `check_raw_confirmation.py` and its `admit_candidate.yml`. Report any difference.
2. Confirm that the only uncommitted change is the Mint `openssh_service` override.
3. Check what could differ on Mint: `ssh.socket` and `sshd -T`, the hostname, every host key against what `ssh-keyscan` returns, the permanent Wi-Fi address, virtual interfaces without a MAC address, and the firewall.
4. List the role versions `requirements.yml` pins and those Ansible would use. Propose a roles directory for this worktree, used through `ANSIBLE_ROLES_PATH`. Do not install into `~/.ansible/roles`.
5. Read the sudo files in the `mintupdate` and `mintdrivers` packages. Ask me to run this on the node, and to send you the result:

   ```bash
   sudo grep -rnE 'NOPASSWD|!authenticate' /etc/sudoers /etc/sudoers.d
   ```

   Also account for any other file `/etc/sudoers` includes, and say if uc-node's search would miss it.
6. Set out the choices for Mint's rules, with a recommendation:
   - **Meet RN-ACC-07 as it is.** Say how uc-node would remove or override only those package rules, only on Mint. Cover validation with `visudo`, backup and rollback, package updates that restore the rules, and what stops working in Update Manager and Driver Manager. If the rules can come back after the build, say so, since the node would no longer meet the contract.
   - **Change the contract first.** Say which narrow exception it would need, and its effect on RN-ACC-07, the contract version, uc-controller's checker and OE-ACC-04. That is separate work, and this build stays blocked until it is done.

Stop and wait for my decision.

### Step two: Implement and test offline

1. Keep the Mint `openssh_service` override. Test the name it gives for Linux Mint, Debian, Ubuntu and the Red Hat family.
2. If I chose to meet RN-ACC-07 as it is, make only the approved change, before the confirmation is measured. Test that it changes only the known package rules, stops on any it does not recognise, keeps the sudo configuration valid, and can be run again without a change. If I chose to change the contract, do not touch the sudo rules, and stop after the rest of this step.
3. Add a Mint fixture with a wired and a Wi-Fi interface. Render the real template, and run uc-controller's checker on the result. A node with a `NOPASSWD` rule must still fail.
4. Run uc-node's test runner, `--syntax-check`, and `ansible-lint` and `yamllint` if the repository uses them. Report lint findings already on `handoff` separately.
5. Update the build guide, ROADMAP and CHANGELOG. If every test passes and there are no new lint findings, make one commit. Show me the commit, then stop.

### Step three: Build, after separate approval

Do not start this step without my go-ahead for a named node and client inventory. First, give me the exact command for each item below, and wait while I prepare it:

- **The roles:** installed at uc-node's pins in the approved directory, with the versions checked.
- **The batch:** I run `scripts/new-batch` in my own terminal. To keep the current passwords, I give it the node's current `root` and `initial` passwords. The `initial` password must match the one in uc-controller's file for the same batch. Never ask me for a password or read either file. Say that a new salt can make the build report a change even when the password is the same.
- **The node definition:** written to the client inventory's `intake/` with `scripts/new-node`, with the batch name and no hashes. Show me its `ssh_sources` first, and check that they include the controller's address.
- **Recovery:** I have console access and a tested snapshot. Say what the snapshot does not restore on the controller.

Then show me the full build command. It uses `scripts/build`, `--ask-become-pass`, the approved `ANSIBLE_ROLES_PATH`, and `UC_CONTROLLER` set to a uc-controller checkout on `handover` or a branch from it. The node already has uc-node's ownership marker, so leave out `uc_raw_node_adopt=true`. If the build finds no marker, stop. Say what will change, and that the node reboots. If the checker fails, the build writes a rejection to the client log and removes the node's candidate. The confirmation it wrote can stay on the node.

After my go-ahead, run the build once. Report the result, the confirmation's path, owner and mode, its top-level key, contract version and checker result, and the candidate. Check that `initial` can read the confirmation without sudo. Stop if anything fails, and never edit the confirmation by hand.

Do not run admission. On the ssh platform, uc-node reads the candidate's fingerprint over SSH, so I still compare it with the one shown at the console.

### Done

- `handoff`'s confirmation is reused, and the Mint SSH fix is committed on this branch.
- Mint's `NOPASSWD` rules are handled as I decided, and never hidden from the confirmation.
- The tests pass, and the approved build's confirmation passes uc-controller's checker. If step three has not run, or waits for a contract change, the report says so.
- Admission has not been run, and nothing has been pushed or merged.

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.0 | 2026-11-30 | First draft |
