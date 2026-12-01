Yes. A Mermaid mind map can't be laid out like that, because it always spreads out from a central root. The look in your screenshot is a left-to-right flowchart. It has rounded nodes, curved lines without arrowheads, a dark theme and one colour per branch. I checked the source below with the Mermaid parser: it parses, and each of the 32 lines gets its branch colour.

```mermaid
---
title: "Normalized → Specialized: Process Layers"
config:
  theme: dark
  flowchart:
    curve: basis
    nodeSpacing: 14
    rankSpacing: 70
---
flowchart LR
  root("Normalized Node")

  %% Root edges first, so their link numbers are 0 to 3
  root --- security
  root --- utility
  root --- infra
  root --- workload

  security("1. Platform Security")
  security --- sec_server
  security --- sec_desktop
  sec_server("Server family")
  sec_server --- sec_s1("steelcj.foomuuri (Foomuuri)")
  sec_server --- sec_s2("devsec.ssh_hardening")
  sec_server --- sec_s3("devsec.os_hardening")
  sec_desktop("Desktop family")
  sec_desktop --- sec_d1("robertdebock.firewall (ufw)")
  sec_desktop --- sec_d2("ssh_hardening (optional)")
  sec_desktop --- sec_d3("no os_hardening")

  utility("2. Platform Utility")
  utility --- util_server
  utility --- util_desktop
  util_server("Server family")
  util_server --- util_s1("auditd + aide")
  util_server --- util_s2("logrotate + rsyslog")
  util_server --- util_s3("sysstat + diskspace")
  util_server --- util_s4("nullmailer + logwatch")
  util_desktop("Desktop family")
  util_desktop --- util_d1("uc_privacy_defaults")
  util_desktop --- util_d2("uc_screen_lock")
  util_desktop --- util_d3("uc_browser_policies")
  util_desktop --- util_d4("uc_fwupd + uc_smartmontools")

  infra("3. Infrastructure (optional)")
  infra --- incus("uc_incus")
  incus --- incus1("Btrfs storage pool")
  incus --- incus2("Bridge network")
  incus --- incus3("Default profile")

  workload("4. Workload (terminal)")
  workload --- work_server
  workload --- work_desktop
  work_server("Server leaves")
  work_server --- work_s1("uc_caddy then backups")
  work_server --- work_s2("Incus containers (recursive)")
  work_desktop("Desktop leaves")
  work_desktop --- work_d1("Dev tools")
  work_desktop --- work_d2("Incus dev containers (recursive)")

  classDef rootNode fill:#25263a,stroke:#6366f1,stroke-width:2px,color:#818cf8
  classDef security fill:#25263a,stroke:#6366f1,stroke-width:2px,color:#818cf8
  classDef utility fill:#1c2b26,stroke:#10b981,stroke-width:2px,color:#34d399
  classDef infra fill:#332a1c,stroke:#f59e0b,stroke-width:2px,color:#fbbf24
  classDef workload fill:#352222,stroke:#ef4444,stroke-width:2px,color:#f87171

  class root rootNode
  class security,sec_server,sec_desktop,sec_s1,sec_s2,sec_s3,sec_d1,sec_d2,sec_d3 security
  class utility,util_server,util_desktop,util_s1,util_s2,util_s3,util_s4,util_d1,util_d2,util_d3,util_d4 utility
  class infra,incus,incus1,incus2,incus3 infra
  class workload,work_server,work_desktop,work_s1,work_s2,work_d1,work_d2 workload

  %% Edge colours, by link number in the order the links are written above
  linkStyle 0,4,5,6,7,8,9,10,11 stroke:#4f46e5,stroke-width:2px
  linkStyle 1,12,13,14,15,16,17,18,19,20,21 stroke:#047857,stroke-width:2px
  linkStyle 2,22,23,24,25 stroke:#b45309,stroke-width:2px
  linkStyle 3,26,27,28,29,30,31 stroke:#b91c1c,stroke-width:2px
```

- **Labels aren't cut off:** each node grows to fit its full text.
- **Line colours depend on order:** `linkStyle` colours a line by its position in the order the lines are written. If you add or move a line, renumber the four `linkStyle` lines. Node colours come from the `class` lines, so they don't change.
- **Mermaid version:** the `config:` block at the top needs Mermaid 10.5 or later, which GitHub has. In an older renderer, delete that block and put `%%{init: {"theme": "dark", "flowchart": {"curve": "basis"}}}%%` on the first line instead.
