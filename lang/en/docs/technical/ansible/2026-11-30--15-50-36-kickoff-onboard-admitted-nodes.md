---
title: "Kickoff: Onboard Admitted Nodes"
description: The draft Claude Code kickoff prompt for onboarding nodes admitted under the raw node contract, starting with a sudo password unique to each node, then root access, host keys, reruns and the SSH service name on Linux Mint.
version: 0.1.0
status: draft
date: 2026-11-30
language: en-CA
---

# Kickoff: Onboard Admitted Nodes

## Where things stand

`10_onboard.yml` targets `raw:!admitted`, so a node admitted by `05_admit.yml` has no route to `onboarded`. `20_normalize.yml` targets only `onboarded` and `normalized`, so it is not a way around that. `promote_node.py` can move an admitted entry, but moving an entry does not onboard a node.

This draft replaces the kickoff of 2026-11-18, `2026-11-18--17-38-56-kickoff-onboard-contract-nodes.md`, which was never run. That one keeps node passwords in Ansible Vault under the vault ID `node`. Since 0.1.7, secrets are files under `~/.secrets/uc/fleet/`, read only through the `uc_secret` lookup, and `ansible.cfg` has no `vault_identity_list`. Its firewall exclusions are also out of date, since onboarding now writes the Foomuuri fragment `10-base`.

### What removing the exclusion would break

| Point | Today | Why it fails for an admitted node |
| :-- | :-- | :-- |
| Root | The bootstrap and baseline plays set `become: no`, and bootstrap sets `bootstrap_become: false` | They expect a root connection. An admitted node is reached as `initial`, with sudo asking for the batch password |
| Password | The onboard defaults give `initial` `NOPASSWD: ALL` | It breaks OE-CON-05 and OE-ACC-04. The batch password, shared by the batch, also stays valid, which breaks OE-ACC-03 |
| Later stages | The become password is a variable of the `admitted` group, and promotion does not carry it | Once `NOPASSWD` is gone, normalize and the layers have no become password |
| Host keys | `add_host` sets `ansible_ssh_common_args` to `-o IdentitiesOnly=yes` for the rest of the run | It replaces the strict options. `promote_node.py` keeps them in the saved entry, so only later runs are strict |
| Rerun | The `id initial` guard is commented out | `initial` exists on every admitted node, so the guard would skip them all |
| SSH service | `robertdebock.openssh` 5.0.4 looks the name up by distribution and release, and falls back to `sshd` | Linux Mint is not in its table. The same fallback failed in uc-node's first Mint build, with role version 5.1.0 |

### Points to keep in view

- `robertdebock.users` removes `/etc/sudoers.d/<user>` when `sudo_options` is not defined. Leaving `sudo_options` out to drop `NOPASSWD` could remove the node's only sudo rule for `initial`. Set a rule that asks for a password, such as `ALL=(ALL:ALL) ALL`.
- `uc_secret` only reads. Nothing in uc-controller writes a secret file today.
- `check_inventory.py` refuses lookups in a client inventory, so the become password's lookup belongs in `inventory-defaults/`, never in a generated hosts file.
- The `onboarded` and `normalized` groups also hold nodes from Incus and subnet scans, which may have no password for `initial`.
- The controller's environment has no `passlib`, and Python's `crypt` is deprecated in 3.12 and gone in 3.13. uc-node hashes with `openssl passwd -6`, with the password on standard input.
- Restoring a node from a snapshot also restores its old password. The controller's secret files are not restored with it.

## Before starting the session

This work branches from `handover`, which has the Foomuuri onboarding and the fully qualified names it needs. `handover` does not have to be merged into `main` first. From your own checkout:

```bash
cd ~/areas/development/uc-controller
git status
git worktree add -b feat/onboard-admitted-nodes ../uc-controller-onboard-admitted handover
cd ../uc-controller-onboard-admitted
```

Copy this file into the worktree's `en/docs/sessions/`, activate the Ansible virtual environment, and start `claude`. If `handover` has been merged and removed by then, stop and choose the base branch before running the command.

## Prompt

Copy everything below this line into the session.

> Work only in this worktree, on `feat/onboard-admitted-nodes`, which branches from `handover`. Never run git switch or git checkout in ~/areas/development/uc-controller, and never write files there. If you need a different base branch, stop and ask me.

### Goal

Onboard nodes admitted under the raw node contract. Each one leaves onboarding reached as `initial` over strict SSH, with sudo asking for a password unique to that node, which the controller holds. Start with the password design, and implement nothing until I approve it.

The work delivers these onboarding egress clauses: OE-CON-05, OE-ACC-03, OE-ACC-04 and OE-SSH-03, and it stops delivering the retired OE-CON-02 for admitted nodes. It also keeps PA-HOST-01 through the whole run. Report each clause with how it was proved. Where the contracts, this prompt and the repository differ, stop and tell me.

