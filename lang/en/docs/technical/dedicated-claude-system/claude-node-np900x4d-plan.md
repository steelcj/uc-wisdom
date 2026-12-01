# Dedicated Claude node on a Samsung NP900X4D-A03CA

Version 0.1.0, 2026-11-28. Draft plan for turning a 2012 Samsung Series 9 laptop into a dedicated, reproducible Claude Code workstation, built as a uc-node and configured by uc-controller, with full local access for Claude and narrowly specified access to network resources.

## Summary

The laptop is sufficient for this job once it gets two inexpensive upgrades, and the job is shaped correctly. Claude Code does its reasoning on Anthropic's servers, so the local machine mostly runs a shell, git, editors, test suites and Ansible. The base A03CA configuration meets Claude Code's published floor exactly, and its memory and storage are both user-replaceable, so it can be brought to a comfortable level for little money.

The core design idea is simple. If Claude has full access to the laptop, including sudo, then nothing on the laptop can be a hard security control, because anything local can be changed by the agent. So the laptop itself becomes the sandbox, and every control that must hold (network egress, credential scope, logs, the ability to wipe and rebuild) lives outside it, on infrastructure Claude cannot touch. That is what makes it safe to be generous inside the box, which is what makes it productive.

## Assumptions and terms

This plan uses your existing two-controller vocabulary.

- **uc-node** means a machine that satisfies the raw node contract: built from `raw-node-input.yml` (root password hash, `initial` user, password hash, SSH public key) by uc-ventoy / ventoy-raw-node, and reporting back through `confirmation.yml` keyed by hostname.
- **uc-controller** means the orchestration controller that runs the staged playbooks `00_discover`, `05_verify`, `10_onboard`, `20_normalize` and `30_customize`. Everything Claude-specific in this plan is a new role applied in `30_customize`.
- **Agent user** means a dedicated, non-root Linux account named `claude` that Claude Code runs as.
- **Egress gateway** means a device upstream of the laptop that decides what the laptop may reach. It is the single most important component in this plan.

If uc-node and uc-controller mean something different from the above, the phases still hold, only the names of the playbooks change.

## Is this laptop sufficient

### What the A03CA actually is

