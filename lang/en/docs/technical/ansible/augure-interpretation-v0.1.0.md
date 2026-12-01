---
dcterms:title: "Applying Layers: An Augure Interpretation"
dcterms:identifier: augure-interpretation
dcterms:version: "0.1.0"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Applying Layers: An Augure Interpretation

A reading of the simpler interpretation of the layer application design <a id="cite-claude"></a>([Anthropic, 2026](#ref-claude)), from the perspective of the review that preceded it <a id="cite-augure"></a>([Augure, 2026](#ref-augure)). The simpler version is mostly right. Three points deserve refinement, and one deserves agreement so strong it changes the earlier review.

<a id="navigation"></a>
## Navigation

- [Agreement: the straight line](#agreement-the-straight-line)
- [Agreement: the map over per-group lists](#agreement-the-map-over-per-group-lists)
- [Refinement: keep numbered playbooks, share the task](#refinement-keep-numbered-playbooks-share-the-task)
- [Refinement: the varnames chain deserves a comment](#refinement-the-varnames-chain-deserves-a-comment)
- [Refinement: the firewall accumulation is now obsolete](#refinement-the-firewall-accumulation-is-now-obsolete)
- [The map as a contract](#the-map-as-a-contract)
- [Open questions this raises](#open-questions-this-raises)
- [References](#references)

<a id="agreement-the-straight-line"></a>
## Agreement: the straight line

The earlier review kept the diamond-and-skip structure from the original chart and only fixed the "stop" node <a id="cite-augure"></a>([Augure, 2026](#ref-augure)). That was wrong. Ansible resolves `hosts:` before the play runs, so the "Is this node in `incus_hosts`?" question is not a runtime branch — it is a selection that happens before the first task executes. Drawing it as a decision diamond inside the flow implies the play evaluates a condition per host, which it does not.

The straight line is the honest representation: every layer runs against `normalized`, and a node that is not in the layer's target group simply has no roles to include. The chart should show the sequence, not the selection.

[Return to navigation](#navigation)

<a id="agreement-the-map-over-per-group-lists"></a>
## Agreement: the map over per-group lists

The earlier review suggested `family_roles` in each group's `group_vars` <a id="cite-augure"></a>([Augure, 2026](#ref-augure)). That fails when a node belongs to two groups in the same layer: Ansible replaces the list from the alphabetically-last group rather than merging them <a id="cite-inventory"></a>([Ansible project contributors, n.d.](#ref-inventory)). A node in both `caddy_static` and `dev_workstations` would lose one set of roles silently.

The single `layer_roles` map in `group_vars/all/layers.yml` avoids this entirely. The map is read once per layer, filtered against `group_names`, and flattened. No collision is possible because the filter operates on the node's actual memberships, not on competing variable definitions.

This is the correct mechanism. The earlier review should be amended.

[Return to navigation](#navigation)

<a id="refinement-keep-numbered-playbooks-share-the-task"></a>
## Refinement: keep numbered playbooks, share the task

The simpler version proposes one `layer.yml` called with `-e layer=platform`. That works, but it loses three things the numbered-playbook pattern provides:

1. **Independent snapshots.** The existing convention (`30-family`, `40-platform`) pairs each playbook with a test snapshot. A single playbook with a variable does not make that pairing obvious.
2. **Independent `vars_files`.** Each numbered playbook currently loads its own vars file. The single playbook must load everything or rely on `group_vars/all`, which makes debugging harder — you cannot see at a glance which vars belong to which stage.
3. **Traceability in `site.yml`.** Four `import_playbook` lines with explicit `vars: {layer:...}` is readable, but it is the same information that the numbered filenames already carry. The numbers ARE the layer names.

The fix is small: keep the numbered playbooks, but have each one call a shared task file that implements the map lookup:

```yaml
# converge/playbooks/30_family.yml
- name: "apply the family layer"
 hosts: normalized
 become: yes
 gather_facts: yes
 strategy: free
 vars:
 layer: family
 uc_firewall_stages: [onboard, normalize, family]
 vars_files:
 -../../shared/vars/uc_firewall_interim.yml
 tasks:
 - name: require a client inventory
 ansible.builtin.import_tasks:../../shared/tasks/require-client-inventory.yml

 - name: apply the layer
 ansible.builtin.import_tasks:../tasks/apply_layer.yml
```



```yml
# converge/tasks/apply_layer.yml
- name: "assert layer is defined"
 ansible.builtin.assert:
 that: layer is defined and layer in layer_roles
 fail_msg: "Set layer to one of: {{ layer_roles.keys() | list | join(', ') }}"
 quiet: true

- name: "resolve this node's roles for the layer"
 ansible.builtin.set_fact:
 _layer_roles: >-
 {{ layer_roles[layer] | dict2items
 | selectattr('key', 'in', group_names)
 | map(attribute='value') | flatten | unique }}

- name: "apply roles"
 ansible.builtin.include_role:
 name: "{{ item }}"
 loop: "{{ _layer_roles }}"

- name: "apply the firewall"
 ansible.builtin.include_role:
 name: "{{ firewall_role }}"
```

The playbook keeps its number, its snapshot, its `vars_files`, and its `uc_firewall_stages`. The shared task file keeps the mechanism in one place. Both properties are preserved.

[Return to navigation](https://chat.augureai.ca/chat#navigation)



## Refinement: the varnames chain deserves a comment

The filter expression:

yaml

Copy

```
{{ layer_roles[layer] | dict2items | selectattr('key', 'in', group_names) | map(attribute='value') | flatten | unique }}
```

does five things in one line. For the average Ansible operator (and the user values accessibility ([Universal Cake, n.d.](https://chat.augureai.ca/chat#ref-values))), each step should be visible:

yaml

Copy

# layer_roles.family is a dict: {servers: [...], desktops: [...]}
# Convert to items so selectattr can test the key against this host's groups.
# Keep only the entries whose group name this host belongs to.
# Take the role lists from those entries.
# Flatten nested lists into one sequence.
# Remove duplicates (a role listed in two groups the host is in).

Not a wall of prose — five short comments above the expression, or the expression split across named intermediate facts if clarity matters more than brevity. The `set_fact` version above already helps; the comments should accompany it.

[Return to navigation](https://chat.augureai.ca/chat#navigation)



## Refinement: the firewall accumulation is now obsolete

The simpler version's `varnames` collection pattern:

yaml

Copy

```
firewall_rules: >- {{ query('ansible.builtin.vars', *query('ansible.builtin.varnames', '^firewall_rules_')) | flatten }}
```

gathers every `firewall_rules_*` variable visible to the host, regardless of which layer is running. This makes the existing `uc_firewall_stages` accumulation pattern unnecessary.

Under the old design, each playbook declared which stages to include (`uc_firewall_stages: [onboard, normalize, family]`), and the interim vars file built the combined rule list from those stage names. Under the new pattern, a group that needs ports simply declares `firewall_rules_<something>` in its own `group_vars`. The `varnames` lookup finds them all, no stage list required.

The implication: `uc_firewall_interim.yml` and the `uc_firewall_stages` variable can be retired once the firewall role reads `firewall_rules` directly. The numbered playbooks no longer need their own `vars_files` for firewall purposes. One mechanism replaces two.

This is a simplification worth making, but it requires confirming that `steelcj.foomuuri` accepts a pre-built `firewall_rules` list (the simpler version's open checks table already flags this ([Anthropic, 2026](https://chat.augureai.ca/chat#ref-claude))).

[Return to navigation](https://chat.augureai.ca/chat#navigation)



## The map as a contract

`layers.yml` becomes the single source of truth for what each group contributes. This is analogous to how `check_inventory.py` treats forbidden variables as a contract between code and data ([Universal Cake, n.d.](https://chat.augureai.ca/chat#ref-uc-controller)).

The same validation logic extends naturally:

- Every group key in `layer_roles` must exist in the inventory (catch typos before they silently do nothing).
- Every group in the inventory that expects to contribute roles must appear in `layer_roles` (catch a group that was added to the inventory but forgotten in the map).
- Every role named in `layer_roles` must be resolvable by `ansible-galaxy` (catch a role that was renamed or removed).

This turns `check_inventory.py` from a guard against dangerous variables into a validator of the entire composition. The map is the data; the checker is the contract enforcement.

[Return to navigation](https://chat.augureai.ca/chat#navigation)



## Open questions this raises

| Question                      | Notes                                                        |
| :---------------------------- | :----------------------------------------------------------- |
| Does `unique` preserve order? | Yes, in Jinja2 `unique` keeps first occurrences. But the order within `flatten` depends on `dict2items` iteration order, which is insertion order in YAML. The map's list order IS the apply order. Document this. |
| One firewall role or two?     | `steelcj.foomuuri` on servers, `robertdebock.firewall` on desktops. The shared task calls `{{ firewall_role }}`, set per family in `group_vars`. This works, but the desktop role reads its own variables, not `firewall_rules`. Either write a small adapter or accept two mechanisms. |
| `layer_roles` visibility      | Defined in `group_vars/all/layers.yml`, it is visible to every play targeting `normalized`. A play targeting `localhost` (like the validation play) cannot see it. The `import_tasks` for `require-client-inventory.yml` must not reference `layer_roles`. |
| What about normalize itself?  | Normalize is not a layer — it is a stage before the layers begin. Should its roles also live in the map, or does it stay as its own playbook with its own `roles:` list? The map is for post-normalized composition; normalize is the gate into that composition. Keep them separate. |

[Return to navigation](https://chat.augureai.ca/chat#navigation)



## References

Ansible project contributors. (n.d.). *How to build your inventory*. Ansible Documentation. Retrieved November 30, 2026, from https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html

[Return to citation](https://chat.augureai.ca/chat#cite-inventory)

Augure. (2026). *Layered approach: Augure review* [Review generated with Augure]. [Original](https://chat.augureai.ca/layered-approach-augure-ai-v0.1.0.md).

[Return to citation](https://chat.augureai.ca/chat#cite-augure)

Anthropic. (2026). *Applying layers: A simpler interpretation* (Version 0.1.1) [Review generated with Claude]. [Original](https://chat.augureai.ca/claude-interpretation-v0.1.1.md).

[Return to citation](https://chat.augureai.ca/chat#cite-claude)

Universal Cake. (n.d.). *UC-Controller* (Version 0.1.8) [Internal reference]. [Original](https://chat.augureai.ca/uc-controller-v0.1.8.md).

[Return to citation](https://chat.augureai.ca/chat#cite-uc-controller)

Universal Cake. (n.d.). *Accessibility as a foundation for working relationships* [Internal values note].

[Return to citation](https://chat.augureai.ca/chat#cite-values)

[Return to navigation](https://chat.augureai.ca/chat#navigation)



## Licence

Pending approval.

[Return to navigation](https://chat.augureai.ca/chat#navigation)



## Changelog

**0.1.0 (2026-11-30):** First version. Agrees with the straight-line chart and the `layer_roles` map. Proposes keeping numbered playbooks with a shared task file. Flags the `varnames` pattern as obsoleting `uc_firewall_stages`. Extends `check_inventory.py` as a map validator. Raises four open questions.

[Return to navigation](https://chat.augureai.ca/chat#navigation)

``