### Out of scope

- The layer mechanism, `30_family.yml`, `30_specialize.yml` and the roles the layers apply.
- The privileged access policy's later work: the automation and administrator accounts, removing `initial`, password expiry and the key register. Design for rotation, but do not build it.
- An OpenBao backend. Keep the paths compatible with it.
- Changing the SSH port, and renaming nodes.
- The role code in `~/.ansible/roles`. Override a role's variables where it is called, or stop and ask.
- Real client inventories, `~/.private/` and `~/.secrets/`. Never read or write them unless I name the path and the action.

### Step one: Confirm the starting point

Read only.

1. Read `05_admit.yml` and its task files, `10_onboard.yml`, `20_normalize.yml`, `shared/tasks/`, `uc_secret.py`, `promote_node.py`, `demote_node.py`, `reset_inventories.py`, `match_raw_identity.py`, `check_inventory.py`, `inventory-defaults/`, the batch secrets and admission guides, and the tests.
2. In uc-contracts, read the raw node contract, the onboarding egress contract, the privileged access policy and the newest raw node handoff design, which plans a node's own password at `fleet/nodes/<fqdn>`.
3. Read the 2026-11-18 kickoff and its final report, and say what still applies.
4. Read the installed roles `10_onboard.yml` calls, at their pinned versions. For each, say whether it works as `initial` with become, whether it can interrupt SSH or reboot, and whether it logs a secret. List every value it chooses by distribution name or release.
5. Run the test runner and the boundary check for a baseline.

Report what differs from this prompt, then stop and wait.

### Step two: Password design

Write the design as the next version of the uc-controller design document. Give each choice, the reason, and the alternative you rejected. Answer all of these.

#### Storage and lookup

- Start from `~/.secrets/uc/fleet/nodes/<fqdn>.yml`, read through `uc_secret` as `nodes/<fqdn>`. Directories are `0700` and files `0600`. Choose the key name and say why.
- Identify the node by more than its name, for example by storing its `machine_id`. A reinstalled node, or another node with the same name, must never silently use an old password. Say where that check runs, since `uc_secret` returns a single value. Also say whether two clients could have the same name.
- Say which component writes the file. It must refuse unsafe paths, links, owners and modes, replace the file atomically, sync it to disk before the node changes, never overwrite an existing password silently, and handle two runs at once.
- Say how the files are backed up before the first real node is onboarded, and how an operator recovers when a file is lost.

#### Generation and hashing

- Generate the password on the controller with a cryptographic random source. It has at least 15 characters, contains letters and digits, and is unique to the node (PA-PWD-01, PA-PWD-02). Recommend a length well above the minimum, and a character set that can be typed at a console.
- Choose how to hash it for the node without `passlib` or `crypt`. Ask before adding a dependency.
- The password and its hash never appear in command arguments, environment variables, logs, diffs, facts, the fact cache or test output. A new salt must not make a rerun report a change.

#### The change of password

Design the change as steps that can be resumed, with the node's password and the controller's record never out of reach of each other:

1. Prove root with the batch password.
2. Save the new password on the controller as pending, safely on disk, before the node changes.
3. Set it on the node.
4. Prove root with the new password on a new connection, with no cached sudo credentials and while no `NOPASSWD` rule could hide a failure.
5. Prove that the batch password no longer works.
6. Mark the new password active.

For every gap between steps, say what the controller and the node each hold, how the next run tells, and what it does. Include a lost connection whose result is unknown. A rerun uses the pending password, and never generates another. Limit the attempts with each password, and say how `pam_faillock`, or any other lockout on the node, affects them. If neither password works, stop, change nothing, and give the console recovery steps. An unexplained failure is never a reason to try another password.

Say where in the run the change happens, and what a failure before or after it leaves behind. Never use `NOPASSWD` as a temporary step.

#### Become at every stage

- Define the become password for onboard, normalize, every layer and specialize from one explicit state, in `inventory-defaults/`. A missing or mismatched record is an error. There is no fallback to the batch password or to passwordless sudo.
- Say how Ansible switches passwords within the onboarding run, given variable precedence and persistent SSH connections.
- Separate nodes that came through admission from Incus and scanned nodes. Say what identifies them, and test that it survives `add_host`, promotion and demotion.
- Recommend whether Incus and scanned nodes move to unique passwords in this work or later. I decide. Until then, their behaviour must not change by accident, and the documents must say that OE-ACC-04 is met for admitted nodes only.

#### sudo rules

- Replace `NOPASSWD: ALL` for admitted nodes with a rule that asks for a password, and keep it defined, for the reason given above about `robertdebock.users`. Never remove the old rule before the new one is in place.
- Say how the run finds every `NOPASSWD` and `!authenticate` rule in `/etc/sudoers` and every file it includes, ignoring comments. A rule that is not uc-controller's stops the run with a report, and is not deleted. Check the effective rules too, with `sudo -l`, and say what each check can miss.