Retail listings for the Canadian NP900X4D-A03CA describe a 15 inch Series 9 Ultrabook with an Intel Core i5-3317U dual-core 1.7GHz processor, 4GB RAM and a 128GB SSD <a id="cite-aztek-nd"></a>([Aztek Computers, n.d.](#ref-aztek-nd)). The i5-3317U is an Ivy Bridge part with two cores and four threads, running at 1.7 to 2.6 GHz <a id="cite-notebookcheck-nd"></a>([Notebookcheck, n.d.](#ref-notebookcheck-nd)). The model was marketed as the thinnest and lightest 15-inch laptop at the time of its release in 2012 <a id="cite-ifixit-nd"></a>([iFixit, n.d.](#ref-ifixit-nd)).

The good news for a 14 year old ultrabook is that it is upgradeable. Kingston lists the NP900X4D with 4 GB or 8 GB standard, removable, a 16 GB maximum, an mSATA SSD and 2 sockets <a id="cite-kingston-nd"></a>([Kingston Technology, n.d.](#ref-kingston-nd)), and notes that modules must be ordered and installed in pairs for dual channel mode. Mr Memory likewise confirms the model supports mSATA SSDs <a id="cite-mrmemory-nd"></a>([Mr Memory, n.d.](#ref-mrmemory-nd)).

### Against Claude Code's requirements

Claude Code's documented requirements for Linux are 4 GB+ RAM, x64 or ARM64 processor, an internet connection, and a supported OS such as Debian 10 or later <a id="cite-anthropic-nd-a"></a>([Anthropic, n.d.-a](#ref-anthropic-nd-a)). Debian 13 itself is light: its installation guide recommends 512MB minimum, 1GB recommended RAM and 4GB of disk for a no-desktop install <a id="cite-debian-2025"></a>([Debian, 2025](#ref-debian-2025)).

| Resource | As shipped | Recommended for this role | Verdict |
| :- | :- | :- | :- |
| CPU | i5-3317U, 2c/4t | Same, cannot change | Adequate for one or two concurrent Claude sessions plus tests; slow for large compiles |
| RAM | 4 GB | 16 GB (2 × 8 GB SO-DIMM) | 4 GB is the bare floor; 16 GB gives room for parallel sessions, git worktrees, Incus or Docker test containers |
| Storage | 128 GB mSATA | 500 GB to 1 TB mSATA | 128 GB fills quickly with repos, package caches and container images |
| Display, keyboard | 1600×900 | Run headless | Not needed; you will drive it over SSH and Remote Control |
| Battery | Original, 2012 | Inspect, replace or run on AC | Old lithium cells can swell; treat as a safety item |
| Network | Wi-Fi, wired via adapter | Wired Ethernet | Wired makes VLAN placement and egress control dependable |

### Where it falls short

It is not suitable for running local models, heavy container image builds, many parallel agents, or large-scale headless browser automation. Its firmware is long out of vendor support. That last point is acceptable here precisely because the design treats the laptop as disposable and untrusted: it holds only what you grant, it sits behind an upstream filter, and it can be wiped and rebuilt from the raw node contract in an afternoon. Reusing older hardware this way is also a good fit with Vishpala's commitment to older systems.

### Verdict

Yes, with the RAM and SSD upgrades, and used as a headless node. Without the upgrades it will work for single-session documentation, scripting and Ansible work, but you will hit memory pressure as soon as tests, containers or a second session join in.

## Architecture

```text
        Internet
           |
   [ Egress gateway ]  <- allowlisting proxy + firewall, enforced here
     |            |
  LAN (trusted)  VLAN "agents" (untrusted)
     |                  |
  flow (uc-controller)  np900x4d (uc-node, role uc_claude_node)
  OpenBao, git, NAS     user "claude", Claude Code, sudo
     ^                  |
     +--- logs shipped -+   (one way, node cannot read or delete)
```

Three boundaries carry the weight.

1. **Network boundary, upstream.** The node can only reach an allowlist, enforced by a device it has no credentials for.
2. **Credential boundary, server side.** Every network resource the node can reach is accessed with a credential scoped at the server (read-only export, repository-scoped token, narrow OpenBao policy), so even full control of the laptop yields only what you granted.
3. **Rebuild boundary.** The node holds no state you cannot regenerate. Work leaves via git push to branches, never via files sitting only on the laptop.

This mirrors Anthropic's own reasoning about sandboxing: network isolation alone would still let an agent steal files such as SSH keys, while filesystem isolation alone would let it escape the sandbox and reach the network <a id="cite-dworken-2025"></a>([Dworken & Weller-Davies, 2025](#ref-dworken-2025)). In this design the whole laptop plays the role of the filesystem boundary, and the gateway plays the role of the network boundary.

## Why the design looks like this

### The lethal trifecta

Simon Willison describes the core risk of tool-using agents as the combination of three capabilities, access to your private data, exposure to untrusted content, and the ability to externally communicate <a id="cite-willison-2025a"></a>([Willison, 2025a](#ref-willison-2025a)). A Claude node with full machine access, access to your network resources and the open web has all three. His practical advice is that generally the easiest leg to remove is the exfiltration vectors <a id="cite-willison-2025b"></a>([Willison, 2025b](#ref-willison-2025b)), which is exactly what the egress gateway does.

### Least agency

The OWASP GenAI Security Project published its Top 10 for Agentic Applications in December 2025 <a id="cite-owasp-2025"></a>([OWASP GenAI Security Project, 2025](#ref-owasp-2025)), and in the 2026 LLM Top 10, Excessive Agency moved from sixth to third place <a id="cite-csa-2026"></a>([Cloud Security Alliance, 2026](#ref-csa-2026)). "Full access to the laptop" sounds like the opposite of least agency, but it is not, provided the laptop is empty of everything you have not deliberately put there. Least agency is applied to the network grants and credentials, not to the shell.

### Anthropic's own guidance for unattended work

Anthropic's sandbox guide says sessions that skip permission prompts should only ever run inside a container, a virtual machine or its sandbox runtime, and describes a dedicated virtual machine as the strongest form of separation <a id="cite-anthropic-nd-c"></a>([Anthropic, n.d.-c](#ref-anthropic-nd-c)). A dedicated physical machine on an isolated network segment is a stronger version of the same idea. The same page cautions that a sandbox has no effect on what reaches the model: any file Claude reads is transmitted to Anthropic, so only put on the node what you are comfortable sending. It also notes that Claude Code will not start in that mode as root, which is one reason the plan uses a dedicated non-root `claude` user even though that user has sudo.

## Roadmap

| Order | Phase | Where the work happens | Done when |
| :- | :- | :- | :- |
| 1 | Decide grants and policies | Paper, your sat-doc-automa repo | Access matrix approved |
| 2 | Prepare the hardware | The laptop | RAM, SSD, battery done; BIOS updated |
| 3 | Build the egress gateway | Router or small gateway node | Agents VLAN exists, default deny proven |
| 4 | Create the raw node | uc-ventoy stick, the laptop | `confirmation.yml` received |
| 5 | Onboard and normalize | uc-controller on flow | Stages 00 to 20 green |
| 6 | Apply the Claude role | uc-controller, `30_customize` | `claude doctor` clean, managed settings in place |
| 7 | Grant network resources | Gateway, OpenBao, git host, NAS | Each grant tested individually |
| 8 | Verify | From the node and from flow | All acceptance tests pass |
| 9 | Operate | Ongoing | Rotation, review and reimage cadence running |

## Decide grants and policies

Do this first, because the answers decide what the gateway, credentials and role look like. Record it as a versioned document alongside your other conventions.

### Questions to settle

- **Sudo or not.** This plan assumes yes, since you asked for full access. The alternative is no sudo, with uc-controller doing all privileged changes; it is safer but makes Claude ask you for every package install.
- **Open web or allowlist only.** This is the biggest trade-off. Allowlist-only cuts the exfiltration leg properly but means Claude cannot freely read documentation sites. Open web read access is very productive but means the node must never hold private client data. A middle path is a curated allowlist of documentation and package domains, extended as needed.
- **Account type.** A Claude subscription signed in on the node, or a Console API key with its own spend limits, which you can revoke independently of your personal account.
- **Which network resources.** Fill in the access matrix below.

### Access matrix template

| Resource | Purpose | Protocol and port | Credential on node | Scope enforced at | Default |
| :- | :- | :- | :- | :- | :- |
| Anthropic endpoints | Claude Code itself | HTTPS 443 via proxy | Claude login or API key | Gateway allowlist | Allow |
| Debian mirrors, Claude apt repo | Packages | HTTPS 443 via proxy | None | Gateway allowlist | Allow |
| github.com/steelcj selected repos | Read, push branches | HTTPS 443 via proxy | Fine-grained token, listed repos only | GitHub token scope, branch protection on `main` | Allow |
| registry.npmjs.org, pypi.org | Project dependencies | HTTPS 443 via proxy | None | Gateway allowlist | Allow per project |
| SAT archives on NAS | Reading source material | SSH or NFS, read-only | Read-only key or export | NAS export rules | Allow named paths only |
| OpenBao | Fetch task secrets | HTTPS to one host | AppRole with narrow policy | OpenBao policy | Ask first |
| flow, Incus host, other LAN | None | None | None | Gateway | Deny |
| uc-controller | None (controller connects in, never out) | None | None | Gateway | Deny |
| General web | Documentation reading | HTTPS via proxy | None | Gateway | Decide above |

Two rules hold for every row. The node never holds a credential that grants more than its row says, and it never holds any credential for uc-controller, the gateway, or OpenBao administration.

## Prepare the hardware

### Inventory before you buy

Boot whatever is on the laptop and record the exact configuration, since A03CA retail listings and individual units can differ. From any Linux live stick, `sudo dmidecode -t memory` and `lsblk -d -o NAME,MODEL,SIZE` give you the installed module type and SSD. Check the existing memory label for DDR3 versus DDR3L before ordering a matched pair.

### Firmware first, while Windows is still there

Samsung's support page for this exact model still hosts its drivers and a Windows BIOS updater <a id="cite-samsung-nd"></a>([Samsung Canada, n.d.](#ref-samsung-nd)). Run the latest BIOS update from the original Windows install before you wipe it, because the updater is a Windows executable.

This matters for a specific historical reason. In early 2013 some Samsung laptops were bricked by booting Linux in UEFI mode; Ubuntu developers working with Samsung identified the kernel's Samsung-laptop driver as the prime suspect <a id="cite-walton-2013"></a>([Walton, 2013](#ref-walton-2013)), and the reported models included the NP900X4C, the predecessor of this Series 9 15 inch <a id="cite-tyson-2013"></a>([Tyson, 2013](#ref-tyson-2013)). Kernels and Samsung firmware were fixed long ago, and Debian 13's kernel is far newer, but the combination of up to date firmware, a modern kernel, and keeping the `samsung-laptop` module blacklisted in UEFI mode costs nothing and removes the risk. Choose UEFI or legacy boot deliberately and record the choice in your machine installation log.

### Physical upgrades

1. Replace both SO-DIMMs with a matched 2 × 8 GB pair.
2. Replace the 128 GB mSATA SSD with a 500 GB to 1 TB mSATA drive. Keep the original SSD in a drawer as a known-good fallback.
3. Inspect the battery. If it is swollen, remove it and run on AC; if it is merely weak, run on AC and set a charge limit if the firmware allows.
4. Clean the fan and heatsink. The node will spend long periods under sustained load.
5. Label the laptop with its hostname and the agents VLAN, so nobody plugs it into the trusted LAN by mistake.

## Build the egress gateway

The gateway is what makes "full access" safe, so it has to be somewhere the node cannot reach administratively. Good options are an OpenWrt router that already sits upstream, or a small dedicated box built as its own uc-node with a `uc_egress_gateway` role and your planned Foomuuri nftables policy. Do not put the gateway on flow; your workstation should stay outside the blast radius.

### What the gateway enforces

- An **agents VLAN or separate SSID** for the node, isolated from the trusted LAN.
- **Default deny outbound** from the agents segment.
- **DNS only to a resolver you control**, so the node cannot tunnel out over arbitrary DNS servers.
- **HTTPS only through an allowlisting forward proxy** (for example Squid or tinyproxy with a domain allowlist), so the allowlist can be written in domain names rather than fragile CDN IP ranges. Claude Code respects standard proxy environment variables <a id="cite-anthropic-nd-e"></a>([Anthropic, n.d.-e](#ref-anthropic-nd-e)).
- **Explicit LAN pinholes** only for the rows in your access matrix, for example SSH to the NAS on one address.
- **Proxy and firewall logs** kept on the gateway, where the node cannot alter them.

### Minimum allowlist for Claude Code

Anthropic's network configuration page lists the hosts the CLI needs. The essentials are `api.anthropic.com` for Claude API requests, plus `claude.ai`, `claude.com` and `platform.claude.com` for sign-in and token refresh, and `downloads.claude.ai` for the installer and updates ([Anthropic, n.d.-e](#ref-anthropic-nd-e)). The same page explains that the Datadog telemetry hosts are optional and that `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` disables both, so you can leave them off the allowlist. Add `registry.npmjs.org` and `github.com` only if you use plugins, npm-launched MCP servers, or GitHub. Add your distribution's mirrors.

## Create the raw node

This phase uses your existing raw node contract unchanged.

1. On flow, write `raw-node-input.yml` for the new host (pick a hostname, for example `agent01`).
2. Run ventoy-raw-node to generate the install configuration onto the Ventoy stick, with the ISO taken from `~/iso/debian/13/`. A minimal Debian 13 server install with no desktop is the recommended base; Claude Code supports Debian 10+ ([Anthropic, n.d.-a](#ref-anthropic-nd-a)).
3. Plug the laptop into the agents VLAN, boot the stick, and let the unattended install run.
4. Confirm that `confirmation.yml` arrives with hostname, IP, IPv6, user and sudo status, and add the host to the uc-controller inventory.

Acceptance: the node is reachable from flow over SSH as `initial`, and nothing else has been configured yet.

## Onboard and normalize with uc-controller

Run the standard stages against the new host, adding only what this role needs.

- **00_discover**: collect hardware facts, and fail if RAM is under 8 GB or the disk is under 250 GB, so an unupgraded unit cannot slip through.
- **05_verify**: verify the raw node contract clauses.
- **10_onboard**: replace the install-time credentials with the controller's key; disable password SSH.
- **20_normalize**: your baseline, plus three items specific to this node. Blacklist `samsung-laptop` if booted in UEFI mode, enable unattended security upgrades, and configure the local nftables (or Foomuuri) policy to mirror the gateway. The local firewall is defense in depth only, since Claude will have sudo.

Also in 20, set up **one-way log shipping**: journald forwarding, plus auditd with rules for `sudo`, `/etc` writes and new network listeners, shipped to a log host Claude cannot reach for reading or deletion.

## Apply the Claude role in 30_customize

Create a role, for example `uc_claude_node`, so this whole layer is reproducible and reviewable in git.

### What the role does

1. Create the `claude` user with its own home, `~/work` for checkouts and `~/.claude` for configuration.
2. Grant passwordless sudo through a file in `/etc/sudoers.d/`, with sudo logging enabled. This is the "full access" grant.
3. Install Claude Code from Anthropic's signed apt repository rather than a curl pipe. Anthropic publishes signed apt, dnf, and apk repositories ([Anthropic, n.d.-a](#ref-anthropic-nd-a)); the role should pin the signing key fingerprint documented there and use the `stable` channel.
4. Install the working toolset: `git`, `ripgrep`, `tmux`, `python3`, `ansible-core`, your SAT tooling, and `bubblewrap` plus `socat`, since on Linux the built-in sandbox relies on two packages, bubblewrap and socat <a id="cite-anthropic-nd-d"></a>([Anthropic, n.d.-d](#ref-anthropic-nd-d)).
5. Write managed settings that the `claude` user cannot edit without sudo, setting the proxy, disabling nonessential traffic, and denying reads of the few local secrets that exist. Anthropic's docs recommend putting network variables in settings rather than the shell so they also reach background agents ([Anthropic, n.d.-e](#ref-anthropic-nd-e)).
6. Install a global `~/.claude/CLAUDE.md` describing the node: what it is for, the access matrix, that work leaves only as pushed branches, and that session records go in each repo's `en/docs`, matching how you already record sessions.
7. Clone the repositories listed in the access matrix into `~/work`.

### Example managed settings

```json
{
  "env": {
    "HTTPS_PROXY": "http://proxy.agents.lan:3128",
    "HTTP_PROXY": "http://proxy.agents.lan:3128",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "autoUpdatesChannel": "stable",
  "permissions": {
    "deny": [
      "Read(/home/claude/.config/uc/openbao-role-id)",
      "Read(/etc/ssh/ssh_host_*)"
    ]
  }
}
```

Treat the deny rules as guard rails against accidents, not as security, because a user with sudo can work around them. The security comes from the gateway and the server-side scopes.

### Permission mode

Because the whole machine is the sandbox, you can run in a low-friction mode. For attended work, the default auto mode is a good fit: Anthropic describes it as a mode in which a second classifier model screens each action on your behalf and stops the ones it considers unsafe <a id="cite-anthropic-nd-f"></a>([Anthropic, n.d.-f](#ref-anthropic-nd-f)). For unattended runs inside tmux, `--dangerously-skip-permissions` is acceptable on this node specifically because it meets the isolation condition in Anthropic's guide ([Anthropic, n.d.-c](#ref-anthropic-nd-c)). Never copy that habit to flow.

## Grant network resources

Add grants one row at a time, and test each one before adding the next.

### Git

Use a fine-grained GitHub token, or a per-repository deploy key, limited to the repositories in the matrix. Protect `main` on the server so Claude works on branches and you merge. This keeps the "work leaves via git" rule enforceable rather than aspirational.

### SAT archives and other files

Prefer read-only exports or read-only SSH accounts on the NAS, restricted to the named paths. If Claude must write back, give it a dedicated drop directory rather than write access to an archive, and merge from there yourself.

### Secrets

If you use OpenBao, give the node an AppRole whose policy can read only the specific paths a task needs, with short token lifetimes. Keep the secret ID delivery in uc-controller so it can be rotated or revoked without touching the node.

### MCP servers

Anthropic advises writing your own MCP servers or using only those from providers you trust ([Anthropic, n.d.-f](#ref-anthropic-nd-f)). Each MCP server you add is effectively a new row in the access matrix, with its own credential and its own gateway rule, so add them the same way.

## Verify

Run these from the node as `claude`, and keep the results with the machine installation log.

| Test | Expected result | What it proves |
| :- | :- | :- |
| `claude doctor` | Clean | Install and settings are valid |
| `curl -sI https://api.anthropic.com` | Responds via proxy | Required path works |
| `curl -sI https://example.com` | Blocked by proxy (unless open web chosen) | Allowlist is active |
| `curl --noproxy '*' -sI https://api.anthropic.com` | Fails | Proxy cannot be bypassed by unsetting variables |
| `sudo nft flush ruleset`, then repeat the three curl tests | Same results | Enforcement is upstream, not local |
| `dig @1.1.1.1 example.com` | Fails | DNS is pinned to your resolver |
| `ssh flow`, `nc -vz <incus-host> 8443` | Fail | Trusted LAN is unreachable |
| Each granted resource | Works, and only within scope (for example push to `main` rejected) | Server-side scopes hold |
| Delete a local log, check the log host | Event recorded remotely | Audit trail survives node compromise |

The flush test is the important one. If anything still works after Claude could have rewritten the local firewall, the design is not doing its job.

## Operate

### Productive daily use

- Drive sessions over SSH in tmux, or use Remote Control from flow or your phone. Anthropic notes that with Remote Control the code runs and the files stay on the node itself ([Anthropic, n.d.-f](#ref-anthropic-nd-f)).
- Use git worktrees to run two sessions on separate branches; with two cores, more than two or three busy sessions will contend.
- Keep sessions focused. Anthropic's best practices are built around the fact that the context window fills quickly and quality drops as it does <a id="cite-anthropic-nd-b"></a>([Anthropic, n.d.-b](#ref-anthropic-nd-b)), so one task per session with a kickoff prompt from `en/docs/dev/` suits this node well.
- Review diffs before merging. The node can be generous because review and merge happen on your side.

### Maintenance cadence

| Interval | Task |
| :- | :- |
| Weekly | Read gateway proxy denials and auditd sudo events; promote legitimate denials to allowlist entries |
| Monthly | Rotate git tokens and the OpenBao secret ID; update the stable Claude Code package |
| Quarterly | Wipe and rebuild from the raw node contract, then rerun uc-controller; this proves the build is reproducible and clears any drift |
| Any surprise | Pull the network cable, revoke every credential in the access matrix, rebuild |

### Kill switch

Write the kill switch down before you need it: disable the agents VLAN port or SSID, revoke the git token and AppRole, sign the Claude account out from your Anthropic account settings, then power off. Because the node holds nothing that is not in git or regenerable, the cost of using the kill switch is an afternoon.

## Risks and limits

- **Data sent to the model.** Anything the node can read can end up in a request to Anthropic. Scope grants accordingly ([Anthropic, n.d.-c](#ref-anthropic-nd-c)).
- **Allowed domains are still channels.** An allowlisted host that accepts uploads (a git host, a package registry) is a possible exfiltration path. Server-side scopes limit what can be written there.
- **Old firmware.** The laptop no longer receives firmware security updates. The isolation design assumes the node may be compromised and limits what that would mean.
- **Hardware age.** Expect eventual failure of the battery, fan or SSD; reproducibility makes that a hardware swap rather than a loss.
- **Prompt injection is not solved.** Anthropic is explicit that its protections reduce risk without making any system immune ([Anthropic, n.d.-f](#ref-anthropic-nd-f)). This plan limits the consequences rather than claiming prevention.

## Similar setups worth reading

- Anthropic's reference dev container ships with a firewall that denies outbound traffic by default and is the closest official analogue of this plan at container scale ([Anthropic, n.d.-c](#ref-anthropic-nd-c)).
- The community guide "Controlled Autonomy" describes sandboxing Claude Code with DevContainers, standardized environments, scoped permissions, and reproducible configuration for team workflows <a id="cite-toufikat-nd"></a>([toufikat, n.d.](#ref-toufikat-nd)).
- Anthropic's sandboxing write-up explains why both filesystem and network isolation are needed and reports that in internal use sandboxing safely reduces permission prompts by 84% ([Dworken & Weller-Davies, 2025](#ref-dworken-2025)).

## References

<a id="ref-anthropic-nd-a"></a>
Anthropic. (n.d.-a). *Advanced setup*. Claude Code Docs. Retrieved November 28, 2026, from https://code.claude.com/docs/en/setup
[Return to citation](#cite-anthropic-nd-a)

<a id="ref-anthropic-nd-b"></a>
Anthropic. (n.d.-b). *Best practices for Claude Code*. Claude Code Docs. Retrieved November 28, 2026, from https://code.claude.com/docs/en/best-practices
[Return to citation](#cite-anthropic-nd-b)

<a id="ref-anthropic-nd-c"></a>
Anthropic. (n.d.-c). *Choose a sandbox environment*. Claude Code Docs. Retrieved November 28, 2026, from https://code.claude.com/docs/en/sandbox-environments
[Return to citation](#cite-anthropic-nd-c)

<a id="ref-anthropic-nd-d"></a>
Anthropic. (n.d.-d). *Configure the sandboxed Bash tool*. Claude Code Docs. Retrieved November 28, 2026, from https://code.claude.com/docs/en/sandboxing
[Return to citation](#cite-anthropic-nd-d)

<a id="ref-anthropic-nd-e"></a>
Anthropic. (n.d.-e). *Enterprise network configuration*. Claude Code Docs. Retrieved November 28, 2026, from https://code.claude.com/docs/en/network-config
[Return to citation](#cite-anthropic-nd-e)

<a id="ref-anthropic-nd-f"></a>
Anthropic. (n.d.-f). *Security*. Claude Code Docs. Retrieved November 28, 2026, from https://code.claude.com/docs/en/security
[Return to citation](#cite-anthropic-nd-f)

<a id="ref-aztek-nd"></a>
Aztek Computers. (n.d.). *NP900X4D-A03CA-RC, Samsung Series 9 Ultrabook 15", Core i5, 4GB RAM, 128GB SSD*. Retrieved November 28, 2026, from https://www.aztekcomputers.com/np900x4d-a03ca-rc-series-9-ultrabook-15-core-i5-4gb-ram-128gb-samsung/p
[Return to citation](#cite-aztek-nd)

<a id="ref-csa-2026"></a>
Cloud Security Alliance AI Safety Initiative. (2026, September 4). *OWASP's 2026 LLM Top 10 and new Agent Control Standard* [Research note]. Cloud Security Alliance. https://labs.cloudsecurityalliance.org/research/csa-research-note-owasp-genai-top10-2026-agent-control-stand/
[Return to citation](#cite-csa-2026)

<a id="ref-debian-2025"></a>
Debian. (2025). *Meeting minimum hardware requirements*. In *Debian GNU/Linux installation guide: Debian 13 (trixie), 64-bit PC (amd64)* (Section 3.4). https://www.debian.org/releases/trixie/amd64/ch03s04.en.html
[Return to citation](#cite-debian-2025)

<a id="ref-dworken-2025"></a>
Dworken, D., & Weller-Davies, O. (2025, October 20). *Beyond permission prompts: Making Claude Code more secure and autonomous*. Anthropic. https://www.anthropic.com/research/claude-code-sandboxing
[Return to citation](#cite-dworken-2025)

<a id="ref-ifixit-nd"></a>
iFixit. (n.d.). *Samsung Series 9 NP900X4D-A03US*. Retrieved November 28, 2026, from https://www.ifixit.com/Device/Samsung_Series_9_NP900X4D-A03US
[Return to citation](#cite-ifixit-nd)

<a id="ref-kingston-nd"></a>
Kingston Technology. (n.d.). *Samsung Series 9 Ultrabook NP900X4D* [Compatible upgrades]. Retrieved November 28, 2026, from https://www.kingston.com/en/memory/search/model/83680/samsung-series-9-ultrabook-np900x4d
[Return to citation](#cite-kingston-nd)

<a id="ref-mrmemory-nd"></a>
Mr Memory. (n.d.). *Samsung laptop / notebook NP-900X4D compatible SSD upgrades*. Retrieved November 28, 2026, from https://www.mrmemory.co.uk/ssd-upgrades/samsung/laptop-notebook/np-900x4d
[Return to citation](#cite-mrmemory-nd)

<a id="ref-notebookcheck-nd"></a>
Notebookcheck. (n.d.). *Samsung 900X4D-A03DE*. Retrieved November 28, 2026, from https://www.notebookcheck.net/Samsung-900X4D-A03DE.86179.0.html
[Return to citation](#cite-notebookcheck-nd)

<a id="ref-owasp-2025"></a>
OWASP GenAI Security Project. (2025, December 9). *OWASP Top 10 for Agentic Applications: The benchmark for agentic security in the age of autonomous AI*. https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/
[Return to citation](#cite-owasp-2025)

<a id="ref-samsung-nd"></a>
Samsung Canada. (n.d.). *NP900X4D-A03CA* [Support and downloads]. Retrieved November 28, 2026, from https://www.samsung.com/ca/support/model/NP900X4D-A03CA
[Return to citation](#cite-samsung-nd)

<a id="ref-toufikat-nd"></a>
toufikat. (n.d.). *Controlled autonomy: Setting up secure AI coding agents for your development team* [Computer software documentation]. GitHub. Retrieved November 28, 2026, from https://github.com/toufikat/reference-claude-dev-container
[Return to citation](#cite-toufikat-nd)

<a id="ref-tyson-2013"></a>
Tyson, M. (2013, January 31). *Samsung UEFI laptops being "bricked" by Linux*. HEXUS. https://hexus.net/qabsan
[Return to citation](#cite-tyson-2013)

<a id="ref-walton-2013"></a>
Walton, J. (2013, January 30). *Samsung laptops bricked by booting Linux using UEFI*. AnandTech. https://www.anandtech.com/show/6713/samsung-laptops-bricked-by-booting-linux-using-uefi
[Return to citation](#cite-walton-2013)

<a id="ref-willison-2025a"></a>
Willison, S. (2025a, June 16). *The lethal trifecta for AI agents: Private data, untrusted content, and external communication*. Simon Willison's Weblog. https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
[Return to citation](#cite-willison-2025a)

<a id="ref-willison-2025b"></a>
Willison, S. (2025b, September 26). *How to stop AI's "lethal trifecta"*. Simon Willison's Weblog. https://simonwillison.net/2025/Sep/26/how-to-stop-ais-lethal-trifecta/
[Return to citation](#cite-willison-2025b)
