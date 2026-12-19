---
title: "Cross-platform post-quantum SSH"
dc:
  title: "Cross-platform post-quantum SSH: Architecture, installation, deployment and validation"
  language: en-CA
  date: 2026-12-18
  subject:
    - post-quantum cryptography
    - OpenSSH
    - SSH key exchange
    - composite signatures
    - cross-platform infrastructure
    - Ansible
    - Incus
  description: "A capability-driven guide to safely adopting hybrid post-quantum SSH on Debian, Ubuntu, Linux Mint, Fedora, RHEL, macOS, and Windows."
  type: Text
  format: text/markdown
  identifier: cross-platform-post-quantum-ssh-v0.1.0
sat:
  version: "0.1.0"
  status: draft
  audience:
    - system administrators
    - infrastructure engineers
    - security architects
    - developers
  reviewed: 2026-12-18
  validation: "Official documentation and package indexes reviewed; platform installations and connection tests not executed."
---

# Cross-platform post-quantum SSH

Post-quantum SSH (PQ SSH) is a migration of the cryptographic mechanisms used by the Secure Shell protocol, not a new replacement for SSH. Its goal is to protect the confidentiality of communications and the authenticity of identities against future cryptographically relevant quantum computers while retaining established classical cryptography.

This guide proposes a capability-driven architecture for a heterogeneous fleet. It prioritizes supported operating-system packages, reproducible deployment, backwards-compatible migration, and explicit validation before strict post-quantum policies are enforced. It is intended for both ordinary SSH users and infrastructure teams managing systems with Ansible, including a Linux Mint controller and Debian, Ubuntu, and Red Hat-family servers.

**Status:** Package availability was checked on December 18, 2026. The examples are implementation recipes, not results from a completed interoperability or security certification exercise. Recheck vendor security advisories and execute the validation plan before production deployment.

## Navigation

~~~mermaid
flowchart TD
    accTitle: Cross-platform post-quantum SSH migration
    accDescr: Understand the three cryptographic mechanisms, discover actual capabilities, choose a supported installation path, create and deploy user and host keys, validate fresh connections, and automate a reversible rollout.
    A["Cryptographic foundations"] --> B["Platform compatibility and discovery"]
    B --> C{"Supported package meets policy?"}
    C -->|Yes| D["Native packages or official backports"]
    C -->|No| E["Isolated build, signed package or VM"]
    D --> F["Generate and deploy keys"]
    E --> F
    F --> G["Validate KEX and both identities"]
    G --> H{"All acceptance tests pass?"}
    H -->|Yes| I["Ansible and staged enforcement"]
    H -->|No| J["Retain recovery access and investigate"]
    J --> B
    I --> K["Maintenance and rollback"]
    classDef concept fill:#dbeafe,color:#172554,stroke:#1d4ed8
    classDef decision fill:#fef3c7,color:#422006,stroke:#92400e
    classDef install fill:#e0f2fe,color:#0c4a6e,stroke:#0369a1
    classDef good fill:#dcfce7,color:#14532d,stroke:#15803d
    classDef recover fill:#fee2e2,color:#7f1d1d,stroke:#b91c1c
    class A,B,F,G concept
    class C,H decision
    class D,E install
    class I,K good
    class J recover
    click A href "#cryptographic-foundations" "Cryptographic foundations"
    click B href "#platform-compatibility" "Platform compatibility"
    click D href "#native-installation" "Native installation"
    click E href "#isolated-installation" "Isolated installation"
    click F href "#key-generation-and-deployment" "Key generation and deployment"
    click G href "#validation" "Validation"
    click I href "#ansible-integration" "Ansible integration"
    click J href "#maintenance-and-rollback" "Maintenance and rollback"
    click K href "#maintenance-and-rollback" "Maintenance and rollback"
~~~

Text navigation is provided independently of Mermaid rendering and interaction:

- [Cryptographic foundations](#cryptographic-foundations)
- [Platform compatibility](#platform-compatibility)
- [Capability discovery](#capability-discovery)
- [Native installation](#native-installation)
- [Isolated installation](#isolated-installation)
- [Parallel SSH service](#parallel-ssh-service)
- [Key generation and deployment](#key-generation-and-deployment)
- [Validation](#validation)
- [Ansible integration](#ansible-integration)
- [Testing strategy](#testing-strategy)
- [Maintenance and rollback](#maintenance-and-rollback)
- [Resources](#resources)
- [References](#references)
- [License](#license)

## Cryptographic foundations

### Three distinct mechanisms

SSH employs public-key cryptography for establishing shared secrets and authenticating both ends of a connection. Bulk data is subsequently protected with symmetric encryption. A key exchange algorithm does not authenticate a user by itself, and a post-quantum authentication key does not automatically guarantee post-quantum session confidentiality.

<a id="cite-nist203"></a><a id="cite-nist204"></a>In August 2024, the National Institute of Standards and Technology (NIST) published standards for ML-KEM, which establishes a shared secret, and ML-DSA, which provides digital signatures. These are different cryptographic primitives ([National Institute of Standards and Technology, 2024a](#ref-nist203), [2024b](#ref-nist204)).

| Mechanism | Example SSH algorithm | Purpose | What must be compatible |
| --- | --- | --- | --- |
| Hybrid key exchange | `mlkem768x25519-sha256` | Establish a session secret | Both SSH endpoints |
| Alternative hybrid key exchange | `sntrup761x25519-sha512` or its older vendor-suffixed identifier | Establish a session secret | Both SSH endpoints |
| Hybrid host authentication | `ssh-mldsa44-ed25519` | Authenticate the server | Client, server and trusted host identity |
| Hybrid user authentication | `ssh-mldsa44-ed25519` | Authenticate the user | Client, server, user key and agent if used |
| Symmetric encryption | `aes256-gcm@openssh.com` | Protect application data | Both endpoints and applicable policy |

~~~mermaid
flowchart LR
    accTitle: Independent cryptographic layers in SSH
    accDescr: The client and server negotiate a hybrid key exchange, verify the server's hybrid host signature and then verify the user's hybrid authentication signature. Symmetric encryption protects the session.
    C["SSH client"] --> K["Hybrid key exchange<br/>ML-KEM-768 + X25519"]
    K --> H["Host authentication<br/>ML-DSA-44 + Ed25519"]
    H --> U["User authentication<br/>ML-DSA-44 + Ed25519"]
    U --> S["Authenticated encrypted session"]
    classDef endpoint fill:#e2e8f0,color:#0f172a,stroke:#475569
    classDef kex fill:#dbeafe,color:#172554,stroke:#1d4ed8
    classDef auth fill:#ccfbf1,color:#134e4a,stroke:#0f766e
    classDef session fill:#dcfce7,color:#14532d,stroke:#15803d
    class C endpoint
    class K kex
    class H,U auth
    class S session
~~~

The diagram is a conceptual sequence. The server's host signature binds its identity to the key exchange transcript; key agreement and host authentication are parts of the same initial SSH exchange.

### Why hybrid signatures?

The composite `mldsa44-ed25519` key type combines freshly generated ML-DSA-44 and Ed25519 key material. It is one SSH identity with two component signature mechanisms. Verification succeeds only when each component signature is valid. Its design preserves classical protection if only the post-quantum primitive fails, and is intended to preserve quantum resistance if only the classical primitive fails. This assumes a sound implementation and no relevant common-mode failure.

<a id="cite-miller"></a>The SSH composite signature format is being developed in the IETF Secure Shell Maintenance working group. The November 2026 document is an Internet-Draft, not a final RFC. It also describes a second composite scheme combining ML-DSA-87 and ECDSA P-384, but this guide does not assume that the latter is supported by the portable OpenSSH release used here. The document requires independent component key material and verification of both signatures ([Miller, 2026](#ref-miller)).

~~~mermaid
flowchart TD
    accTitle: Hybrid SSH signature verification
    accDescr: One newly generated composite identity contains two independent keys. Each signs according to the composite specification. Both signatures must verify.
    A["Composite SSH identity"] --> B["ML-DSA-44"]
    A --> C["Ed25519"]
    B --> D["Verify PQ signature"]
    C --> E["Verify classical signature"]
    D --> F{"Both valid?"}
    E --> F
    F -->|Yes| G["Accept signature"]
    F -->|No| H["Reject signature"]
    classDef pq fill:#ccfbf1,color:#134e4a,stroke:#0f766e
    classDef classical fill:#dbeafe,color:#172554,stroke:#1d4ed8
    classDef decision fill:#fef3c7,color:#422006,stroke:#92400e
    classDef good fill:#dcfce7,color:#14532d,stroke:#15803d
    classDef bad fill:#fee2e2,color:#7f1d1d,stroke:#b91c1c
    class B,D pq
    class C,E classical
    class F decision
    class G good
    class H bad
~~~

Two separate ordinary keys in an authorized-keys file are not equivalent to this composite signature: either authorized key may permit login independently. Similarly, allowing a classical key alongside a composite key is useful for migration but does not enforce post-quantum authentication.

### OpenSSH evolution

<a id="cite-pq"></a>OpenSSH recommends migrating key exchange against retrospective decryption risks. A hybrid KEX is especially important for data with a long confidentiality lifetime ([OpenSSH, n.d.-c](#ref-pq)).

<a id="cite-release"></a>The upstream release notes establish the following milestones. The experimental composite identity format used in releases 10.4 and 10.5 is incompatible with the updated format in 10.6. Regenerate those keys rather than attempting to rename their algorithm identifiers. Portable 10.6p2 also enables the hybrid scheme for CA signature policy and fixes other issues ([OpenSSH, n.d.-d](#ref-release)).

| OpenSSH release | Milestone |
| --- | --- |
| 8.5 | Modern SNTRUP/X25519 hybrid KEX introduced, initially disabled by default |
| 9.0 | Hybrid KEX preferred by default |
| 9.9 | ML-KEM-768/X25519 hybrid KEX introduced |
| 10.0 | ML-KEM-768/X25519 preferred by default |
| 10.1 | Client warning for non-PQ key exchange |
| 10.4 and 10.5 | Experimental ML-DSA-44/Ed25519 signatures using a vendor-specific identifier |
| 10.6 | Updated, enabled composite signature scheme |
| 10.6p2 | Recommended upstream starting point in this guide, including hybrid CA policy support and bug fixes |

Always use a currently maintained release with applicable security fixes. A distribution may backport fixes and features without changing the upstream base version, so version numbers alone are not proof that a package is insecure or lacks a feature.

[Return to navigation](#navigation)

## Platform compatibility

The matrix reflects package indexes and vendor information available on the review date. KEX and signature entries describe expected capabilities based on upstream versions or documented vendor support, not verified results of installed-binary tests.

<a id="cite-debian-client"></a><a id="cite-debian-server"></a>Debian's official backports repository lists both client and server at `1:10.6p2-1~bpo13+1` ([Debian, n.d.-b](#ref-debian-client), [n.d.-c](#ref-debian-server)). <a id="cite-debian-stable"></a>Debian 13's native release uses the 10.0 series ([Debian, n.d.-a](#ref-debian-stable)).

<a id="cite-ubuntu-packages"></a><a id="cite-ubuntu-focal"></a>Ubuntu's published packages retain the 8.9 series on Jammy and the 9.6 series on Noble; the public package search did not establish an official 10.6 backport for either. Focal's extended-support security notice identifies the 8.2 series ([Canonical, n.d.-a](#ref-ubuntu-packages), [2026](#ref-ubuntu-focal)). <a id="cite-ubuntu-lifecycle"></a>Focal requires particular lifecycle attention because standard support ended in 2025; confirm Ubuntu Pro/ESM coverage while planning an OS upgrade ([Canonical, n.d.-b](#ref-ubuntu-lifecycle)).

<a id="cite-fedora"></a><a id="cite-rhel"></a>Fedora's catalog lists 10.6p1 in Fedora 45 and 10.6p2 in Rawhide, whereas RHEL 10 documentation describes the hybrid ML-KEM exchange capability. Do not infer support for the SSH composite user and host signature from a system's generic ML-DSA library or crypto-policy support ([Fedora Project, n.d.](#ref-fedora); [Red Hat, n.d.](#ref-rhel)).

<a id="cite-brew"></a><a id="cite-winrelease"></a>Homebrew publishes 10.6p2 for supported macOS and Linux systems. The most recent Win32-OpenSSH release listed at review was a 10.4.0.0p1 preview, which is explicitly not production-ready ([Homebrew, n.d.](#ref-brew); [Microsoft, n.d.-c](#ref-winrelease)).

| Platform / delivery path | Published or typical upstream base | Expected hybrid KEX | Updated composite authentication | Recommended approach |
| --- | --- | --- | --- | --- |
| Debian 13 native | 10.0p1 series | ML-KEM, SNTRUP | No upstream support | Maintain native packages; opt into backports if needed |
| Debian 13 backports | 10.6p2 | Yes | Expected | First Linux pilot |
| Ubuntu 20.04 LTS / Focal | 8.2p1 series | No modern hybrid upstream | No | Upgrade OS; verify ESM while migration is pending |
| Ubuntu 22.04 LTS / Jammy | 8.9p1 series | SNTRUP available, not default first choice | No | Verify KEX, then newer OS or isolated signed package |
| Ubuntu 24.04 LTS / Noble | 9.6p1 series | SNTRUP preferred | No | Native KEX now; parallel package or VM for composite signatures |
| Linux Mint 22.3 / Zena | Ubuntu Noble 9.6p1 base | SNTRUP expected | No in base series | Native client plus Debian 13 Incus VM, or separate client installation |
| Ubuntu 26.04 LTS | 10.2p1 series in package search | ML-KEM, SNTRUP | No upstream support | Use native KEX; recheck vendor packages |
| Fedora 44 | 10.2p1 | Expected | No upstream support | Native packages; check system crypto policy |
| Fedora 45 | 10.6p1 | Expected | Expected | Test native build and current security fixes |
| RHEL 10 | Vendor-specific | ML-KEM documented | Not established here | Vendor packages and crypto-policy validation |
| macOS system SSH | Depends on OS release | Query installed client | Query installed client | Keep Apple-managed service and binaries intact |
| macOS or Linux Homebrew | 10.6p2 | Expected | Expected | Separate client on supported systems |
| Windows native OpenSSH | Depends on Windows build and servicing | Query installed executable | Not established for production | Native client for compatible sessions; WSL/VM for PQ pilot |
| Windows Win32-OpenSSH preview | 10.4.0.0p1 | Expected | Experimental upstream format only if enabled in build | Laboratory use only; do not deploy for updated hybrid policy |
| Windows with WSL Debian 13 or Linux VM | As installed inside Linux | Expected with appropriate package | Expected with 10.6p2 | Preferred OpenSSH-based Windows client pilot |

An operating system can ship a backported feature, remove an algorithm through a build option, or restrict it through a local system-wide policy. Neither a version from a table nor a successful key generation command proves complete interoperable SSH support.

For an organization requiring a native Windows client or server rather than WSL, vendor-documented alternatives are possible. <a id="cite-bitvise"></a>Bitvise's client release history identifies `ssh-mldsa44-ed25519` support, with a restriction in Windows FIPS mode ([Bitvise, n.d.](#ref-bitvise)). Independently verify the specific client/server release, licence, applicable crypto policy, wire compatibility, and key-management integration. This is an alternative to OpenSSH, not an OpenSSH package upgrade.

[Return to navigation](#navigation)

## Capability discovery

Before changing a system, inventory the exact binaries used by the interactive shell, automation, GUI applications, SSH agent and server service.

### Linux and macOS

~~~bash
command -v ssh
command -v ssh-keygen
command -v ssh-agent
command -v ssh-add
ssh -V

ssh -Q kex | grep -E '^(mlkem|sntrup)'
ssh -Q key | grep -E '^ssh-mldsa'
ssh -Q sig | grep -E '^ssh-mldsa'

ssh -G server.example.org |
  grep -Ei '^(kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms|identityfile) '
~~~

The exact identifier `ssh-mldsa44-ed25519`, without a vendor suffix, is the target of this guide. The presence of `ssh-mldsa44-ed25519@openssh.com` alone denotes the earlier experimental scheme, not the target format.

### Windows PowerShell

~~~powershell
Get-Command ssh, ssh-keygen, ssh-agent -All
ssh -V
ssh -Q kex | Select-String '^(mlkem|sntrup)'
ssh -Q key | Select-String '^ssh-mldsa'
ssh -Q sig | Select-String '^ssh-mldsa'
Get-Service ssh-agent, sshd -ErrorAction SilentlyContinue
~~~

The SSH executable bundled with Git or another application may differ from the Windows system executable. Use an explicit path when reproducibility matters.

### Server-side checks

On a Linux server using a distribution-managed OpenSSH daemon:

~~~bash
sudo /usr/sbin/sshd -t
sudo /usr/sbin/sshd -T |
  grep -Ei '^(kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms|hostkey|casignaturealgorithms|authenticationmethods|authorizedkeysfile) '
~~~

For a configuration with conditional `Match` rules, check the applicable effective configuration with `sshd -T -C user=automa,host=client.example.org,addr=192.0.2.10` and substitute the real connection details. Inspect the paths and arguments of the actual service using `systemctl cat ssh.service` or `systemctl cat sshd.service`. For socket-activated installations also inspect the corresponding socket unit.

The `-Q` output describes implemented algorithms, `ssh -G` describes effective client configuration, and `sshd -T` describes effective server configuration. Only a fresh successful connection establishes what was actually used.

[Return to navigation](#navigation)

## Native installation

### General safety requirements

Before upgrading a remote SSH service:

- Maintain an open authenticated administrative session and a separately tested console or breakglass path.
- Record the installed package versions, active services and listening addresses.
- Back up configuration, authorized keys and host identity material securely. Never expose private host keys in a log, ticket or ordinary repository.
- Simulate package changes and inspect dependency changes.
- Validate the effective daemon configuration, ask the service manager to reload or restart only as required, and test a second fresh connection before disconnecting.
- Keep distribution-managed packages patched even when a separate PQ client is available.

### Debian 13 backports

<a id="cite-backports"></a>Debian backports are an explicit opt-in mechanism. Their packages follow a different maintenance and test model from ordinary stable packages, so use only the required packages and monitor the backports security announcements ([Debian Backports, n.d.](#ref-backports)).

Check existing configuration before adding a repository:

~~~bash
grep -r 'trixie-backports' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
~~~

If not already enabled, create `/etc/apt/sources.list.d/debian-backports.sources`:

~~~deb822
Types: deb
URIs: https://deb.debian.org/debian
Suites: trixie-backports
Components: main
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
~~~

Refresh and inspect:

~~~bash
sudo apt update
apt policy openssh-client openssh-server
apt-cache madison openssh-client openssh-server
~~~

Client-only workstation or Ansible controller:

~~~bash
apt -s install -t trixie-backports openssh-client
sudo apt install -t trixie-backports openssh-client
~~~

For a machine that also runs an SSH server:

~~~bash
apt -s install -t trixie-backports openssh-client openssh-server
sudo apt install -t trixie-backports openssh-client openssh-server
~~~

Review each simulation before executing the following installation command. On a server, inspect and validate the service after the package transaction:

~~~bash
sudo /usr/sbin/sshd -t
systemctl status ssh.service
ssh -V
ssh -Q key | grep -Fx ssh-mldsa44-ed25519
~~~

Package upgrades can reload or restart services automatically. Retain the recovery paths before beginning, not only before a manual restart.

### Ubuntu 20.04, 22.04 and 24.04

Use the release's native repositories. The operational method is similar to Debian, but the repositories and package dependencies are not interchangeable.

~~~bash
. /etc/os-release
printf '%s\n' "$VERSION_CODENAME"
sudo apt update
apt policy openssh-client openssh-server
apt-cache madison openssh-client openssh-server
~~~

Standard security update for a client:

~~~bash
sudo apt install --only-upgrade openssh-client
~~~

On a server with both packages installed:

~~~bash
sudo apt install --only-upgrade openssh-client openssh-server
~~~

If an official Ubuntu backports pocket is already enabled, inspect its candidate packages. The correct suite names are `focal-backports`, `jammy-backports` and `noble-backports`. Example on Noble:

~~~bash
apt -s install -t noble-backports openssh-client openssh-server
~~~

Do not execute a real backports installation unless the simulation and policy output identify an appropriate supported package version. This command may fail or resolve to an older version; it does not obtain OpenSSH 10.6 automatically. Never add Debian repositories or packages intended for a different Ubuntu release.

For Focal, favour OS migration over compiling a new security service on an ageing base. Jammy and Noble can offer meaningful SNTRUP KEX protection even before composite authentication is available.

### Linux Mint 22.3

Linux Mint 22.3 uses the Ubuntu Noble package base. Confirm the upstream Ubuntu codename rather than assuming Mint's codename, Zena, is an Ubuntu archive suite.

~~~bash
. /etc/os-release
printf 'Mint: %s\nUbuntu base: %s\n' "$VERSION_CODENAME" "${UBUNTU_CODENAME:-unknown}"
sudo apt update
apt policy openssh-client openssh-server
sudo apt install --only-upgrade openssh-client
~~~

Keep the system-provided SSH client available. A separate tested OpenSSH client, or a Debian 13 Incus VM described below, provides a practical route to hybrid user keys without destabilizing the workstation.

### Fedora and Red Hat Enterprise Linux

Use the platform repositories rather than importing unsigned RPMs or overriding a hardened distribution's crypto policies.

~~~bash
rpm -q openssh openssh-clients openssh-server
dnf --showduplicates list openssh-clients openssh-server
update-crypto-policies --show
~~~

Client update:

~~~bash
sudo dnf upgrade openssh openssh-clients
~~~

Server update, only on a host with the server installed:

~~~bash
sudo dnf upgrade openssh openssh-clients openssh-server
sudo /usr/sbin/sshd -t
systemctl status sshd.service
~~~

A system-wide crypto policy or FIPS operating mode may restrict an otherwise implemented algorithm. Do not weaken that policy to pass a capability test. Treat compliance as a separate acceptance gate. Use an approved native RPM, a signed internal RPM with appropriate SELinux/PAM integration, or a laboratory VM when a vendor-supported package does not meet the target.

### macOS using Homebrew

Prefer a separate Homebrew client to replacing the system-provided SSH. On a supported macOS system with a trusted Homebrew installation:

~~~bash
brew update
brew info openssh
brew install openssh
~~~

If already installed, use `brew upgrade openssh` instead. Invoke the selected client and key generator directly:

~~~bash
pqbin="$(brew --prefix openssh)/bin"
"$pqbin/ssh" -V
"$pqbin/ssh" -Q key | grep -Fx ssh-mldsa44-ed25519
"$pqbin/ssh-keygen" -t mldsa44-ed25519 -a 100 \
  -f ~/.ssh/id_mldsa44_ed25519
~~~

Use a unique destination filename and strong passphrase when prompted; never overwrite existing keys. The matching agent and helper executables should be used as necessary. Update Homebrew independently of macOS security updates. Apple Remote Login and its server configuration are not automatically upgraded by installing a formula.

### Windows native OpenSSH and WSL

<a id="cite-windows"></a>Microsoft documents installation of OpenSSH as a Windows optional capability. Enable only the client if an inbound SSH service is not needed; use normal Windows servicing for updates ([Microsoft, n.d.-a](#ref-windows)).

From an elevated PowerShell session, inspect:

~~~powershell
Get-WindowsCapability -Online -Name 'OpenSSH*'
Get-Command ssh -All
ssh -V
~~~

If the client capability is absent and the organization permits installing it:

~~~powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
~~~

This installs the Windows-provided capability rather than guaranteeing the current portable upstream release. Do not replace system files with a preview ZIP. For a Windows server, prefer an approved vendor-supported native build and preserve its Windows-specific account handling, service identity and NTFS ACLs.

<a id="cite-wsl"></a>Windows Subsystem for Linux (WSL) offers a Linux userspace in which the Debian package approach can be used after checking the installed distribution ([Microsoft, n.d.-b](#ref-wsl)).

~~~powershell
wsl --list --online
wsl --install -d Debian
~~~

Installation can require elevation, virtualization support and a restart. If a Debian distribution already exists, inspect it rather than creating or replacing it.

In Debian under WSL:

~~~bash
cat /etc/os-release
ssh -V
~~~

Only enable `trixie-backports` after verifying the WSL distribution is Debian 13. Otherwise migrate to the correct release or use an explicitly managed Debian 13 VM. Keep private keys inside the Linux user's home directory, not a broadly accessible Windows-mounted directory such as `/mnt/c`. WSL is a client environment, not automatically a replacement for Windows OpenSSH Server.

[Return to navigation](#navigation)

## Isolated installation

### Architecture and strategy selection

When a supported package does not provide all required capabilities, preserve the native version for operating-system maintenance and recovery. Choose the lowest-complexity additional deployment that meets the capability requirement.

~~~mermaid
flowchart TD
    accTitle: Isolated installation architecture
    accDescr: A distribution-managed SSH stack remains intact. A separate versioned post-quantum stack supplies validated binaries. A staged policy determines which stack handles each connection.
    A["Operating system"] --> B["Native OpenSSH<br/>vendor maintenance"]
    A --> C["Separate PQ delivery"]
    C --> D["Linux VM or WSL"]
    C --> E["Signed native package or isolated prefix"]
    B --> F["Existing SSH / recovery path"]
    D --> G["PQ pilot client or server"]
    E --> G
    G --> H["Verified interoperability"]
    H --> I["Explicit adoption by clients"]
    classDef base fill:#e2e8f0,color:#0f172a,stroke:#475569
    classDef native fill:#dbeafe,color:#172554,stroke:#1d4ed8
    classDef pilot fill:#ccfbf1,color:#134e4a,stroke:#0f766e
    classDef result fill:#dcfce7,color:#14532d,stroke:#15803d
    class A base
    class B,F native
    class C,D,E,G pilot
    class H,I result
~~~

| Method | Operational benefits | Costs or limitations |
| --- | --- | --- |
| Native package | Vendor integration and normal updates | May not offer new algorithms |
| Official backport | Native packaging with newer functionality | Separate support and testing cadence |
| VM or WSL client | Isolates development from the host | Requires maintained guest OS; separate key store |
| Separate Homebrew client | Convenient versioned installation | Separate update process; not native server replacement |
| Signed internal DEB or RPM | Reproducible, auditable fleet delivery | Requires build, security, signing and release stewardship |
| Manual source installation | Flexible test and research environment | Incomplete integration risk, manual maintenance; not preferred for production |

### Debian 13 Incus laboratory on Linux Mint

For an existing Incus controller, confirm available Debian 13 VM aliases first:

~~~bash
incus image list images: debian/13
incus launch images:debian/13 pqssh-dev --vm
incus exec pqssh-dev -- bash
~~~

The guest must be patched and its version checked. Enable the Debian 13 backports repository inside the guest, not on the Mint host. Create an unprivileged test account, generate keys inside that user's trusted guest environment, and validate client-to-server connectivity with a separate laboratory server. Do not copy an SSH private key to a cloned VM template or image.

### Reproducible source build

<a id="cite-portable"></a><a id="cite-install"></a>Portable OpenSSH supports multiple operating systems and includes build guidance for cryptographic libraries, system integration and privilege separation ([OpenSSH, n.d.-a](#ref-install), [n.d.-b](#ref-portable)). An upstream build is not a substitute for native package integration.

The following Linux build recipe is deliberately limited to an isolated build VM and a staged installation tree. It does not overwrite a running SSH service. OpenSSH 10.6p2 is the example version at publication; select a supported, security-reviewed replacement when newer releases are available.

Install build dependencies in the build VM. On Debian/Ubuntu:

~~~bash
sudo apt update
sudo apt install build-essential pkg-config libssl-dev zlib1g-dev libpam0g-dev libfido2-dev curl gnupg ca-certificates
~~~

On Fedora or a suitable Red Hat-based build environment:

~~~bash
sudo dnf install gcc make pkgconf-pkg-config openssl-devel zlib-devel pam-devel libfido2-devel curl gnupg2 ca-certificates
~~~

The exact dependency names, available versions, enabled features and toolchain must be verified on the target release and architecture. The presence of a recent OpenSSL library does not by itself enable SSH composite signatures. Follow the chosen tarball's bundled INSTALL file for its version-specific prerequisites. Do not upgrade a platform's core cryptographic library manually in place.

Obtain the release and detached signature from the official distribution mirror:

~~~bash
version=10.6p2
base=https://cdn.openbsd.org/pub/OpenBSD/OpenSSH/portable
curl --fail --show-error --silent --location --remote-name "$base/openssh-$version.tar.gz"
curl --fail --show-error --silent --location --remote-name "$base/openssh-$version.tar.gz.asc"
~~~

Before importing the release signing key, independently establish its trusted fingerprint through an approved source and compare it with the key published by OpenSSH. Do not trust a signing key solely because it accompanies the download. Use a dedicated verification keyring populated with the independently verified release key. Set the shell variable `verified_keyring` to the absolute path of that prepared, access-restricted GnuPG home before executing verification.

~~~bash
gpg --homedir "${verified_keyring:?Set the approved verification keyring path}" --verify "openssh-$version.tar.gz.asc" "openssh-$version.tar.gz"
~~~

Check the full signing fingerprint against the approved value; a good signature from an untrusted key is insufficient. As an additional integrity check for **10.6p2 specifically**, compare the base64-encoded SHA-256 digest with the official release notes linked in [References](#references):

~~~bash
openssl dgst -sha256 -binary "openssh-$version.tar.gz" | openssl base64 -A
printf '\n'
~~~

Stop on any signature, checksum, provenance or dependency mismatch. For the example release only, the independently published digest at the review date is `muRIcgkM8vBrPPn/FH5/FvMJZxNAdj7S+ZJIOYrinVs=`. Do not reuse it for any other version. Then build as an ordinary user:

~~~bash
tar -xzf "openssh-$version.tar.gz"
cd "openssh-$version"

prefix="/opt/openssh/$version"
./configure \
  --prefix="$prefix" \
  --sysconfdir="$prefix/etc" \
  --with-pam

make -j"$(getconf _NPROCESSORS_ONLN)"
make tests
~~~

Inspect configure output and confirm that the expected crypto library, privilege separation, PAM, and required facilities are enabled. Stop if build or regression tests fail. Some upstream tests require additional dependencies or a prepared test environment. Do not interpret skipped tests as passes.

Check the newly built client directly:

~~~bash
./ssh -V
./ssh -Q kex | grep -Fx mlkem768x25519-sha256
./ssh -Q key | grep -Fx ssh-mldsa44-ed25519
~~~

Prepare a staging tree for package construction:

~~~bash
stage="$(mktemp -d)"
make DESTDIR="$stage" install-nokeys
find "$stage" -type f -print
~~~

Check the release's Makefile and bundled instructions if staging is unsupported. Inspect all staged paths and file modes, particularly setuid helpers and paths outside the version prefix. The build products are not yet a trusted installed SSH service. A source-built daemon also needs the appropriate privilege-separation user and directory, PAM integration, session/authentication helper binaries, runtime directories, service supervision and distribution security controls.

The preferred production next step is to turn the audited staging output into a **signed, distribution-specific DEB or RPM** using an isolated builder. Test the package against an unmodified OS image before promoting it. Record the source digest, signing identity, build options, dependency versions, compiler, architecture, regression results, package manifest, SBOM, security review and package signing information.

A proposed installed layout is:

~~~text
/opt/openssh/
  10.6p2/
    bin/
    sbin/
    libexec/
    etc/
  current -> 10.6p2/
~~~

The prefix and any activation symlink must be root-owned and not writable by ordinary users. Retain versioned helper paths with their corresponding daemon. Install and activate packages atomically through a controlled release process; do not assemble a privileged installation by copying a user-writable tree directly into place.

[Return to navigation](#navigation)

## Parallel SSH service

When a second SSH daemon is required on an Ubuntu, Debian-family or other Linux server, first use an isolated VM. A separate daemon on an existing server introduces another privileged network service and must be approved independently.

A parallel service can preserve the native daemon on TCP 22 while a validated PQ daemon listens on a separate address and port. Treat 2222 as an illustrative test port, not an inherently secure port.

~~~mermaid
flowchart LR
    accTitle: Parallel SSH service isolation
    accDescr: The recovery service remains on the normal management port. A separately packaged post-quantum service has separate configuration, host identity, authorization and a restricted pilot listener.
    C["Management clients"] --> N["Native sshd<br/>TCP 22"]
    P["Validated PQ clients"] --> Q["PQ sshd<br/>TCP 2222 pilot"]
    N --> R["Existing trust and recovery policy"]
    Q --> S["Separate host key and test authorization"]
    classDef native fill:#dbeafe,color:#172554,stroke:#1d4ed8
    classDef pq fill:#ccfbf1,color:#134e4a,stroke:#0f766e
    class C,N,R native
    class P,Q,S pq
~~~

### Separate configuration

The following illustrative configuration is for a Linux laboratory with a **properly installed and reviewed** compatible OpenSSH package under `/opt/openssh/10.6p2`. It requires an existing unprivileged `automa` user, independently configured privilege separation and PAM, a root-owned `/etc/openssh-pq` directory, a valid hybrid host key and a separately provisioned public-key allowlist. Change paths only to match the installed package.

Create `/etc/openssh-pq/sshd_config` as a root-owned file:

~~~sshconfig
Port 2222
ListenAddress 127.0.0.1
PidFile /run/openssh-pq/sshd.pid

HostKey /etc/openssh-pq/ssh_host_mldsa44_ed25519_key
HostKeyAlgorithms ssh-mldsa44-ed25519
KexAlgorithms mlkem768x25519-sha256
PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519

PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
AuthenticationMethods publickey
UsePAM yes
StrictModes yes
AllowUsers automa
AuthorizedKeysFile .ssh/authorized_keys_pq

AllowAgentForwarding no
AllowTcpForwarding no
X11Forwarding no
PermitTunnel no
Subsystem sftp internal-sftp
LogLevel VERBOSE
~~~

The loopback listener prevents unintended direct exposure during initial local testing. Only after validation and approval, replace it with a specific management address, restrict ingress to approved sources using the existing firewall framework, and configure any necessary SELinux or AppArmor policies. Do not disable mandatory access controls.

The separate allowlist is intentional: adding a new key to the native authorization file need not grant access to the stricter pilot service. Provision the file for the correct owner with mode 0600 under a mode 0700 directory. Do not replace existing unrelated authorized keys.

### Service supervision

A proposed systemd unit for the lab is `/etc/systemd/system/sshd-pq.service`. It assumes the entire versioned package, including the matching privileged helpers, is already installed and configured. It is not a universal vendor service definition.

~~~ini
[Unit]
Description=Isolated post-quantum SSH pilot
After=network.target

[Service]
Type=simple
RuntimeDirectory=openssh-pq
RuntimeDirectoryMode=0755
ExecStartPre=/opt/openssh/10.6p2/sbin/sshd -t -f /etc/openssh-pq/sshd_config
ExecStart=/opt/openssh/10.6p2/sbin/sshd -D -e -f /etc/openssh-pq/sshd_config
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure

[Install]
WantedBy=multi-user.target
~~~

Generate the hybrid host key first using the installed matching `ssh-keygen` (see the next section), install the pilot user's key, and verify required directories and PAM policy. Check configuration before initial activation:

~~~bash
sudo /opt/openssh/10.6p2/sbin/sshd -t -f /etc/openssh-pq/sshd_config
sudo systemd-analyze verify /etc/systemd/system/sshd-pq.service
sudo systemctl daemon-reload
sudo systemctl start sshd-pq.service
sudo systemctl status sshd-pq.service
sudo ss -lntp | grep ':2222'
~~~

The pilot should listen only on the expected loopback address. Test locally and validate logs before exposing any management network listener. Test the native service again. Enable the new service on boot only after acceptance. Security hardening directives, PAM sessions, capability restrictions, SELinux port labels and distribution socket activation need release-specific validation before production use.

[Return to navigation](#navigation)

## Key generation and deployment

### Generate a hybrid user key

<a id="cite-keygen"></a>OpenSSH's key utility supports generating authentication identities using the key-type argument, specifying an output path, setting a passphrase-protection work factor and inspecting fingerprints ([OpenBSD Project, n.d.-a](#ref-keygen)). The current OpenBSD manual may describe newer features than a particular portable build; verify with the installed binary.

Generate on the trusted client as the actual account owner, using the compatible executable identified earlier. On Linux, macOS or WSL:

~~~bash
umask 077
mkdir -p ~/.ssh
chmod 700 ~/.ssh

ssh-keygen -t mldsa44-ed25519 -a 100 \
  -f ~/.ssh/id_mldsa44_ed25519 \
  -C "$(id -un)@$(hostname)-pq-2026"
~~~

Never approve overwriting an existing key. Use a unique filename for each identity or operational purpose. Set a strong passphrase when prompted. The value 100 is an example private-key KDF work factor, not an increase in ML-DSA's cryptographic security parameter; benchmark and set an approved value for each environment.

From PowerShell on a Windows-native implementation that has verified support for the updated algorithm:

~~~powershell
$keyPath = Join-Path $HOME '.ssh\id_mldsa44_ed25519'
New-Item -ItemType Directory -Force (Split-Path $keyPath) | Out-Null
if ((Test-Path $keyPath) -or (Test-Path "$keyPath.pub")) {
    throw 'Key path already exists; choose another filename.'
}
ssh-keygen -t mldsa44-ed25519 -a 100 -f $keyPath -C "$env:USERNAME@$env:COMPUTERNAME-pq-2026"
icacls $keyPath
~~~

The above PowerShell recipe is conditional on a compatible native implementation, not an assertion that the built-in Windows client supports it today. Verify that the private-key NTFS ACL restricts read access according to the vendor's requirements and that the directory is not shared with other users. For WSL, use the Linux recipe inside the guest.

Inspect the Linux or macOS key:

~~~bash
chmod 600 ~/.ssh/id_mldsa44_ed25519
ssh-keygen -lf ~/.ssh/id_mldsa44_ed25519.pub
awk '{print $1}' ~/.ssh/id_mldsa44_ed25519.pub
~~~

Expected type: `ssh-mldsa44-ed25519`.

| File | Purpose |
| --- | --- |
| `~/.ssh/id_mldsa44_ed25519` | Private composite identity; protect with restrictive permissions, encryption and backup |
| `~/.ssh/id_mldsa44_ed25519.pub` | Public composite identity; deploy to authorized servers |

### Agent management

A new key type may require a matching SSH agent. Test direct passphrase-protected use before introducing agent dependencies. For a compatible Unix agent:

~~~bash
ssh-add -t 1h ~/.ssh/id_mldsa44_ed25519
ssh-add -l
~~~

Start or select the intended compatible agent if necessary; do not assume the desktop or Windows system agent understands a new key encoding. Avoid forwarding agents unless a separate documented need and security control justify it. Never transfer private user keys to managed servers merely to enable inbound SSH authentication.

### Deploy the public key

Use an already trusted, authorized method. On a compatible server using the standard `authorized_keys` file:

~~~bash
ssh-copy-id -i ~/.ssh/id_mldsa44_ed25519.pub automa@server.example.org
~~~

Confirm the target account and its existing host identity. If a separate `AuthorizedKeysFile` is configured, provision that exact file using authenticated administrative access instead. The example is deliberately non-destructive: retain existing access until the pilot succeeds. Check the correct ownership, restrictive permissions and file format. Avoid duplicate entries and preserve existing authorization options.

Windows OpenSSH Server typically uses the target user's `.ssh\authorized_keys` for non-administrator accounts, with a separate administrator-key file and ACL requirements when the administrator Match rule applies. Consult the Windows server documentation before deploying; do not assume Unix ownership and mode settings translate to NTFS.

### Generate a hybrid server host key

Host keys establish server identity and are separate from user identities. For the parallel Linux example, generate the key **on the server** with its compatible key generator, after ensuring the directory exists and the target filenames are not present:

~~~bash
sudo install -d -m 0700 -o root -g root /etc/openssh-pq
sudo /opt/openssh/10.6p2/bin/ssh-keygen -t mldsa44-ed25519 -N '' \
  -f /etc/openssh-pq/ssh_host_mldsa44_ed25519_key

sudo chmod 600 /etc/openssh-pq/ssh_host_mldsa44_ed25519_key
sudo /opt/openssh/10.6p2/bin/ssh-keygen -lf \
  /etc/openssh-pq/ssh_host_mldsa44_ed25519_key.pub
~~~

Host service keys are normally not passphrase-protected because unattended daemon startup requires them. Protect the file as root-owned sensitive material, including in encrypted backup and restore procedures. Do not share host private keys between unrelated servers or cloned images.

For a native service, use the matching distribution key generator and a suitable `/etc/ssh/` host key path. Review the existing `HostKey` configuration first: adding an explicit `HostKey` can replace implicit default key paths. Preserve old identities as required during migration.

<a id="cite-sshd-config"></a>Add the new host key path to the existing daemon configuration only after inspecting its platform-specific include and precedence behavior. Validate the configuration and ensure the requested host algorithms are actually in policy ([OpenBSD Project, n.d.-c](#ref-sshd-config)).

### Establish trust in the new host identity

Obtain the public host key and SHA-256 fingerprint through a previously trusted management channel or the server console. Compare them independently and populate the client known-hosts file for the real destination name.

For a nonstandard port, the known-hosts lookup typically uses `[hostname]:2222`. For loopback local testing, the entry would begin with `[127.0.0.1]:2222`, followed by the validated key type and base64 public-key data. Use a trusted provisioning process to append the actual public key. Do not paste a placeholder as if it were a key.

A scan using `ssh-keyscan` is discovery, not trust establishment. Never disable host-key checking, blindly accept replacement keys or delete the whole known-hosts store to make the test pass.

### Host-specific policy

<a id="cite-ssh-config"></a>OpenSSH's client configuration allows separate restrictions for allowable key exchanges, server host keys and user signature algorithms ([OpenBSD Project, n.d.-b](#ref-ssh-config)). Prefer host-specific configuration. Place a specific entry ahead of broad matching entries where necessary, because the first obtained value generally applies.

Initial preferred policy, retaining defaults for fallback:

~~~sshconfig
Host pq-pilot
    HostName server.example.org
    User automa
    IdentityFile ~/.ssh/id_mldsa44_ed25519
    IdentitiesOnly yes
    KexAlgorithms ^mlkem768x25519-sha256
    HostKeyAlgorithms ^ssh-mldsa44-ed25519
    PubkeyAcceptedAlgorithms ^ssh-mldsa44-ed25519
    StrictHostKeyChecking yes
    ForwardAgent no
~~~

Use this configuration only on a client that recognizes each algorithm. Older clients can reject unfamiliar options or lists. The caret moves the selected algorithm to the preferred front of the default list; it does not forbid classical fallback. Once the peer and trust state are verified, use strict lists without the caret:

~~~sshconfig
Host pq-strict
    HostName server.example.org
    User automa
    IdentityFile ~/.ssh/id_mldsa44_ed25519
    IdentitiesOnly yes
    KexAlgorithms mlkem768x25519-sha256
    HostKeyAlgorithms ssh-mldsa44-ed25519
    PubkeyAcceptedAlgorithms ssh-mldsa44-ed25519
    PreferredAuthentications publickey
    StrictHostKeyChecking yes
    ForwardAgent no
~~~

If both peers require only hybrid KEX but still use classical authentication during migration, omit the strict host/user signature requirements and explicitly record the partial policy. Older hybrid SNTRUP identifiers differ across versions; require only a mutually supported and approved identifier.

### Certificate-based SSH

SSH certificates introduce a further signature decision: the CA that attests a host or user key. A hybrid leaf identity signed by a classical CA does not independently make the trust chain quantum-resistant. Portable OpenSSH 10.6p2 permits the updated composite scheme as a CA signature algorithm. Test signing, issuing, verifying, expiration, revocation, CA rotation, agent support and `CASignatureAlgorithms` independently before introducing hybrid certificates into production.

This guide's strict raw-key pilot does not establish a certificate-based trust chain or FIPS 140 validation.

[Return to navigation](#navigation)

## Validation

### Prove the three mechanisms on a fresh connection

Run with the intended SSH client and actual target, after trusted host-key provisioning. On a Unix client, the following diagnostic test intentionally ignores persistent client configuration and disables connection reuse and the agent so the selected key file is exercised directly. The private-key passphrase may be requested.

~~~bash
ssh -F /dev/null -vvv \
  -o ControlMaster=no -o ControlPath=none \
  -o IdentityAgent=none -o IdentitiesOnly=yes \
  -o StrictHostKeyChecking=yes \
  -o KexAlgorithms=mlkem768x25519-sha256 \
  -o HostKeyAlgorithms=ssh-mldsa44-ed25519 \
  -o PubkeyAcceptedAlgorithms=ssh-mldsa44-ed25519 \
  -o PreferredAuthentications=publickey \
  -i ~/.ssh/id_mldsa44_ed25519 \
  automa@server.example.org
~~~

For the local parallel-service example, use `-p 2222 automa@127.0.0.1` from a trusted client environment on the lab server and provision the matching known-hosts entry in advance. If the destination depends on a configured jump host, use an explicit validated proxy configuration instead of blindly running this isolated diagnostic command.

A successful fresh connection must exhibit all of the following:

| Validation target | Evidence sought |
| --- | --- |
| KEX | Negotiated `mlkem768x25519-sha256` |
| Host signature | Negotiated `ssh-mldsa44-ed25519` host-key algorithm |
| Host trust | Validated expected host-key fingerprint |
| User key | The selected composite public key is accepted and used |
| Authentication | Successful completion using public-key authentication |
| Fallback | No classical KEX, host signature or user-signature substitution |

Debug output varies by version. An offered key alone is not evidence of accepted authentication, and a host key listed in configuration is not proof it was negotiated. Confirm the server logs when possible. Sanitize diagnostic logs before sharing because they can expose hostnames, identities, environment details and network topology.

### Acceptance levels

| Level | Required observations | Interpretation |
| --- | --- | --- |
| PQ0 | No verified hybrid mechanism | Classical or unknown |
| PQ1 | Hybrid KEX only | PQ-oriented confidentiality from retrospective decryption; classical authentication remains |
| PQ2 | Hybrid KEX and verified hybrid user authentication | Partial identity migration; server authentication may still be classical |
| PQ3 | Hybrid KEX, hybrid server identity and hybrid user signature; trusted host key and no classical fallback | Target raw-key transport and authentication policy |
| PQ4 | PQ3 plus independently validated hybrid CA trust chain where certificates are used, operational controls and recovery tests | Proposed organization-specific mature deployment |

These levels are a proposed engineering classification for this guide, not an official NIST or OpenSSH standard. For every bastion or SSH-terminating gateway, determine which actual connections are established and validate each relevant leg separately. An end-to-end SSH session through a TCP forwarding jump host is not equivalent to a gateway that terminates and recreates SSH sessions.

### Negative tests

In a lab, deliberately test a legacy client against a strict PQ-only listener, an incorrect host key, an unauthorized key, an incompatible agent and a server that lacks the hybrid signature. Each should fail in the anticipated way without weakening policy. Confirm native recovery access separately.

[Return to navigation](#navigation)

## Ansible integration

For a modular cross-distribution provisioning framework, keep post-quantum enablement separate from the existing SSH baseline role. The baseline should remain usable on systems without the target composite implementation.

<a id="cite-ansible"></a>Use the native `ansible.builtin.ssh` connection plugin and select the expected client binary explicitly when running a parallel installation. The plugin provides executable and SSH argument settings for this purpose ([Ansible Community, n.d.](#ref-ansible)). Do not assume Paramiko, libssh, Python SSH libraries, or a third-party credential manager support the same algorithms.

### Proposed role architecture

A new role, for example `steelcj-openssh-pq`, could implement common discovery and validation with distribution-specific installation adapters. These are proposed interfaces, not existing role variables.

~~~mermaid
flowchart TD
    accTitle: Capability-driven Ansible role
    accDescr: Discover the platform and actual capabilities, select a package strategy, make a staged deployment, validate fresh connectivity, and only then enforce policy with rollback available.
    A["Controller preflight"] --> B["Remote platform and recovery checks"]
    B --> C{"Installation strategy"}
    C --> D["Native"]
    C --> E["Official backport"]
    C --> F["Approved internal package"]
    C --> G["Report unsupported / defer"]
    D --> H["Install and validate binaries"]
    E --> H
    F --> H
    H --> I["Provision public keys and host trust"]
    I --> J["Test fresh SSH connection"]
    J --> K{"Acceptance gate"}
    K -->|Pass| L["Promote policy"]
    K -->|Fail| M["Rollback / stop rollout"]
    classDef discover fill:#dbeafe,color:#172554,stroke:#1d4ed8
    classDef gate fill:#fef3c7,color:#422006,stroke:#92400e
    classDef action fill:#ccfbf1,color:#134e4a,stroke:#0f766e
    classDef good fill:#dcfce7,color:#14532d,stroke:#15803d
    classDef stop fill:#fee2e2,color:#7f1d1d,stroke:#b91c1c
    class A,B discover
    class C,K gate
    class D,E,F,H,I,J action
    class L good
    class G,M stop
~~~

Suggested defaults:

~~~yaml
openssh_pq_enabled: false
openssh_pq_install_method: auto
openssh_pq_preferred_version: "10.6p2"
openssh_pq_install_prefix: /opt/openssh
openssh_pq_parallel_service: true
openssh_pq_port: 2222
openssh_pq_preserve_native: true
openssh_pq_require_hybrid_kex: true
openssh_pq_require_hybrid_host_auth: false
openssh_pq_require_hybrid_user_auth: false
openssh_pq_fail_if_required_capability_missing: true
~~~

The `auto` strategy should select only an approved native, official backport or trusted internal-package adapter. It should report unsupported when none qualifies, not silently add a repository, compile code on a production machine or downgrade an explicitly required capability. Source compilation belongs in the controlled package build pipeline.

### Inventory example

Use a controller running a validated compatible OpenSSH client on Debian 13 or a separate installation. The following inventory assumes a trusted hybrid host key is already provisioned, the target is accessible, and the correct private key is available locally. Adapt the connection port and host address to the real service.

~~~yaml
all:
  children:
    pq_pilot:
      hosts:
        pq-server.example.org:
          ansible_port: 22
      vars:
        ansible_user: automa
        ansible_connection: ssh
        ansible_ssh_executable: /usr/bin/ssh
        ansible_ssh_private_key_file: ~/.ssh/id_mldsa44_ed25519
        ansible_ssh_transfer_method: sftp
        ansible_ssh_args: >-
          -o ControlMaster=no
          -o ControlPath=none
        ansible_ssh_common_args: >-
          -o IdentitiesOnly=yes
          -o StrictHostKeyChecking=yes
          -o KexAlgorithms=mlkem768x25519-sha256
          -o HostKeyAlgorithms=ssh-mldsa44-ed25519
          -o PubkeyAcceptedAlgorithms=ssh-mldsa44-ed25519
          -o PreferredAuthentications=publickey
~~~

For an isolated installation, configure the corresponding `ansible_ssh_executable`, `ansible_sftp_executable` and, if used, `ansible_scp_executable` consistently. Test passphrase unlock using a compatible agent or approved credential mechanism. Do not place private keys or plaintext passphrases in inventory or Git.

Test reachability and file transfer:

~~~bash
ansible -i inventory.yml pq_pilot -m ansible.builtin.ping -vvv
~~~

This is an Ansible module execution test, not ICMP ping or full cryptographic validation. Verify the direct diagnostic connection as well, and test an actual file transfer, privilege escalation where permitted and application-specific operations.

### Layered deployment

| Layer | Responsibility |
| --- | --- |
| Bootstrap | Establish independently recoverable, hardened SSH access |
| Secure baseline | Patch native SSH, preserve named administrative accounts, firewall and logging |
| Discover | Capture actual algorithm availability and effective policy |
| Install | Apply an approved distribution-specific package strategy |
| Identity | Generate keys on the correct endpoints; provision public keys and verified host trust |
| Verify | Validate fresh KEX, host signature, user signature, agent and transfer |
| Enforce | Restrict algorithms only for approved hosts and clients |
| Maintain | Patch, rotate, test, audit and roll back through a documented release process |

For an existing framework using `initial`, `automa` and `breakglass`, use the existing administrative path to install the pilot, run normal automation as `automa`, and retain an independent, tightly restricted recovery method. Reassess whether classical recovery access can remain in the final threat model. Do not make the same strict SSH endpoint the only rollback channel.

Implement change batches using small canary groups, for example `serial: 1` initially, explicit connection checks from the controller, verified backup state and manual or externally orchestrated promotion gates. A rescue block cannot repair a host if all SSH connectivity has been lost.

[Return to navigation](#navigation)

## Testing strategy

### Platform and architecture matrix

Use clean VM snapshots with known package provenance. Test amd64 and arm64 independently where the intended fleet uses both.

| Laboratory target | Primary path to evaluate |
| --- | --- |
| Debian 13 | Official backport and native rollback plan |
| Ubuntu 20.04 | Lifecycle and ESM; compatibility discovery and OS migration |
| Ubuntu 22.04 | Native SNTRUP KEX; isolated package if the OS remains required |
| Ubuntu 24.04 | Native hybrid KEX; approved parallel client/server package |
| Mint 22.3 | Host native client; Incus guest or isolated controller client |
| Fedora 45 | Updated native package; crypto policy and agent behaviour |
| RHEL 10 | Vendor KEX and policy; investigate supported composite delivery |
| macOS | System SSH and separately installed client; Intel/Apple Silicon as applicable |
| Windows | Native client capabilities, WSL Debian 13 client, and Windows-native alternative if required |

Check local image availability before launching guests; do not assume every older or every architecture-specific image remains published. For example, use `incus image list images: ubuntu/24.04` before launching a matching VM.

### Test cases

| Category | Required checks |
| --- | --- |
| Supply chain | Signed source/package, approved repository, manifest, version, dependency tracking |
| Installation | Native and isolated binaries selected correctly; service and runtime paths valid |
| User identities | Generation, fingerprints, protected key files, direct login and compatible agent |
| Host identities | Independent generation, authenticated distribution, changed-key rejection |
| KEX | Positive hybrid negotiation and rejection of classical-only peers under strict policy |
| Authorization | Correct account and allowlist; unauthorized key and password fallback rejected |
| Interoperability | Linux, macOS and Windows paths actually exercised against intended peers |
| Automation | Native Ansible SSH, SFTP transfers, idempotence and fresh connection establishment |
| Security controls | PAM, SELinux/AppArmor, FIPS policy where required, firewall, logging, least privilege |
| Performance | Login latency, bandwidth, CPU and memory under expected connection load |
| Resilience | Restart and reboot, console recovery, atomic upgrade and tested rollback |
| Lifecycle | Security advisory handling, key rotation, revocation and package rebuild |

Record measured values rather than assuming a performance overhead. Compare classical and hybrid configurations on the same hardware, workload and network. Composite keys and signatures are larger than Ed25519 alone; evaluate impact on constrained systems, connection-heavy automation, storage and key-management tooling.

A source-controlled test report should capture platform, architecture, installed package versions, exact binary path, effective algorithm policy, negotiated results, test outcome, residual risk and evidence location. Never record private keys or passphrases in reports.

[Return to navigation](#navigation)

## Maintenance and rollback

### Promotion and recovery checklist

- [ ] Assign responsibility for native and secondary package updates.
- [ ] Retain a tested independently authenticated recovery path.
- [ ] Verify all clients, servers, agents, bastions and automation dependencies.
- [ ] Verify native and pilot host trust independently.
- [ ] Test strict raw-key or certificate policies through fresh connections.
- [ ] Verify expected failure behaviour for incompatible clients.
- [ ] Review firewall, service supervision, logging and crypto policy.
- [ ] Record security exceptions with an owner and expiration date.
- [ ] Test restart, reboot and rollback in an isolated environment.
- [ ] Promote only verified hosts; retire classical authorization when justified.

For the parallel systemd lab service, disabling the new daemon can restore the original topology without changing its native service:

~~~bash
sudo systemctl disable --now sshd-pq.service
sudo systemctl status ssh.service
~~~

Use the appropriate native service name. If ingress was added for the pilot, remove only the specifically approved pilot firewall rule through the existing firewall management process. Preserve configuration and key evidence for incident review without exposing private material.

For a package-based native upgrade, rollback is distribution-specific and can reintroduce security vulnerabilities or dependency inconsistencies. Test the package restoration plan in a VM beforehand; prefer a known-good supported version, documented configuration restoration and authorized console recovery. Do not blindly pin an old version or force package downgrades on remote production systems.

### Remaining risks

Post-quantum algorithms do not address credential theft, compromised endpoints, unsafe agent forwarding, malicious administrators, implementation bugs, supply-chain compromise or overly broad authorization. Emerging SSH signatures may change during standardization. Older experimental keys are a concrete example of why a crypto-agile architecture should be able to regenerate identities, distribute trust and change algorithms without changing the rest of the operating system.

An algorithm built from NIST-standardized primitives does not by itself make an SSH implementation or deployment FIPS 140 validated. Confirm accreditation requirements, vendor claims, applicable crypto policy and cryptographic module boundaries separately.

### Recommendation

For a cross-platform infrastructure project, adopt a staged hybrid posture:

- Start by verifying hybrid KEX on every endpoint that already supports it.
- Make Debian 13 backports the first Linux raw-key PQ3 pilot platform.
- Keep Ubuntu and Mint operating-system SSH packages native; use a Debian 13 VM or verified separately packaged OpenSSH for early composite-authentication testing.
- Test macOS with Homebrew's separate client and Windows with a supported Linux guest or WSL distribution.
- Use validated native packages on Fedora and Red Hat-family systems wherever available.
- Prefer signed, target-specific DEB/RPM delivery for production over ad hoc remote source compilation.
- Move enforcement into a capability-gated Ansible layer only after recovery, trust and interoperability tests pass.

The objective is not to give every machine the same OpenSSH version at any cost. It is to achieve a measurable cryptographic policy on each supported connection while preserving operating-system integrity and reproducible operations.

[Return to navigation](#navigation)

## Resources

- [OpenSSH release notes](https://www.openssh.org/releasenotes.html)
- [Portable OpenSSH source repository](https://github.com/openssh/openssh-portable)
- [OpenSSH post-quantum cryptography guidance](https://www.openssh.org/pq.html)
- [IETF SSH Maintenance working group](https://datatracker.ietf.org/wg/sshm/about/)
- [Debian Backports](https://backports.debian.org/)
- [Debian package tracker for OpenSSH](https://tracker.debian.org/pkg/openssh)
- [Ubuntu security notices](https://ubuntu.com/security/notices)
- [Fedora package catalog](https://packages.fedoraproject.org/pkgs/openssh/)
- [Homebrew OpenSSH formula](https://formulae.brew.sh/formula/openssh)
- [Microsoft Win32-OpenSSH release repository](https://github.com/PowerShell/Win32-OpenSSH/releases)
- [Ansible documentation](https://docs.ansible.com/projects/ansible-core/2.20/)
- [Incus documentation](https://linuxcontainers.org/incus/docs/main/)

[Return to navigation](#navigation)

## References

References use APA 7 author-date style with direct links to the sources and reciprocal links to the corresponding in-text citations. Markdown-generated heading anchors are used for section navigation; explicit anchors identify citation and reference positions within paragraphs.

<a id="ref-ansible"></a>
Ansible Community. (n.d.). *ansible.builtin.ssh connection: Connect via SSH client binary (Ansible Core 2.20 documentation).* Retrieved December 18, 2026, from <https://docs.ansible.com/projects/ansible-core/2.20/collections/ansible/builtin/ssh_connection.html> [Return to citation](#cite-ansible).

<a id="ref-bitvise"></a>
Bitvise. (n.d.). *Bitvise SSH Client version history.* Retrieved December 18, 2026, from <https://bitvise.com/ssh-client-version-history> [Return to citation](#cite-bitvise).

<a id="ref-ubuntu-packages"></a>
Canonical. (n.d.-a). *Ubuntu package search results: openssh-client.* Retrieved December 18, 2026, from <https://packages.ubuntu.com/search?keywords=openssh-client> [Return to citation](#cite-ubuntu-packages).

<a id="ref-ubuntu-lifecycle"></a>
Canonical. (n.d.-b). *Ubuntu release cycle.* Retrieved December 18, 2026, from <https://ubuntu.com/about/release-cycle> [Return to citation](#cite-ubuntu-lifecycle).

<a id="ref-ubuntu-focal"></a>
Canonical. (2026, March 12). *USN-8090-2: OpenSSH vulnerabilities.* <https://ubuntu.com/security/notices/USN-8090-2> [Return to citation](#cite-ubuntu-focal).

<a id="ref-debian-stable"></a>
Debian. (n.d.-a). *Package: openssh-client (trixie).* Retrieved December 18, 2026, from <https://packages.debian.org/trixie/openssh-client> [Return to citation](#cite-debian-stable).

<a id="ref-debian-client"></a>
Debian. (n.d.-b). *Package: openssh-client (trixie-backports).* Retrieved December 18, 2026, from <https://packages.debian.org/trixie-backports/openssh-client> [Return to citation](#cite-debian-client).

<a id="ref-debian-server"></a>
Debian. (n.d.-c). *Package: openssh-server (trixie-backports).* Retrieved December 18, 2026, from <https://packages.debian.org/trixie-backports/openssh-server> [Return to citation](#cite-debian-server).

<a id="ref-backports"></a>
Debian Backports. (n.d.). *Instructions.* Retrieved December 18, 2026, from <https://backports.debian.org/Instructions/> [Return to citation](#cite-backports).

<a id="ref-fedora"></a>
Fedora Project. (n.d.). *openssh.* Retrieved December 18, 2026, from <https://packages.fedoraproject.org/pkgs/openssh/openssh/> [Return to citation](#cite-fedora).

<a id="ref-brew"></a>
Homebrew. (n.d.). *openssh.* Homebrew Formulae. Retrieved December 18, 2026, from <https://formulae.brew.sh/formula/openssh> [Return to citation](#cite-brew).

<a id="ref-windows"></a>
Microsoft. (n.d.-a). *Get started with OpenSSH Server for Windows.* Microsoft Learn. Retrieved December 18, 2026, from <https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse> [Return to citation](#cite-windows).

<a id="ref-wsl"></a>
Microsoft. (n.d.-b). *Install WSL.* Microsoft Learn. Retrieved December 18, 2026, from <https://learn.microsoft.com/en-us/windows/wsl/install> [Return to citation](#cite-wsl).

<a id="ref-winrelease"></a>
Microsoft. (n.d.-c). *Win32-OpenSSH releases* [Software release history]. GitHub. Retrieved December 18, 2026, from <https://github.com/PowerShell/Win32-OpenSSH/releases> [Return to citation](#cite-winrelease).

<a id="ref-miller"></a>
Miller, D. (2026, November 17). *Post-quantum composite signatures in SSH* (Internet-Draft draft-ietf-sshm-composite-sigs-01). Internet Engineering Task Force. <https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/01/> [Return to citation](#cite-miller).

<a id="ref-nist203"></a>
National Institute of Standards and Technology. (2024a). *Module-lattice-based key-encapsulation mechanism standard* (FIPS 203). U.S. Department of Commerce. <https://doi.org/10.6028/NIST.FIPS.203> [Return to citation](#cite-nist203).

<a id="ref-nist204"></a>
National Institute of Standards and Technology. (2024b). *Module-lattice-based digital signature standard* (FIPS 204). U.S. Department of Commerce. <https://doi.org/10.6028/NIST.FIPS.204> [Return to citation](#cite-nist204).

<a id="ref-keygen"></a>
OpenBSD Project. (n.d.-a). *ssh-keygen(1).* OpenBSD manual pages. Retrieved December 18, 2026, from <https://man.openbsd.org/ssh-keygen> [Return to citation](#cite-keygen).

<a id="ref-ssh-config"></a>
OpenBSD Project. (n.d.-b). *ssh_config(5).* OpenBSD manual pages. Retrieved December 18, 2026, from <https://man.openbsd.org/ssh_config> [Return to citation](#cite-ssh-config).

<a id="ref-sshd-config"></a>
OpenBSD Project. (n.d.-c). *sshd_config(5).* OpenBSD manual pages. Retrieved December 18, 2026, from <https://man.openbsd.org/sshd_config> [Return to citation](#cite-sshd-config).

<a id="ref-install"></a>
OpenSSH. (n.d.-a). *INSTALL* [Source repository build instructions]. GitHub. Retrieved December 18, 2026, from <https://github.com/openssh/openssh-portable/blob/master/INSTALL> [Return to citation](#cite-install).

<a id="ref-portable"></a>
OpenSSH. (n.d.-b). *Portable release.* Retrieved December 18, 2026, from <https://www.openssh.org/portable.html> [Return to citation](#cite-portable).

<a id="ref-pq"></a>
OpenSSH. (n.d.-c). *Post-quantum cryptography.* Retrieved December 18, 2026, from <https://www.openssh.org/pq.html> [Return to citation](#cite-pq).

<a id="ref-release"></a>
OpenSSH. (n.d.-d). *Release notes.* Retrieved December 18, 2026, from <https://www.openssh.org/releasenotes.html> [Return to citation](#cite-release).

<a id="ref-rhel"></a>
Red Hat. (n.d.). *Considerations in adopting RHEL 10: Security.* Retrieved December 18, 2026, from <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/considerations_in_adopting_rhel_10/security> [Return to citation](#cite-rhel).

[Return to navigation](#navigation)

## License

The document's licensing terms are to be selected by its maintainer. Third-party software, specifications and documentation remain subject to their own terms. The original explanatory text, diagrams and illustrative configuration examples do not imply relicensing or certification of third-party materials.

[Return to navigation](#navigation)