#### Life cycle

Cover demotion, reset, reinstallation, snapshot restore, renaming, retirement, exposure and rotation. For each, say what happens to the password file and which password the node holds. Never delete the only copy of a password because an inventory entry moved. A restored node may have its batch password again, so say how long the batch file must be kept, and how an operator resolves the mismatch explicitly.

Stop after the design. List the decisions I need to make, and wait for my approval.

### Step three: Onboarding design

Once I approve the password design, add these to the design document, and stop again before changing any code.

#### Root

- Compare a separate set of plays for admitted nodes with one path that handles both sources. Recommend one, and keep the shared role list from drifting apart.
- Admitted nodes connect as `initial` and become root with the password for their current step. Nodes reached as root keep their current path. Check `bootstrap_become`, fact gathering, handlers, delegated tasks and tasks on `localhost`, since `ansible.cfg` turns become on everywhere. No task may ask for the controller's own sudo password.
- The contract does not promise Python. Use the confirmation if the run has it, or probe without Python, and bootstrap with become only where it is needed.
- Check root before the first change, and again after the password, sudo, SSH and firewall changes.

#### Host keys

- Every connection, from the first probe to the last check and the saved entry, uses the client inventory's `ssh/known_hosts`, with `StrictHostKeyChecking=yes`, `HostKeyAlias=<fqdn>`, `UserKnownHostsFile`, `GlobalKnownHostsFile=/dev/null` and the client's key alone. Keep the options that turn off password and keyboard-interactive login.
- The SSH switch must not weaken those options in memory, including in a chained `site.yml` run. Test the options Ansible actually uses, not only the inventory text. Include connection reuse, since an open connection can hide a wrong option.
- Once a host is in both `raw` and `onboarded`, both groups set `uc_known_hosts_file`. Do not rely on the order of their names. Test that it resolves to the client's file.
- Keep the admitted address and port unless a change is explicit and checked. Today the switch prefers the node's default IPv4 address, which can be the wrong one on a machine with several interfaces.
- A changed host key stops the run. Never scan for a new key or accept it during onboarding.

#### Reruns

- Replace the `id initial` guard with a check of explicit state: the inventory stage, the node's `machine_id` and the state of its password record. Say whether a marker on the node is also needed. A marker alone never proves that a node is onboarded.
- Give a table of states: not started, password pending, password active but onboarding unfinished, onboarded but not promoted, promoted, in two stages at once, reinstalled, and restored from a snapshot. For each, say whether a run starts, resumes, does nothing or stops.
- After promotion, a run does not change the node or its password. Say how the operator checks it again, given that its entry has left `raw/admitted.yml`.
- Promotion happens only after every check passes, and an interrupted promotion can be recovered. A node that needs the operator makes the run exit with an error after its report, without hiding the results of the other nodes.

#### SSH, the firewall and Linux Mint

- `openssh_service` is set in the role's `vars/main.yml`, so inventory variables cannot override it. Set it where `10_onboard.yml` calls the role, as uc-node does:

  ```yaml
  - role: robertdebock.openssh
    vars:
      openssh_service: "{{ 'ssh' if ansible_facts['os_family'] == 'Debian' else 'sshd' }}"
  ```

  Test what the role's tasks and handlers use on Debian, Ubuntu, Linux Mint and the Red Hat family. Do not rely on an `sshd` alias left by an earlier build.
- Check `ssh.socket` as well as `ssh.service` on Ubuntu 24.04 and Linux Mint 22.3. Say which one listens, on which port, after a restart and after a reboot.
- Validate the SSH configuration before a restart, and keep the working connection open until a new one succeeds. Prove OE-SSH-03 with `sshd -T`, including its `Match` rules for `initial` and `root` from the controller's address. Do not test by making failed logins, since OpenSSH 10 penalises them. For the same reason, do not use `wait_for_connection` where the node may refuse the login.
- Before writing `10-base`, check that its port is the one in use, and that its sources include the address the node sees the controller connect from. Prove a new SSH connection after the firewall change. Say how the operator recovers at the console if it fails.
- Check how fail2ban treats the controller's connections during the run.
- On Linux Mint, also report which service keeps the time before and after `robertdebock.ntp`, and whether the clock is synchronized. Check whether any role can restart a desktop without warning. If either needs a change, propose it and wait.

Stop, list the decisions I need to make, and wait for my approval before step four.

### Step four: Implementation and offline tests

Implement only the approved design. Use stand-in hosts and roles, secrets generated in a temporary directory, and `UC_SECRETS_DIR`. Never use real secrets. At least these are tested:

