---
dcterms:title: "Applying Layers: A Simpler Interpretation"
dcterms:identifier: chatgtp-interpretation
dcterms:version: "0.1.0"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Applying Layers: A Simpler Interpretation

A rework of the review of the layer application chart <a id="cite-review"></a>([OpenAI, 2026](#ref-review)), aimed at the smallest design that still does the job. The chart and the role mechanism belong to the layered approach document <a id="cite-layered"></a>([Universal Cake, 2026](#ref-layered)). The mechanism below was tested on 2026-11-30 with `ansible-core` 2.22.1, three test hosts and stand-in roles that only print their names.

<a id="navigation"></a>
## Navigation

- [Summary](#summary)
- [Where this version differs](#where-this-version-differs)
- [Revised chart](#revised-chart)
- [One map for every layer](#one-map-for-every-layer)
- [Firewall rules by group](#firewall-rules-by-group)
- [Turning the layered document into a design](#turning-the-layered-document-into-a-design)
- [References](#references)

<a id="summary"></a>
## Summary

Three changes keep the design small:

- Draw the stages as a straight line. Ansible picks a play's hosts before the play runs, so there is no branch inside the flow to draw.
- Keep every layer's roles in one map, keyed by group. A group's own `group_vars` file cannot hold the role list, because a node in two groups keeps only one of the lists.
- Collect firewall rules by name. Any variable whose name starts with `firewall_rules_` joins the node's firewall, so there is no list of stages to keep in step.

[Return to navigation](#navigation)

<a id="where-this-version-differs"></a>
## Where this version differs

| Point | The review | This version |
|---|---|---|
| The "stop" node | Remove it and send the "no" answer to the next question | Remove it, and the first question with it. Every normalized node has a family, so the family stage always applies. |
| Accumulation | Label each edge with the layers applied so far | The top to bottom order already says this. One sentence under the chart replaces four labels. |
| Re-entry edge | Point it at the first stage | Drop it. "Rerun the stage for the new group" is one sentence, and an edge to one stage is always either too specific or too general. |
| Companion chart | Add a second diagram of the two example paths | The path table under the chart shows the same thing with less to read. |
| Role lists | A `family_roles` list in each group's `group_vars` | One map for all layers. Per-group lists fail when a node is in two groups of the same layer. |
| Firewall | One variable per stage, each playbook combining every stage up to its own | One variable per group, collected by name prefix. |
| Protect layer firewall | Adds `firewall_protect_services` | Not needed. The protect layer opens no ports. |
| Sections 1 to 7 | Merge them into the design as prose | Agreed, with the mapping in the last section. |

[Return to navigation](#navigation)

<a id="revised-chart"></a>
## Revised chart

Each stage lists its groups and the roles each group brings. A node gets only the lines for the groups it belongs to.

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

Each stage builds on the ones above it. A stage with no line for a node leaves that node alone, which is how a node skips a layer. A node in several groups of one stage gets all of their roles, which is how goals compose. When a node joins or leaves a group, rerun the stage that group belongs to.

| Node | Groups | Stages that change it |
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

### One playbook for every layer

A single playbook applies any layer. It picks the map entries for the groups the node is in and includes those roles in order.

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

The `varnames` lookup finds every variable visible to the host whose name matches a pattern <a id="cite-varnames"></a>([Ansible project contributors, n.d.-b](#ref-varnames)), so one expression gathers the rules from all of the node's groups.

```yaml
firewall_rules: >-
  {{ query('ansible.builtin.vars',
           *query('ansible.builtin.varnames', '^firewall_rules_')) | flatten }}
```

In the test, the Caddy host collected the SSH, HTTP and HTTPS rules, and the Incus host collected SSH and its bridge rule, with no stage list anywhere. Two points to check before adopting it:

- **Variable name:** confirm that `steelcj.foomuuri` reads `firewall_rules`, as `uc_firewall` did.
- **When ports open:** a node's ports open as soon as it joins a group, which can be before its service is installed. Nothing is listening yet, so little is exposed. If that still matters, apply the firewall only at the end of the application layer.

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
| 5, re-entry and addition | The last sentence of that paragraph |
| 6, open points | Record the family-at-admission decision in the body. Keep SSH ownership open until `devsec.hardening.ssh_hardening` has been tested in dev, and keep time sync on Mint 22.3 and existing Incus detection as open points. |
| 7, minor changes | Covered by the revised chart. Delete the section. |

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

**0.1.0 (2026-11-30):** First version. A straight-line layer chart, one map of roles per group for every layer, one generic layer playbook, and firewall rules collected by name, each tested with `ansible-core` 2.22.1.

[Return to navigation](#navigation)
