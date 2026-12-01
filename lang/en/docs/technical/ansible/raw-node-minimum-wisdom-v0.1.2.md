---
dcterms:title: "Raw Nodes: The Minimum to Be Configured Safely"
dcterms:identifier: raw-node-minimum-wisdom
dcterms:version: "0.1.2"
dcterms:created: 2026-11-30
dcterms:modified: 2026-11-30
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
- [What this changes](#what-this-changes)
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

<a id="what-this-changes"></a>
## What this changes

The raw node contract, version 0.3.1, refuses a node if any sudoers rule contains `NOPASSWD` or `!authenticate` (RN-ACC-07) <a id="cite-contract"></a>([Steel, 2026](#ref-contract)). That asks a raw node to be compliant, which this principle says it need not be.

Proposed, not yet decided:

| Where | Change |
|---|---|
| uc-contracts | Keep the raw node contract to SSH, the `initial` user and the firewall. RN-ACC-07 becomes part of the `initial` user's requirements: uc-node must not give `initial` passwordless sudo. Rules the operating system ships are out of the raw contract's scope. This is a new contract version, 0.4.0. |
| uc-node | No sudo work beyond not giving `initial` passwordless sudo. It keeps the operating system's defaults. |

[Return to navigation](#navigation)

<a id="references"></a>
## References

<a id="ref-contract"></a>
Steel, C. (2026). *Raw node contract* (Version 0.3.1) [Internal contract]. uc-contracts, `en/docs/node-onboarding-pipeline/1-raw-node-egress/uc-raw-node-contract.md`.

[Return to citation](#cite-contract)

<a id="ref-mint"></a>
Universal Cake. (2026a). *Linux Mint 22.3: What we have confirmed* (Version 0.1.0) [Internal reference]. [Original](linuxmint-22-3-wisdom-v0.1.0.md).

[Return to citation](#cite-mint)

<a id="ref-handshake"></a>
Universal Cake. (2026b). *Admission is a handshake, verification is the border check* (Version 0.1.0) [Internal reference]. [Original](admission-handshake-wisdom-v0.1.0.md).

[Return to citation](#cite-handshake)

[Return to navigation](#navigation)

<a id="licence"></a>
## Licence

Pending approval.

[Return to navigation](#navigation)

<a id="changelog"></a>
## Changelog

**0.1.2 (2026-11-30):** Moved admission and verification to their own document, so this one stays about what a raw node must provide. The changes listed here are now only those to the raw contract and uc-node.

**0.1.1 (2026-11-30):** Admission is a handshake, not a border check. Added the verification stage after onboarding and normalize, where compliance is checked, and a section comparing admission with verification. Admission no longer judges operating system sudo rules, and the proposed contract change keeps the raw contract to SSH, the `initial` user and the firewall.

**0.1.0 (2026-11-30):** First version. The principle that a raw node only has to be safe to configure, who does what at each stage, the throwaway `initial` user, operating system defaults with Linux Mint's sudo rules as the example, the network now and over the internet, and the proposed contract change.

[Return to navigation](#navigation)
