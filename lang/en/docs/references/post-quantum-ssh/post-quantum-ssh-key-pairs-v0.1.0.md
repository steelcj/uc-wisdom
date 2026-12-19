---
title: "Post-quantum SSH key pairs: Creation, deployment and validation"
dc:
  title: "Post-quantum SSH key pairs"
  language: en-CA
  date: 2026-12-18
  subject: [OpenSSH, post-quantum cryptography, ML-DSA, ML-KEM, Linux]
  description: "A practical guide to hybrid post-quantum SSH authentication and key exchange."
  type: Text
  format: text/markdown
  identifier: post-quantum-ssh-key-pairs-v0.1.0
sat:
  version: 0.1.0
  status: draft
  audience: [system administrators, developers, infrastructure engineers]
---

# Post-quantum SSH key pairs

This guide describes how to create, deploy and verify hybrid post-quantum SSH keys using OpenSSH. It targets Linux Mint, Debian, Ubuntu and Ansible-managed Linux infrastructure. Commands are examples and have not been executed against a live OpenSSH 10.6 server for this guide.

<a id="navigation"></a>

## Navigation

~~~mermaid
flowchart TD
    accTitle: Post-quantum SSH migration
    accDescr: Check compatibility, create a hybrid key, deploy it, verify authentication and key exchange, then migrate server identity and automation.
    A[Understand SSH cryptography] --> B[Check compatibility]
    B --> C{Hybrid signatures supported?}
    C -->|Yes| D[Generate and deploy key]
    C -->|No| E[Retain classical keys and enable hybrid KEX]
    D --> F[Verify connection]
    E --> F
    F --> G[Upgrade host identity]
    G --> H[Integrate automation]
    classDef step fill:#dbeafe,color:#172554,stroke:#1e40af
    classDef decision fill:#fef3c7,color:#422006,stroke:#92400e
    class A,B,D,E,F,G,H step
    class C decision
    click A href "#fundamentals" "Fundamentals"
    click B href "#compatibility" "Compatibility"
    click D href "#creation" "Creation"
    click E href "#key-exchange" "Key exchange"
    click F href "#validation" "Validation"
    click G href "#host-keys" "Host keys"
    click H href "#ansible" "Ansible"
~~~

