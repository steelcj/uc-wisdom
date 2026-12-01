

## The ordering logic

The sequence within each branch isn't arbitrary — each step depends on the one before it:

| Step | Why it's here, not earlier |
|---|---|
| **Firewall first** | SSH hardening may change ports or close access. Without the firewall already permitting what you need, you lock yourself out mid-play. |
| **SSH hardening second** | `os_hardening` touches PAM and login configs. If SSH breaks during that step, you're stuck outside a hardened box. Harden SSH, verify you can reconnect, then harden the rest. |
| **OS hardening third** | Must come after SSH is proven. Also: AIDE records the file baseline. If you run it before hardening, your baseline is the unhardened state. |
| **Audit/integrity after hardening** | Same reason. The baseline you record should be the hardened state. |
| **Logging/monitoring anytime after services** | Needs something to observe. Can run parallel to hardening technically, but logically it's "now that the box is secure, watch it." |
| **Incus after platform is stable** | A broken host means broken containers. The container runtime inherits the host's problems. |
| **Workload/application last** | You can't serve traffic or develop in containers before the substrate works. |
| **Backups after workload** | A backup of an empty server proves nothing. Configure after there's data worth saving. |

## The four test targets reveal a pattern

| Target | Path |
|---|---|
| Caddy server (VM/bare) | Security(server) → Utility(server) → **Caddy** → Backups |
| Dev workstation (VM/bare) | Security(desktop) → Utility(desktop) → **Dev tools** |
| Incus host server | Security(server) → Utility(server) → **Incus** → *(containers are separate nodes)* |
| Incus host workstation | Security(desktop) → Utility(desktop) → **Dev tools** → **Incus** → *(dev containers)* |

Two observations from testing these four:

**Incus is a substrate, not a leaf.** The containers it hosts are their own nodes, potentially going through their own normalize→specialize cycle. Your normalize already handles this (the `container_types` conditional skips SELinux, auditd, etc. inside containers). So the flow chart is recursive: an Incus host specializes into a container platform, and the containers it creates become new raw nodes.

**Dev tools come before Incus on a workstation, but after Incus on a server.** On a server, Incus IS the workload — there's nothing "above" it except containers. On a workstation, you need git and an editor on the host itself to manage the host and write the things you put into containers. The ordering reflects purpose: the server's job is to host containers; the workstation's job is to develop, and containers are a tool for that.

## Flow chart

```skill:mindmap
{
 "title": "Normalized → Specialized: Process Layers",
 "root": {
 "label": "Normalized Node",
 "children": [
 {
 "label": "1. Platform Security (mandatory)",
 "children": [
 {
 "label": "Server family",
 "children": [
 { "label": "uc_firewall (Foomuuri)" },
 { "label": "devsec.ssh_hardening" },
 { "label": "devsec.os_hardening" }
 ]
 },
 {
 "label": "Desktop family",
 "children": [
 { "label": "robertdebock.firewall (ufw)" },
 { "label": "ssh_hardening (optional)" },
 { "label": "(no os_hardening)" }
 ]
 }
 ]
 },
 {
 "label": "2. Platform Utility (mandatory)",
 "children": [
 {
 "label": "Server family",
 "children": [
 { "label": "auditd + aide (post-hardening baseline)" },
 { "label": "logrotate + rsyslog" },
 { "label": "sysstat + diskspace" },
 { "label": "nullmailer + logwatch" }
 ]
 },
 {
 "label": "Desktop family",
 "children": [
 { "label": "uc_privacy_defaults" },
 { "label": "uc_screen_lock" },
 { "label": "uc_browser_policies" },
 { "label": "uc_fwupd + uc_smartmontools" }
 ]
 }
 ]
 },
 {
 "label": "3. Infrastructure (optional)",
 "children": [
 {
 "label": "uc_incus",
 "children": [
 { "label": "Btrfs storage pool" },
 { "label": "Bridge network" },
 { "label": "Default profile" }
 ]
 }
 ]
 },
 {
 "label": "4. Workload (terminal)",
 "children": [
 {
 "label": "Server leaves",
 "children": [
 { "label": "uc_caddy → backups" },
 { "label": "Incus containers (recursive: each is a new raw node)" }
 ]
 },
 {
 "label": "Desktop leaves",
 "children": [
 { "label": "Dev tools (git, code, npm, buildtools)" },
 { "label": "Incus dev containers (recursive)" }
 ]
 }
 ]
 }
 ]
 }
}
```

## The recursion

```
uc-controller
 └─ raw node
 └─ normalize (universal baseline)
 └─ specialize (family + workload)
 └─ if Incus host:
 └─ provision container
 └─ container becomes raw node
 └─ normalize (skips kernel/container-incompatible roles)
 └─ specialize (its own workload, e.g. uc_caddy)
```

Your `normalize_container_types` conditional already handles the inner loop correctly — a container going through normalize won't try to run SELinux or auditd. The outer loop (controller provisions containers, containers become nodes, nodes get normalized and specialized) is the operational pattern that makes the whole system scale beyond one host.

## One disagreement to flag

My original suggestion had `uc_caddy_static` as a single role owning both the server baseline AND the Caddy application. That's wrong for the Incus case: if Caddy runs inside a container, the container's specialize step should be just `uc_caddy` (the application), not the full server baseline (which the host already provides). Split them:

- **`uc_server_baseline`** — the server family security + utility layers (steps 1 and 2 for servers)
- **`uc_caddy`** — just the application (install, configure, listen, reload)

Then a bare-metal Caddy server gets both, and a Caddy container gets only `uc_caddy`. The compose is:

```yaml
# Bare-metal or VM:
specialize_role: uc_server_baseline # then chain
# or a wrapper role that includes both

# Inside an Incus container:
specialize_role: uc_caddy # host already did the security
```

This keeps each role single-purpose (your KISS principle) and lets the same `uc_caddy` work whether Caddy is on a VM or inside a container.