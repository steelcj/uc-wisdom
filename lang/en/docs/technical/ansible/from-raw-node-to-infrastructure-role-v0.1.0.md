# From Raw Node to Infrastructure Role

## Raw medium to raw node

The primary job of uc-node is to create nodes that uc-controller is able to communicate with using a safe communications channel.

You can think of it as a shim that hands off a raw node with a standardised communications interface.

## Raw node to configured and maintainable infrastructure

The primary job of uc-controller is to configure raw-nodes for their infrastructure roles. That might be a node in the form of a container, a VM or a physical system.

```mermaid
---
title: "From Raw Node to Infrastructure Role"
config:
  theme: dark
  flowchart:
    curve: basis
---
flowchart TB
  accTitle: From raw node to infrastructure role
  accDescr: Containers, virtual machines and physical hardware go to uc-node, which creates a raw node. uc-controller reaches the raw node over a safe communications channel and configures it for its infrastructure role.
  container(["Container"])
  vm(["Virtual machine"])
  physical(["Physical hardware"])

  node("uc-node<br/>creates nodes that uc-controller can communicate with<br/>using a safe communications channel")
  raw(["raw node"])
  controller("uc-controller<br/>configures raw nodes for their infrastructure roles")
  configured(["node configured for its infrastructure role"])

  container --> node
  vm --> node
  physical --> node
  node --> raw
  raw -->|safe communications channel| controller
  controller --> configured

  classDef type fill:#1c2b26,stroke:#10b981,stroke-width:2px,color:#6ee7b7
  classDef tool fill:#25263a,stroke:#6366f1,stroke-width:2px,color:#a5b4fc
  classDef state fill:#1f2937,stroke:#e5e7eb,stroke-width:1px,color:#f9fafb
  class container,vm,physical type
  class node,controller tool
  class raw,configured state
```

## Medium

### Containers

#### Incus

Currently incus (open versions of LXC/LXD) containers running on BTRFS are used for the majority of testing because they are lightweight and very fast making them ideal for a sovereign and low cost testing platform

### Virtual Machines

#### Incus virtual machines

Currently incus virtual machines are also used for testing of non-linux based systems. This makes it easy to test and develop cross platform systems and tools without needing to house physical systems.

#### virtual private servers, droplets and so on

### Physical Systems

#### Laptops, Servers and Mobile Devices

Physical systems are used to test platforms and application prior to releasing stable applications and configurations, whenever this is possible.

## uc-node

uc-node is able to directly or indirectly configure mediums with basic communication requirements.

### Communications

#### Direct communications

##### API

#### Native Commands

##### incus

### Incus

Nothing is needed inside the instance except the Incus agent: no network, no key, no SSH server. The controller reaches it through the Incus API as root. This comes from `inventories/raw/incus.yml` and `inventories/raw/group_vars/incus.yml`:

```yaml
# inventories/raw/incus.yml: finds running instances
plugin: community.general.incus
host_fqdn: false
filters:
  - status=running
```

```yaml
# inventories/raw/group_vars/incus.yml: how to reach them
ansible_connection: community.general.incus
ansible_user: root
```

Incus VMs need the Incus agent running in the guest. `images:` VM images include it, but a VM installed from an ISO may not. `incus exec <vm> -- true` succeeding shows the channel works.

#### SSH

```yaml
---
# what is this file called
#
# path to file
#
initial_username: initial
firewall: steelcj.foomuuri # robertdebock.firewall
ssh_public_key_content: "ssh-ed25519 AAAA... controller"
ssh_port: 22
permitted_ssh_sources: 192.168.1.0/24
# Also required:
#   initial user can use sudo with its password
#   root cannot log in over SSH
#   the firewall accepts only SSH from permitted_ssh_sources, plus DHCP, ping and the ICMP networking needs
```

```yaml
---
# The controller's inventory entry for the node
#
# path to file
#
ansible_connection: ssh
ansible_user: initial
ansible_host: 192.168.1.109
ansible_ssh_private_key_file: ~/.ssh/<controller key>
ansible_ssh_common_args: "-o IdentitiesOnly=yes"   # offer only that key
```

#### Wireguard

 This might be in the form of incus commands in order to spin up incus resources and configure them for safe communications with uc-controller or it could ensure for the configuration of raw nodes created from other installers such as Ventoy, cloud-init, preseeds and so on.