Accessible text navigation: [Fundamentals](#fundamentals) · [Compatibility](#compatibility) · [Creation](#creation) · [Deployment](#deployment) · [Key exchange](#key-exchange) · [Validation](#validation) · [Host keys](#host-keys) · [Ansible](#ansible) · [Migration policy](#migration-policy) · [Resources](#resources) · [References](#references) · [License](#license).

<a id="fundamentals"></a>

## Fundamentals

SSH uses distinct cryptographic mechanisms for establishing a session secret, authenticating the server and authenticating the user. Hybrid key exchange mitigates the risk that recorded encrypted sessions could be decrypted by future quantum computers. Hybrid signatures address future impersonation risks. Neither mechanism replaces the other. <a id="cite-openssh"></a>[(OpenSSH, n.d.)](#ref-openssh).

| Mechanism | Algorithm example | Purpose |
| --- | --- | --- |
| Hybrid key exchange | `mlkem768x25519-sha256` | Establish a session secret |
| Alternative hybrid key exchange | `sntrup761x25519-sha512` | Establish a session secret |
| Hybrid user signature | `ssh-mldsa44-ed25519` | Authenticate the user |
| Hybrid host signature | `ssh-mldsa44-ed25519` | Authenticate the server |
| Symmetric encryption | `aes256-gcm@openssh.com` | Encrypt session data |

ML-KEM is a key encapsulation mechanism standardized in FIPS 203. ML-DSA is a digital signature algorithm standardized in FIPS 204. The composite SSH signature combines ML-DSA-44 and Ed25519; it is not the same thing as a standalone ML-DSA key or an ML-KEM key. The SSH composite format remains an emerging protocol specification. <a id="cite-nist203"></a>[(National Institute of Standards and Technology [NIST], 2024a)](#ref-nist203); <a id="cite-nist204"></a>[(NIST, 2024b)](#ref-nist204).

[Return to navigation](#navigation)

<a id="compatibility"></a>

## Compatibility

| OpenSSH release | Capability |
| --- | --- |
| 9.0 | Hybrid post-quantum key exchange by default |
| 9.9 | Adds ML-KEM/X25519 key exchange |
| 10.0 | ML-KEM/X25519 becomes preferred |
| 10.1 | Warns about non-post-quantum key exchange |
| 10.4 and 10.5 | Experimental ML-DSA-44/Ed25519 signatures |
| 10.6 | Enables updated hybrid signature format |
| 10.6p2 | Adds hybrid CA signature support; recommended minimum for this guide |

Experimental keys from 10.4 and 10.5 must be regenerated for the updated format. <a id="cite-pqc"></a>[(PQC Handbook contributors, 2026)](#ref-pqc).

On Debian-family systems, check installed and candidate versions:

~~~bash
ssh -V
apt-cache policy openssh-client openssh-server
ssh -Q key | grep -i mldsa
ssh -Q sig | grep -i mldsa
ssh -Q kex | grep -E 'mlkem|sntrup'
~~~

On the server, check `sudo /usr/sbin/sshd -T` and the installed package version. A client capability query does not establish server capability. Distribution backports may change available features independently of the upstream version number.

Linux Mint 22.3 and Debian 13 should not be assumed to ship the required signature implementation. Use supported distribution updates or an isolated test environment with a verified newer OpenSSH package. Do not replace a production SSH daemon with an unverified third-party build or mix distribution repositories just to obtain this feature.

[Return to navigation](#navigation)

<a id="creation"></a>

## Create a hybrid post-quantum user key pair

Run as the ordinary user on the trusted client, not as root on the remote server. Use a unique filename and do not overwrite existing keys.

~~~bash
umask 077
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t mldsa44-ed25519 -a 100 \
  -f ~/.ssh/id_mldsa44_ed25519 \
  -C "$(id -un)@$(hostname)-pq-2026"
~~~

Choose a strong passphrase when prompted. The `-a 100` option increases the private-key passphrase derivation work factor; it does not increase the mathematical strength of the signature algorithm.

| File | Purpose | Permissions |
| --- | --- | --- |
| `~/.ssh/id_mldsa44_ed25519` | Private key; never distribute | 0600 |
| `~/.ssh/id_mldsa44_ed25519.pub` | Public key; deploy to authorized servers | 0644 or more restrictive |

~~~bash
chmod 600 ~/.ssh/id_mldsa44_ed25519
ssh-keygen -lf ~/.ssh/id_mldsa44_ed25519.pub
awk '{print $1}' ~/.ssh/id_mldsa44_ed25519.pub
~~~

The expected public-key type is `ssh-mldsa44-ed25519`. The generator's type argument omits the `ssh-` prefix. If the command reports an unknown key type, upgrade to a compatible implementation; there is no flag that converts an ordinary Ed25519 key into a hybrid key.

[Return to navigation](#navigation)

<a id="deployment"></a>

## Deploy the public key

Keep the existing administrative session open and retain an independent recovery path. Confirm the server supports the hybrid signature before deployment.

~~~bash
ssh-copy-id -i ~/.ssh/id_mldsa44_ed25519.pub automa@server.example.org
~~~

Replace the example hostname and account with real values. The command requires an existing authorized login method. Only the public key belongs in the remote account's `~/.ssh/authorized_keys`.

On the server, as the target user:

~~~bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
~~~

For interactive use, an existing compatible SSH agent can cache the unlocked key for a limited period:

~~~bash
ssh-add -t 1h ~/.ssh/id_mldsa44_ed25519
~~~

Do not enable agent forwarding merely to use the new key. Keep encrypted backups of private keys and test recovery.

[Return to navigation](#navigation)

<a id="key-exchange"></a>

## Configure hybrid post-quantum key exchange

Add a host-specific entry near the beginning of `~/.ssh/config`, before broad matching defaults. OpenSSH generally uses the first obtained value for each configuration option.

~~~sshconfig
Host pq-pilot
    HostName server.example.org
    User automa
    IdentityFile ~/.ssh/id_mldsa44_ed25519
    IdentitiesOnly yes
    KexAlgorithms ^mlkem768x25519-sha256
    PubkeyAcceptedAlgorithms ^ssh-mldsa44-ed25519
    ForwardAgent no
    StrictHostKeyChecking yes
~~~

The caret prioritizes the named algorithm while retaining default alternatives. Use only algorithms supported by the installed client. For older servers, the SNTRUP hybrid may be available under the vendor-suffixed name `sntrup761x25519-sha512@openssh.com`.

A strict KEX policy can be applied to a verified compatible host:

~~~sshconfig
    KexAlgorithms mlkem768x25519-sha256
~~~

Without a shared algorithm the connection fails rather than falling back. The same restriction can be configured on a compatible server with `KexAlgorithms`, but only after testing all administrative clients. <a id="cite-google"></a>[(Google Cloud, 2026)](#ref-google).

[Return to navigation](#navigation)

<a id="validation"></a>

## Validate the connection

~~~bash
ssh -G pq-pilot | grep -E '^(identityfile|kexalgorithms|hostkeyalgorithms|pubkeyacceptedalgorithms) '
ssh -vvv pq-pilot
~~~

Inspect the diagnostic output for the negotiated KEX, server host key algorithm, accepted user key and successful public-key authentication. Do not confuse a key being offered with a key being accepted.

To test hybrid user authentication and KEX without classical signature fallback for the user:

~~~bash
ssh -vv -o KexAlgorithms=mlkem768x25519-sha256 \
  -o PubkeyAcceptedAlgorithms=ssh-mldsa44-ed25519 \
  -o PreferredAuthentications=publickey \
  -o IdentitiesOnly=yes \
  -i ~/.ssh/id_mldsa44_ed25519 automa@server.example.org
~~~

This does not require a hybrid server host key. Verify that separately. A successful connection with hybrid KEX and a classical host key is only a partial migration.

[Return to navigation](#navigation)

<a id="host-keys"></a>

## Create a hybrid server host key

Perform this on a compatible test server with console recovery available. Host keys are separate from user keys. Do not overwrite existing host keys. Check that the target path is unused before generating a new key.

~~~bash
sudo ssh-keygen -t mldsa44-ed25519 -N '' \
  -f /etc/ssh/ssh_host_mldsa44_ed25519_key
sudo ssh-keygen -lf /etc/ssh/ssh_host_mldsa44_ed25519_key.pub
~~~

Host keys normally have no passphrase because the daemon must start unattended. Protect the private file with root ownership and mode 0600.

Add a server configuration drop-in, where supported, such as `/etc/ssh/sshd_config.d/60-pq-hostkey.conf`:

~~~sshconfig
HostKey /etc/ssh/ssh_host_mldsa44_ed25519_key
~~~

Explicit HostKey directives can replace implicit default host-key paths. Ensure existing required host keys remain explicitly configured where necessary. Inspect effective configuration before reloading:

~~~bash
sudo sshd -t
sudo sshd -T | grep -E '^(hostkey|hostkeyalgorithms|pubkeyacceptedalgorithms|kexalgorithms) '
sudo systemctl reload ssh
~~~

The service name may be `sshd` on other distributions. Keep the original session open. Verify the new host public key through a trusted console or authenticated management channel and add it to the client's known_hosts for the actual connection hostname. Do not blindly trust `ssh-keyscan` output or disable host-key checking.

After provisioning trusted host identity, test all three mechanisms together:

~~~bash
ssh -vv -o KexAlgorithms=mlkem768x25519-sha256 \
  -o HostKeyAlgorithms=ssh-mldsa44-ed25519 \
  -o PubkeyAcceptedAlgorithms=ssh-mldsa44-ed25519 \
  -o PreferredAuthentications=publickey \
  -o StrictHostKeyChecking=yes \
  -o IdentitiesOnly=yes \
  -i ~/.ssh/id_mldsa44_ed25519 automa@server.example.org
~~~

[Return to navigation](#navigation)

<a id="ansible"></a>

## Ansible integration

Use the native OpenSSH connection plugin and test the controller's SSH binary. Do not assume Paramiko, libssh or other clients support the same algorithms.

~~~yaml
all:
  children:
    pq_pilot:
      hosts:
        server.example.org:
      vars:
        ansible_user: automa
        ansible_connection: ssh
        ansible_ssh_private_key_file: ~/.ssh/id_mldsa44_ed25519
        ansible_ssh_common_args: >-
          -o IdentitiesOnly=yes
          -o StrictHostKeyChecking=yes
          -o KexAlgorithms=mlkem768x25519-sha256
          -o PubkeyAcceptedAlgorithms=ssh-mldsa44-ed25519
~~~

~~~bash
ansible -i inventory.yml pq_pilot -m ansible.builtin.ping -vvv
~~~

Use a compatible agent for passphrase-protected automation keys. Provision the trusted hybrid host key and then add `-o HostKeyAlgorithms=ssh-mldsa44-ed25519` to the inventory when ready. Test fresh connections rather than reusing pre-existing multiplexed sessions. In a provisioning framework, keep capability discovery, key deployment, host-key trust and strict enforcement as separate stages. Preserve an independently tested breakglass path during transition.

[Return to navigation](#navigation)

<a id="migration-policy"></a>

## Migration policy

- [ ] Inventory client, server, agent, bastion and automation compatibility.
- [ ] Enable and verify hybrid key exchange wherever supported.
- [ ] Generate separate hybrid user keys for pilot accounts.
- [ ] Deploy hybrid public keys alongside existing keys.
- [ ] Establish trusted hybrid server host keys.
- [ ] Test fresh connections and recovery access.
- [ ] Enforce hybrid algorithms for validated host groups.
- [ ] Retire classical authentication keys only after dependencies and recovery paths are ready.
- [ ] Track protocol standardization and vendor security updates.

Hybrid authentication does not prevent stolen private keys, compromised endpoints, malicious administrators or implementation flaws. Retaining classical fallback is a transitional compatibility decision, not a fully enforced post-quantum authentication policy.

[Return to navigation](#navigation)

<a id="resources"></a>

## Resources

- [OpenSSH release notes](https://www.openssh.com/releasenotes.html)
- [OpenBSD ssh-keygen manual](https://man.openbsd.org/ssh-keygen)
- [OpenBSD ssh_config manual](https://man.openbsd.org/ssh_config)
- [OpenBSD sshd_config manual](https://man.openbsd.org/sshd_config)
- [IETF composite SSH signature draft](https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/)
- [Debian OpenSSH package tracker](https://tracker.debian.org/pkg/openssh)

[Return to navigation](#navigation)

<a id="references"></a>

## References

<a id="ref-google"></a>
Google Cloud. (2026). *Best practices for using post-quantum SSH*. https://docs.cloud.google.com/compute/docs/connect/ssh-best-practices/post-quantum-ssh [Return to citation](#cite-google)

<a id="ref-nist203"></a>
National Institute of Standards and Technology. (2024a). *Module-lattice-based key-encapsulation mechanism standard* (FIPS 203). https://doi.org/10.6028/NIST.FIPS.203 [Return to citation](#cite-nist203)

<a id="ref-nist204"></a>
National Institute of Standards and Technology. (2024b). *Module-lattice-based digital signature standard* (FIPS 204). https://doi.org/10.6028/NIST.FIPS.204 [Return to citation](#cite-nist204)

<a id="ref-openssh"></a>
OpenSSH. (n.d.). *OpenSSH post-quantum cryptography*. Retrieved December 18, 2026, from https://www.openssh.org/pq.html [Return to citation](#cite-openssh)

<a id="ref-pqc"></a>
PQC Handbook contributors. (2026, November 5). *OpenSSH enables hybrid ML-DSA signatures*. PQC Handbook. https://pqchandbook.com/news/2026/openssh-hybrid-ml-dsa-signatures/ [Return to citation](#cite-pqc)

[Return to navigation](#navigation)

<a id="license"></a>

## License

License selection is reserved for the document maintainer. No third-party source material is relicensed by this guide.

[Return to navigation](#navigation)
