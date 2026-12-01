# layered approach augure ai

## 1. Add a section: "How layers select roles"

This is the biggest gap. The document says "each layer is one playbook that targets that layer's groups" but doesn't show *how* a playbook picks up different roles for different families within the same layer. Concretely:

```yaml
# 30_family.yml
- name: family baseline
 hosts: servers:desktops
 become: yes
 gather_facts: yes
 tasks:
 - name: apply the server family baseline
 ansible.builtin.include_role:
 name: uc_server_baseline
 when: "'servers' in group_names"

 - name: apply the desktop family baseline
 ansible.builtin.include_role:
 name: uc_desktop_baseline
 when: "'desktops' in group_names"
```

Or alternatively, push the role list into `group_vars`:

```yaml
# normalized/<env>/group_vars/servers.yml
family_roles: [uc_server_baseline]

# normalized/<env>/group_vars/desktops.yml
family_roles: [uc_desktop_baseline]
```

```yaml
# 30_family.yml
- name: family baseline
 hosts: servers:desktops
 become: yes
 tasks:
 - name: apply family roles
 ansible.builtin.include_role:
 name: "{{ item }}"
 loop: "{{ family_roles }}"
```

The second pattern is more elegant and consistent with how `uc_firewall_stages` already works. Pick one and show it. This replaces the `specialize_role` assertion mechanism entirely.

## 2. Rename the layers to match the playbook numbers

Currently the document mixes "Layer 1, 2, 3, 4" with playbook numbers "30, 40, 50, 60." These are two different numbering systems doing the same job. Collapse them:

| Playbook             | Name        | Targets                                  |
| -------------------- | ----------- | ---------------------------------------- |
| `10_onboard.yml`     | Onboard     | `raw`                                    |
| `20_normalize.yml`   | Normalize   | `onboarded` → `normalized`               |
| `30_family.yml`      | Family      | `servers:desktops` (within `normalized`) |
| `40_platform.yml`    | Platform    | `incus_hosts` (within `normalized`)      |
| `50_application.yml` | Application | group per goal                           |
| `60_protect.yml`     | Protection  | `backed_up`                              |

Call them by their playbook number in the prose. "Layer 3: Application" becomes "the Application stage" or "stage 50." One name, not two.

## 3. Add a section: "Skip and compose"

The document mentions the Caddy host skips Platform, but doesn't state the general rule. Add it explicitly:

> A node participates in a stage only if it belongs to the group that stage targets. Skipping is not a special case — it is the default. A node that is in `servers` and `caddy_static` but not in `incus_hosts` simply isn't touched by `40_platform.yml`. No flag, no variable, no conditional inside the playbook.

And the converse — compose:

> A node that is in `servers`, `incus_hosts`, and `caddy_static` passes through all four stages. Each stage contributes its roles to the node's final configuration. No stage knows about the others; the grouping is the only coupling.

This makes the mechanism obvious: **groups are the API between stages.**

## 4. Connect the firewall stage pattern to the layer names

The existing `uc_firewall_interim.yml` already uses stage names (`onboard`, `normalize`, `specialize`). The document introduces four new stages but doesn't reconcile them. The `specialize` stage needs to split into `family`, `platform`, `application` (or stay as one `specialize` stage that all three feed into — decide which).

I'd recommend keeping one firewall stage per playbook, matching the playbook names:

```yaml
# group_vars structure
firewall_onboard_ssh # 10_onboard.yml
firewall_normalize_services # 20_normalize.yml
firewall_family_services # 30_family.yml (management ports, ssh)
firewall_platform_services # 40_platform.yml (incus bridge)
firewall_application_services # 50_application.yml (80, 443 for caddy)
```

Each playbook sets `uc_firewall_stages` to include all stages up to and including its own. The vars accumulate through the chain, so by the time `50_application.yml` runs, the firewall has rules from every stage.

## 5. Add a section: "Re-entry and addition"

What happens when a node gains a new role later? A dev workstation gets Incus added six months from now:

> Adding `incus_hosts` to a node's group membership and re-running `40_platform.yml` converges the new layer without touching the others. Each stage is idempotent on its own. A node can enter or leave any group at any time, and the next run of that stage's playbook reflects the change.

This is a strength of the layered approach that the document should make explicit.

## 6. Tighten the Open Points

Two of the four open points are actually **decisions**, not unknowns:

| Current                   | Suggested                                                    |
| ------------------------- | ------------------------------------------------------------ |
| "Family known at onboard" | **Decision:** the `servers` or `desktops` group is assigned at admission time in `candidates.yml`, before the first `10_onboard.yml` run. This is already how `target_group` works in `20_normalize.yml`. |
| "SSH ownership"           | **Decision:** `devsec.ssh_hardening` replaces `robertdebock.openssh` in onboard. One role owns `sshd_config`. The open question is whether to test DevSec's role in dev before switching, or switch now and test in dev. |

The other two (time sync on Mint, existing Incus detection) are genuine unknowns. Keep them as open points.

## 7. Minor structural changes

- The flowchart's `norm` node lists normalize roles but the document's normalize section is a table. They should match. The chart says "hostname, ca_certificates, auto_update, apt_autostart, time sync, selinux" — the table says the same minus `umask` (which the chart omits). Add it or remove it from both.
- The chart shows `srv1 -->|no platform layer| srv3` which implies the Caddy host has a special skip edge. It doesn't — it's just not in `incus_hosts`. Consider removing the label or rewording it to "not in incus_hosts."
- The `uc_firewall` reference in the old `30_specialize.yml` is gone from the new design, but the document doesn't explicitly say "the firewall is now applied within each stage's playbook, not as a separate trailing task." Worth one sentence.

## Summary of changes

| Change                                     | Why                                              |
| ------------------------------------------ | ------------------------------------------------ |
| Add "How layers select roles" with code    | The mechanism is the whole point of the document |
| Collapse layer numbers into playbook names | One vocabulary, less confusion                   |
| Add "Skip and compose"                     | Makes groups-as-API explicit                     |
| Connect firewall stages to playbook stages | The existing pattern extends cleanly; show it    |
| Add "Re-entry and addition"                | A key benefit that's currently invisible         |
| Convert two open points to decisions       | They're answered by the design itself            |
| Sync the chart with the tables             | Small inconsistencies erode trust                |