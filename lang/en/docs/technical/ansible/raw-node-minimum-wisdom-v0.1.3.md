---
dcterms:title: "Raw Nodes: The Minimum to Be Configured Safely"
dcterms:identifier: raw-node-minimum-wisdom
dcterms:version: "0.1.3"
dcterms:created: 2026-11-30
dcterms:modified: 2026-12-14
dcterms:language: en-CA
sat:language_bcp47: en-CA
uc:status: draft
dcterms:rights: "Licence pending approval"
---

# Raw Nodes: The Minimum to Be Configured Safely

What a raw node is for, and where compliance begins. A raw node only has to be safe for uc-controller to reach and configure. Making it compliant is uc-controller's work, after admission. This came out of admitting a Linux Mint 22.3 laptop, whose own packages add sudo rules that the current raw node contract refuses <a id="cite-mint"></a>([Universal Cake, 2026a](#ref-mint)).

<a id="navigation"></a>
## Navigation

- [The principle](#the-principle)
- [Who does what](#who-does-what)
- [The initial user](#the-initial-user)
- [Operating system defaults](#operating-system-defaults)
- [The network](#the-network)
- [What changed](#what-changed)
- [References](#references)

<a id="the-principle"></a>
## The principle

uc-node makes sure a node meets the minimum requirements to communicate safely with uc-controller, so that uc-controller can configure it. Nothing more. Everything else on a raw node is the operating system's own defaults, whatever they are.

Making a node compliant is not uc-node's job. It could be done, but it would be wasted work: uc-controller's onboarding and normalize stages make the node compliant anyway, and they do it the same way for every node, whichever producer built it.

[Return to navigation](#navigation)

<a id="who-does-what"></a>
## Who does what

| Stage | Owner | Job |
|---|---|---|
| Raw node | uc-node | SSH reachable with the controller's key, the `initial` user, and a firewall that lets the controller in. Everything else stays at the operating system's defaults. |
| Everything after | uc-controller | Admits the node, then makes it compliant through onboarding and normalize, and removes `initial`. How admission differs from checking compliance is its own subject <a id="cite-handshake"></a>([Universal Cake, 2026b](#ref-handshake)). |

[Return to navigation](#navigation)

<a id="the-initial-user"></a>
## The initial user

`initial` is a throwaway account. It exists only so uc-controller can log in and take over, it keeps the operating system's default settings, and onboarding removes it once uc-controller's own access works. Effort spent hardening `initial` is lost when it is removed.

uc-node must still not make `initial` less safe than the default. It does not grant `initial` passwordless sudo, and `initial` uses sudo through its group, with a password.

[Return to navigation](#navigation)

<a id="operating-system-defaults"></a>
## Operating system defaults

A raw node keeps its defaults. Fixing them is uc-controller's job, after the node is admitted.

Linux Mint is the example that showed this. Its `mintupdate` and `mintdrivers` packages add sudo rules that let every user run a few specific commands without a password. These are operating system defaults, not something uc-node added. Two consequences follow:

- **They are not uc-node's to fix.** uc-node did not add them, and they do not stop uc-controller from reaching and configuring the node.
- **Removing `initial` does not remove them.** The rules apply to every user, so they remain for the people who use the machine afterwards. uc-controller must deal with them after admission.

[Return to navigation](#navigation)

<a id="the-network"></a>
## The network

"Safely" depends on where the node is.

| Where | How uc-controller reaches the node |
|---|---|
| The local network | SSH with the controller's key, with the firewall limited to the local network. This is sufficient today. |
| Over the internet | WireGuard, later. uc-node would bring the tunnel up as part of the minimum, so SSH is never open to the internet. |

[Return to navigation](#navigation)

<a id="what-changed"></a>
## What changed

The raw node contract, version 0.3.1, refused a node if any sudoers rule contained `NOPASSWD` or `!authenticate` (RN-ACC-07) <a id="cite-contract"></a>([Steel, 2026a](#ref-contract)). That asked a raw node to be compliant, which this principle says it need not be. Version 0.1.2 of this document proposed narrowing the contract. What happened instead:

| Where | Change |
|---|---|
| uc-contracts | The raw node contract was retired in November 2026. What a node must offer uc-controller became the SSH communications interface, and the rest became uc-controller's node stages. Rules the operating system ships are out of scope for both. |
| uc-node | Version 0.4.0, released on 14 December 2026, does exactly what this document lists, and nothing more: SSH reachable with the controller's key, the `initial` user in the sudo group with a password sudo asks for, never passwordless sudo, and a firewall that lets SSH in from the controller's network only. Everything else stays at the operating system's defaults. Writing the node's inventory entry is the handover. |
| uc-controller | Version 0.4.0 admits those nodes as a handshake, with `ingress/playbooks/05_admit_nodes.yml` <a id="cite-admit"></a>([Steel, 2026b](#ref-admit)): it connects through the admitted group's own connection as `initial`, becomes root with the password it keeps, and takes the node out again if either fails. Compliance is checked after onboarding and normalize, not at admission. |

On 14 December 2026 a Debian 13 container went this way from a fresh install to a multisite web server: built by uc-node, admitted by handshake, then onboarded, normalized and specialized by uc-controller.

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-contract"></a>
Steel, C. (2026a). *Raw node contract* (Version 0.3.1) [Internal contract]. uc-contracts, `en/docs/node-onboarding-pipeline/1-raw-node-egress/uc-raw-node-contract.md`.

[Return to citation](#cite-contract)

<a id="ref-mint"></a>
Universal Cake. (2026a). *Linux Mint 22.3: What we have confirmed* (Version 0.1.0) [Internal reference]. [Original](linuxmint-22-3-wisdom-v0.1.0.md).

[Return to citation](#cite-mint)

<a id="ref-admit"></a>
Steel, C. (2026b). *05_admit_nodes.yml* (Version 0.4.0) [Ansible playbook]. uc-controller, `ingress/playbooks/05_admit_nodes.yml`.

[Return to citation](#cite-admit)

<a id="ref-handshake"></a>
Universal Cake. (2026b). *Admission is a handshake, verification is the border check* (Version 0.1.0) [Internal reference, not yet in this repository].

[Return to citation](#cite-handshake)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.3 (2026-12-14):** "What this changes" became "What changed": the raw node contract was retired rather than narrowed, uc-node 0.4.0 implements this document's minimum, and uc-controller 0.4.0 admits by handshake with `05_admit_nodes.yml`, now cited. The reference to the admission handshake document, which is not in the repository, says so.

**0.1.2 (2026-11-30):** Moved admission and verification to their own document, so this one stays about what a raw node must provide. The changes listed here are now only those to the raw contract and uc-node.

**0.1.1 (2026-11-30):** Admission is a handshake, not a border check. Added the verification stage after onboarding and normalize, where compliance is checked, and a section comparing admission with verification. Admission no longer judges operating system sudo rules, and the proposed contract change keeps the raw contract to SSH, the `initial` user and the firewall.

**0.1.0 (2026-11-30):** First version. The principle that a raw node only has to be safe to configure, who does what at each stage, the throwaway `initial` user, operating system defaults with Linux Mint's sudo rules as the example, the network now and over the internet, and the proposed contract change.

[Return to navigation](#navigation)