- the generated password's rules, and refusal of unsafe paths, links, owners and modes, existing files, two writers at once and a different `machine_id`
- a stop at every point of the password change, and the rerun after it, including an unknown result, without a second password being generated
- a missing record as an error at every stage, with no fallback
- no password or hash in output at `-vvv`, with `--diff`, on failure or in the fact cache
- the sudo rule, the search for `NOPASSWD` and `!authenticate`, and a rule that is not uc-controller's
- strict SSH options at every play, after `add_host`, in the saved entry and in a chained run, and refusal of a changed host key
- each state in the rerun table, and several nodes with one failing
- the SSH service name for each family, in the role's tasks and handlers
- unchanged behaviour for Incus and scanned nodes, unless I approved a change

The test runner must pass with no skipped tests and every role at its pinned version. The boundary check and every playbook's `--syntax-check` must pass. Run `ansible-lint` and report new findings separately from those already on the base branch. Stop and report.

### Step five: Throwaway nodes

Stand-ins cannot prove PAM, sudo, systemd or the firewall. Before each run that changes a machine, show me the target, the command, the changes and the rollback, and wait for my go-ahead.

1. Use a disposable contract node with console access, built by uc-node. Use a virtual machine, not a container, because a container skips `ntp` and may differ in its services and firewall. Include a Debian family node.
2. Admit it, onboard it, and prove each clause and each check from the design. Then interrupt the password change at the points I choose, and recover each time.
3. Run onboarding again, and show that neither the node nor its password changes. Reboot it and check SSH, sudo, the firewall and time sync.
4. Test the approved recovery for a node restored from a snapshot.
5. Test Linux Mint 22.3 on a disposable virtual machine before any physical Mint machine. If uc-node cannot build one, stop and tell me.
6. Run normalize, and prove that become works with the node's password and strict SSH in a separate run.

Keep the full logs outside the repository, where I tell you. Stop and report.

### Step six: The physical Linux Mint desktop

This step needs its own go-ahead, after I review step five. Before it, I will name the client inventory and node, confirm console access and a tested backup of the secret files, and take a Timeshift snapshot. Remember that restoring the snapshot can bring back the batch password, but does not restore the controller's files.

1. Check, read only, the host key, `machine_id`, active password state, `ssh.service`, `ssh.socket`, firewall sources and time sync.
2. Show me the exact command and the expected changes. A limit with `-l` must also name `localhost`. `--check` is not proof for the password change, SSH or the firewall.
3. Onboard only that node after my go-ahead, then report every check.
4. Stop. Normalizing it with `-e target_group=desktops` needs another go-ahead. The family layer belongs to its own kickoff.

If SSH or sudo fails, stop. Do not retry passwords, change the firewall or repair the node without asking.

### Step seven: Records

Update `contracts.md`, the batch secrets and admission guides, the README, the ROADMAP and the `Unreleased` section of the CHANGELOG. Document node passwords, recovery, snapshot restore and retirement. Mark the 2026-11-18 kickoff as replaced, without rewriting its history. Write a session record that separates offline tests, throwaway nodes and the physical machine. List any clause that is not proved.

### Rules

- Make one commit at the end of each step, with a clear message. Steps two and three commit only the design document. Never push, merge or rebase.
- Never print, log or commit a secret, and never put one in a command line. A task that handles a secret uses `no_log: true`, and the tests check for leaks too, since `no_log` alone is not proof.
- Approval for one step or node does not cover another.
- Keep client names, real addresses, real host names and secrets out of the repository. Use the safe substitute values it already uses.
- Write documents in the house style: commas rather than em dashes, no numbers in headings, no horizontal rules, no hard line wraps in prose.
- If a check fails, do not commit. If anything surprises you, stop and ask rather than working around it.

### Done

- An admitted node can be onboarded without `NOPASSWD`, and has its own sudo password, which the controller can use at every later stage.
- An interrupted run can be recovered without guessing or losing a password.
- Strict host key checking applies to every connection, and reruns are safe.
- The SSH service name is right on Linux Mint, and SSH works after a restart and a reboot.
- Each clause is proved on throwaway nodes. The physical desktop is reported separately, or as not done.
- The documents match what was built.

## Decisions to make during the work

| Decision | Recommendation in this draft |
| :-- | :-- |
| Base branch | `handover`, decided on 2026-11-30 |
| Where a node's password lives | `nodes/<fqdn>` under the fleet secrets root, tied to the node's `machine_id` |
| Incus and scanned nodes | Keep their current behaviour explicit at first, and decide in step two |
| Separate or shared onboarding plays | Decide in step three, after the roles have been checked with become |
| When a batch file can be retired | Not until no node, and no snapshot that may be restored, still needs it |

## Changelog

| Version | Date | Change |
| :-- | :-- | :-- |
| 0.1.0 | 2026-11-30 | First draft, replacing the 2026-11-18 kickoff that was never run |
