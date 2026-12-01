---
dcterms:title: "Applying Layers: A Simpler Interpretation"
dcterms:identifier: claude-interpretation
dcterms:version: "0.1.1"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Applying Layers: A Simpler Interpretation

A rework of the review of the layer application chart <a id="cite-review"></a>([OpenAI, 2026](#ref-review)), aimed at the smallest design that still does the job. The chart and the role mechanism belong to the layered approach document <a id="cite-layered"></a>([Universal Cake, 2026](#ref-layered)). The mechanism below was tested on 2026-11-30 with `ansible-core` 2.22.1, test hosts on the local connection and stand-in roles that only print their names.

In this document, a stage is a lifecycle step before a node is normalized (onboard, normalize), and a layer is one of the four steps after it (family, platform, application, protect).

<a id="navigation"></a>
## Navigation

- [Summary](#summary)
- [Where this version differs](#where-this-version-differs)
- [Revised chart](#revised-chart)
- [One map for every layer](#one-map-for-every-layer)
- [Firewall rules by group](#firewall-rules-by-group)
- [Exactly one family](#exactly-one-family)
- [Leaving a group](#leaving-a-group)
- [Turning the layered document into a design](#turning-the-layered-document-into-a-design)
- [Open checks](#open-checks)
- [References](#references)

<a id="summary"></a>
## Summary

Three changes keep the design small:

- Draw the layers as a straight line. Ansible picks a play's hosts before the play runs, so there is no branch inside the flow to draw.
- Keep every layer's roles in one map, keyed by group. A group's own `group_vars` file cannot hold the role list, because a node in two groups keeps only one of the lists.
- Collect firewall rules by name. Any variable whose name starts with `firewall_rules_` joins the node's firewall, so there is no list of layers to keep in step.

Two rules hold it together: every normalized node is in exactly one family, and layers add but never remove.

[Return to navigation](#navigation)

<a id="where-this-version-differs"></a>
## Where this version differs

| Point | The review | This version |
|---|---|---|
| The "stop" node | Remove it and send the "no" answer to the next question | Remove it, and the first question with it. Every normalized node has a family, so the family layer always applies. Normalize enforces this (see [Exactly one family](#exactly-one-family)). |
| Accumulation | Label each edge with the layers applied so far | The top to bottom order already says this. One sentence under the chart replaces four labels. |
| Re-entry edge | Point it at the first stage | Drop it. "Rerun the layer for the new group" is one sentence, and an edge to one layer is always either too specific or too general. |
| Companion chart | Add a second diagram of the two example paths | The path table under the chart shows the same thing with less to read. |
| Role lists | A `family_roles` list in each group's `group_vars` | One map for all layers. Per-group lists fail when a node is in two groups of the same layer. |
| Firewall | One variable per stage, each playbook combining every stage up to its own | One variable per group, collected by name prefix. |
| Protect layer firewall | Adds `firewall_protect_services` | Not needed. The protect layer opens no ports. |
| Sections 1 to 7 | Merge them into the design as prose | Agreed, with the mapping in [Turning the layered document into a design](#turning-the-layered-document-into-a-design). |

[Return to navigation](#navigation)

<a id="revised-chart"></a>
## Revised chart

Each layer lists its groups and the roles each group brings. A node gets only the lines for the groups it belongs to.

```mermaid
---
title: "Applying Layers to a Normalized Node"
config:
  theme: dark
  flowchart:
    curve: basis
    nodeSpacing: 40
    rankSpacing: 40
---
flowchart TB
  start(["Normalized node"])
  s30("Family<br/>servers: uc_server_baseline<br/>desktops: uc_desktop_baseline")
  s40("Platform<br/>incus_hosts: uc_incus")
  s50("Application<br/>caddy_static: uc_caddy, uc_static_site<br/>dev_workstations: git, code, buildtools")
  s60("Protect<br/>backed_up: restic, uc_restore_test")
  done(["Configured node"])

  start --> s30 --> s40 --> s50 --> s60 --> done

  classDef normal fill:#25263a,stroke:#6366f1,stroke-width:2px,color:#a5b4fc
  classDef family fill:#1c2b26,stroke:#10b981,stroke-width:2px,color:#6ee7b7
  classDef platform fill:#332a1c,stroke:#f59e0b,stroke-width:2px,color:#fcd34d
  classDef app fill:#352222,stroke:#ef4444,stroke-width:2px,color:#fca5a5
  classDef protect fill:#2a2233,stroke:#a855f7,stroke-width:2px,color:#d8b4fe
  classDef goal fill:#1f2937,stroke:#e5e7eb,stroke-width:2px,color:#f9fafb

  class start normal
  class s30 family
  class s40 platform
  class s50 app
  class s60 protect
  class done goal
```

Each layer builds on the ones above it. A layer with no line for a node leaves that node alone, which is how a node skips a layer. A node in several groups of one layer gets all of their roles, which is how goals compose. When a node joins a group, rerun that group's layer. Leaving a group works differently (see [Leaving a group](#leaving-a-group)).

| Node | Groups | Layers that change it |
|---|---|---|
| web01, the Caddy static site host | `servers`, `caddy_static`, `backed_up` | Family, application, protect |
| dev01, the developer workstation | `desktops`, `incus_hosts`, `dev_workstations`, `backed_up` | All four |

[Return to navigation](#navigation)

<a id="one-map-for-every-layer"></a>
## One map for every layer

### The map

The whole composition lives in one file. Reading it answers "which roles does each group bring, and in which layer?"

```yaml
# inventories/normalized/<env>/group_vars/all/layers.yml
layer_roles:
  family:
    servers: [uc_server_baseline]
    desktops: [uc_desktop_baseline]
  platform:
    incus_hosts: [uc_incus]
  application:
    caddy_static: [uc_caddy, uc_static_site]
    dev_workstations: [robertdebock.git, robertdebock.code, robertdebock.buildtools]
  protect:
    backed_up: [roles-ansible.restic, uc_restore_test]
```

### Wrapper roles only where needed

The family entries name wrapper roles, and the other layers name roles directly. A wrapper is worth writing only when the roles inside it need a fixed order or a condition the map cannot express. The server and desktop baselines need both: `auditd` is skipped in containers, `selinux` runs only on the Red Hat family, and `aide` must record its baseline after hardening. Everywhere else, listing roles directly keeps the map the one place to read.

### One playbook for every layer

A single playbook applies any layer. It picks the map entries for the groups the node is in, includes those roles in order, then applies the firewall for the node's family.

```yaml
# converge/playbooks/layer.yml
- name: "apply the {{ layer }} layer"
  hosts: normalized
  gather_facts: true
  vars:
    layer_role_list: >-
      {{ layer_roles[layer] | dict2items
         | selectattr('key', 'in', group_names)
         | map(attribute='value') | flatten | unique }}
  tasks:
    - name: "{{ layer }} roles for this node"
      ansible.builtin.include_role:
        name: "{{ item }}"
      loop: "{{ layer_role_list }}"

    # firewall_role is set per family: steelcj.foomuuri for servers,
    # robertdebock.firewall for desktops.
    - name: apply the firewall rules of every group this node is in
      ansible.builtin.include_role:
        name: "{{ firewall_role }}"
```

`site.yml` runs the layers in order, and one layer is rerun with `-e layer=platform`.

```yaml
# site.yml (after the onboard and normalize imports)
- import_playbook: converge/playbooks/layer.yml
  vars: {layer: family}
- import_playbook: converge/playbooks/layer.yml
  vars: {layer: platform}
- import_playbook: converge/playbooks/layer.yml
  vars: {layer: application}
- import_playbook: converge/playbooks/layer.yml
  vars: {layer: protect}
```

The numbers stay in the Incus test snapshots: `30-family`, `40-platform`, `50-application` and `60-protect`, after `10-onboarded` and `20-normalized`.

In the test, a host in both `caddy_static` and `dev_workstations` received all four application roles, and the platform layer changed only the host in `incus_hosts`. Because the playbook targets `normalized`, every layer gathers facts on every normalized node, including nodes it then leaves alone. That cost is small at the current scale.

### Why not a list in each group's `group_vars`

When a host is in two groups at the same level, Ansible takes a shared variable from the group it loads last, alphabetically by default <a id="cite-inventory"></a>([Ansible project contributors, n.d.-a](#ref-inventory)). Lists are replaced, not joined. In the test, a host in `caddy_static` and `dev_workstations`, each setting `application_roles`, ended up with only the `dev_workstations` list, so Caddy would never have been installed.

[Return to navigation](#navigation)

<a id="firewall-rules-by-group"></a>
## Firewall rules by group

Each group that needs ports declares them in its own `group_vars`, under a name that starts with `firewall_rules_`. The existing `firewall_rules_onboard` and `firewall_rules_normalize` already follow this pattern.

```yaml
# inventories/normalized/<env>/group_vars/caddy_static/firewall.yml
firewall_rules_caddy_static:
  - name: http
    port: 80
  - name: https
    port: 443
```

The `varnames` lookup finds every variable visible to the host whose name matches a pattern <a id="cite-varnames"></a>([Ansible project contributors, n.d.-b](#ref-varnames)), so one expression gathers the rules from all of the node's groups. It is defined once, for every layer to use.

```yaml
# inventories/normalized/<env>/group_vars/all/firewall.yml
firewall_rules: >-
  {{ query('ansible.builtin.vars',
           *query('ansible.builtin.varnames', '^firewall_rules_')) | flatten }}
```

In the test, defined this way, the Caddy host collected the SSH, HTTP and HTTPS rules, and the Incus host collected SSH and its bridge rule, with no list of layers anywhere.

[Return to navigation](#navigation)

<a id="exactly-one-family"></a>
## Exactly one family

The chart starts with the family layer and no question, so a node that reaches it must already be in `servers` or `desktops`, and not both. The family is assigned at admission. Normalize checks it before promoting the node, so a node without a family stops there, before any layer runs.

```yaml
# converge/playbooks/20_normalize.yml, in the validation play before promotion
- name: require exactly one family
  ansible.builtin.assert:
    that:
      - group_names | intersect(['servers', 'desktops']) | length == 1
    fail_msg: >-
      {{ inventory_hostname }} must be in exactly one of servers or desktops
      before it is normalized.
    quiet: true
```

In the test, the check passed for nodes with one family and failed for a node with none and a node with both.

[Return to navigation](#navigation)

<a id="leaving-a-group"></a>
## Leaving a group

Layers add, they never remove. When a node leaves a group, rerunning the layer does not uninstall that group's roles: the map no longer lists them for the node, so nothing touches them again. The firewall is the one exception, if the firewall role writes the complete rule set on each run: the group's rules are no longer collected, so its ports close.

Writing removal tasks for every role is not worth the effort. To take a layer away, rebuild instead:

- **Test nodes:** restore the snapshot of the layer below, change the groups, and rerun the layers above it.
- **Other nodes:** create the node again through uc-node and take it through the pipeline with its new groups.

[Return to navigation](#navigation)

<a id="turning-the-layered-document-into-a-design"></a>
## Turning the layered document into a design

The layered approach document still reads as a list of suggestions. Folding them in gives a short design.

| Section now | In the design |
|---|---|
| 1, how layers select roles | The map and the playbook above |
| 2, rename the layers | Done: the layers are called family, platform, application and protect everywhere. Delete the section. |
| 3, skip and compose | The paragraph under the chart |
| 4, firewall stages | The firewall rules by group section |
| 5, re-entry and addition | The paragraph under the chart for joining a group, and the leaving a group section |
| 6, open points | Record the family-at-admission decision, with the check from the exactly one family section. Keep SSH ownership open until `devsec.hardening.ssh_hardening` has been tested in dev, and keep time sync on Mint 22.3 and existing Incus detection as open points. |
| 7, minor changes | Covered by the revised chart. Delete the section. |

[Return to navigation](#navigation)

<a id="open-checks"></a>
## Open checks

| Check | Why it matters |
|---|---|
| `steelcj.foomuuri` reads `firewall_rules` | `uc_firewall` did, and the collected list depends on that name. |
| The firewall role writes the full rule set | Ports of a group the node has left close only if every run replaces all rules. |
| Desktop firewall format | `robertdebock.firewall` reads its own variables, not `firewall_rules`, so desktop rules need converting, or a small ufw role that reads `firewall_rules`. |
| When ports open | A node's ports open as soon as it joins a group, which can be before its service is installed. Nothing is listening yet, so little is exposed. If that still matters, apply the firewall only in the application layer. |
| The restic role's installed name | Use the name that `ansible-galaxy` installs it under in the map. |
| Real nodes | Everything here was tested with stand-in roles. The next test is `deb13` and `ubu2404` from their `20-normalized` snapshots. |

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-inventory"></a>
Ansible project contributors. (n.d.-a). *How to build your inventory*. Ansible Documentation. Retrieved November 30, 2026, from https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html

[Return to citation](#cite-inventory)

<a id="ref-varnames"></a>
Ansible project contributors. (n.d.-b). *ansible.builtin.varnames lookup: Lookup matching variable names*. Ansible Documentation. Retrieved November 30, 2026, from https://docs.ansible.com/ansible/latest/collections/ansible/builtin/varnames_lookup.html

[Return to citation](#cite-varnames)

<a id="ref-review"></a>
OpenAI. (2026). *What the current chart shows well* [Review generated with ChatGPT]. [Original](What_the_current_chart_shows_well.md).

[Return to citation](#cite-review)

<a id="ref-layered"></a>
Universal Cake. (2026). *Layered approach augure ai* [Internal draft]. [Original](layered-approach-augure-ai.md).

[Return to citation](#cite-layered)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.1 (2026-11-30):** Identifier renamed to `claude-interpretation` to match the file name. Stage and layer now mean different things. Added the exactly one family check, the leaving a group section, when to use wrapper roles, the firewall step in the layer playbook, the shared `firewall_rules` definition, the snapshot names and an open checks table, which takes in the firewall points from 0.1.0.

**0.1.0 (2026-11-30):** First version. A straight-line layer chart, one map of roles per group for every layer, one generic layer playbook, and firewall rules collected by name, each tested with `ansible-core` 2.22.1.

[Return to navigation](#navigation)
