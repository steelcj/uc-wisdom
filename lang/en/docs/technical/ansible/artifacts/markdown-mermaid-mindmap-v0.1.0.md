The mind map below now parses in Mermaid. I checked it with the Mermaid parser, and it builds the tree you intended: one root, four branches, then the families and the roles under them.

```mermaid
mindmap
  root((Normalized Node))
    security["1. Platform Security"]
      sec_server["Server family"]
        sec_s1["steelcj.foomuuri (Foomuuri)"]
        sec_s2["devsec.ssh_hardening"]
        sec_s3["devsec.os_hardening"]
      sec_desktop["Desktop family"]
        sec_d1["robertdebock.firewall (ufw)"]
        sec_d2["ssh_hardening (optional)"]
        sec_d3["no os_hardening"]
    utility["2. Platform Utility"]
      util_server["Server family"]
        util_s1["auditd + aide"]
        util_s2["logrotate + rsyslog"]
        util_s3["sysstat + diskspace"]
        util_s4["nullmailer + logwatch"]
      util_desktop["Desktop family"]
        util_d1["uc_privacy_defaults"]
        util_d2["uc_screen_lock"]
        util_d3["uc_browser_policies"]
        util_d4["uc_fwupd + uc_smartmontools"]
    infra["3. Infrastructure (optional)"]
      incus["uc_incus"]
        incus1["Btrfs storage pool"]
        incus2["Bridge network"]
        incus3["Default profile"]
    workload["4. Workload (terminal)"]
      work_server["Server leaves"]
        work_s1["uc_caddy then backups"]
        work_s2["Incus containers (recursive)"]
      work_desktop["Desktop leaves"]
        work_d1["Dev tools"]
        work_d2["Incus dev containers (recursive)"]
```

There were two problems:

- **Indentation:** every line was at the same depth. A Mermaid mind map gets its structure only from indentation, so each level here is now 2 spaces deeper than its parent.
- **Bare text:** text like `uc_firewall (Foomuuri)` can be misread, because a bracket starts a node shape in Mermaid. Each node now has an ID with its text in quoted square brackets, such as `sec_s1["..."]`. That keeps the brackets, `+` signs and numbers as plain text.

I made one content change: `uc_firewall` is now `steelcj.foomuuri`, its released name.

The chart still puts `ssh_hardening` in both security families. The review argues SSH should have a single owner in onboard, so you may want to take it out of both branches.
