

You're right — a mind map is a concept map, not a flow chart. Here's the same logic as a proper Mermaid flowchart showing the sequential dependencies and branching:

```mermaid
flowchart TD
 NORM["Normalized Node"]

 NORM --> FAM{Family?}

 %% SERVER BRANCH
 FAM -->|"server"| SF["1. Security: uc_firewall<br/>(Foomuuri)"]
 SF --> SH["2. Security: devsec.ssh_hardening"]
 SH --> SO["3. Security: devsec.os_hardening"]
 SO --> SA["4. Utility: auditd + aide<br/>(baseline AFTER hardening)"]
 SA --> SU["5. Utility: logrotate, rsyslog,<br/>sysstat, diskspace, nullmailer"]

 %% DESKTOP BRANCH
 FAM -->|"desktop"| DF["1. Security: robertdebock.firewall<br/>(ufw)"]
 DF --> DP["2. Utility: uc_privacy_defaults,<br/>uc_screen_lock, uc_browser_policies"]
 DP --> DW["3. Utility: uc_fwupd,<br/>uc_smartmontools"]

 %% INFRASTRUCTURE LAYER (optional, both families)
 SU --> INF{Needs Incus?}
 DW --> INF
 INF -->|"yes"| INC["4. Infrastructure:<br/>uc_incus"]
 INF -->|"no"| WL

 %% WORKLOAD LAYER
 INC --> WL{Workload?}

 %% Server workloads
 WL -->|"static site"| CADDY["5. uc_caddy"]
 CADDY --> BK["6. roles-ansible.restic<br/>(backups)"]

 WL -->|"container host only"| DONE_S["Done.<br/>Containers are new raw nodes."]

 %% Desktop workloads
 WL -->|"dev workstation"| DEV["5. Dev tools:<br/>git, code, npm, buildtools"]
 DEV --> DONE_D["Done."]

 %% Recursion
 DONE_S -.->|"provision container"| RECURSE["Container = new raw node"]
 RECURSE -.-> NORM

 %% Styling
 classDef security fill:#2d3748,color:#fff,stroke:#4a5568
 classDef utility fill:#1a365d,color:#fff,stroke:#2b6cb0
 classDef infra fill:#22543d,color:#fff,stroke:#276749
 classDef workload fill:#44337a,color:#fff,stroke:#553c9a
 classDef norm fill:#744210,color:#fff,stroke:#975a16
 classDef recurse fill:#1a202c,color:#a0aec0,stroke:#4a5568,stroke-dasharray:5 5

 class SF,SH,SO,DF security
 class SA,SU,DP,DW utility
 class INC infra
 class CADDY,BK,DEV,DONE_S,DONE_D workload
 class NORM norm
 class RECURSE recurse
```

## What this shows that the mind map didn't

**Arrows = dependencies.** You can't do SSH hardening before the firewall (locked out). You can't run AIDE before hardening (wrong baseline). You can't run Caddy before the firewall opens port 443.

**The dotted recursion line** shows the loop: an Incus host provisions a container, the container enters the pipeline as a raw node, normalize skips the container-incompatible roles (SELinux, auditd, kernel modules), and it gets its own specialize step — which might be just `uc_caddy` with no security layer because the host already provided it.

**The diamond nodes** are decision points, not actions. Family is determined by inventory group. "Needs Incus?" and "Workload?" are determined by which `specialize_role` you pass.

## The key insight for your role design

The flow chart confirms that `uc_server_baseline` and `uc_desktop_baseline` should be **wrapper roles** that `include_role` the sequence in order. Then a node that needs Incus gets:

```yaml
# Host with Incus running Caddy containers
specialize_role: uc_server_baseline # security + utility
# then a second pass or a chained role:
# uc_incus # infrastructure
# (containers get their own specialize: uc_caddy only)
```

Each wrapper is thin — it just calls the sub-roles in the order the arrows demand. The order IS the logic, and putting it in one place (the wrapper) means you never get the sequence wrong in a playbook.