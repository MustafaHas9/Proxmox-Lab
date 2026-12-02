# Network Architecture

## Overview

I designed my homelab to operate on my existing home network while allowing for future expansion. My goal is to run reliable self-hosted services while building an environment where I can practice networking and systems administration.

I am currently using a Cisco Catalyst 2960CX managed switch and my existing Eero gateway. I plan to introduce a dedicated router and additional switches as the lab grows.

## Current Architecture

![Network Architecture](Images/Net%20Diagram.png)

- Frontier fiber provides internet connectivity.
- The Eero gateway handles routing, DHCP, and household Wi-Fi.
- Additional Eero access points provide mesh Wi-Fi coverage throughout the house.
- The Cisco Catalyst 2960CX connects directly to the main Eero gateway via Ethernet.
- A Dell OptiPlex 7010 runs Proxmox VE and hosts virtual machines.
- The homelab currently shares the household subnet without VLAN segmentation.

### Switch Port Allocation

| Port | Connected Device | Status |
|---|---|---|
| 1 | Proxmox host | Connected |
| 2 | Eero gateway | Connected |
| 3 | Main workstation | Planned |
| 4–8 | Available | Unused |

## IP Address Management (IPAM)

I use the existing household subnet and manage DHCP assignments through the Eero gateway.

| Parameter | Value |
|---|---|
| Network | 192.168.4.0/22 |
| Subnet Mask | 255.255.252.0 |
| Default Gateway | 192.168.4.1 |
| DHCP Server | Eero |

### Addressing Conventions

- DHCP reservations for infrastructure devices and servers that require consistent IP addresses.
- Static IP addresses where necessary, with conflict checks before assignment.
- Dynamic DHCP for regular client devices.
- Docker-managed IP addresses for containers using private bridge networks.

Rather than allocating address ranges in advance, I will document IP assignments as devices and services are configured.

Dedicated subnets and DHCP scopes will be introduced when I implement VLAN segmentation.

## Naming Conventions

I use hostnames based on device roles followed by a numerical identifier. This makes devices easier to identify, manage, and troubleshoot as the lab grows.

| Device Type | Convention | Example |
|---|---|---|
| Switch | swXX | sw01 |
| Router | rtrXX | rtr01 |
| Hypervisor | pveXX | pve01 |
| Docker Host | dockerXX | docker01 |
| Monitoring Server | monitorXX | monitor01 |
| Storage Server | nasXX | nas01 |
| Domain Controller | dcXX | dc01 |

Hostnames will be assigned as devices are configured.

## Virtual Networking

I use Proxmox's Linux bridge (`vmbr0`) to connect virtual machines to the physical network. Each bridged VM has its own MAC address and LAN IP address.

Docker will run inside a dedicated Debian VM rather than directly on the Proxmox host. Containers will use private Docker networks, with services accessible through the VM's LAN IP address and published ports.

I plan to use isolated virtual networks for experiments that do not require access to the household network.

## Network Management and Security

My approach to network management and security includes:

- Using SSH for remote administration.
- Maintaining persistent IP addresses for infrastructure devices.
- Keeping management interfaces off the public internet.
- Isolating potentially disruptive networking experiments.
- Documenting configuration changes and testing through Jira Service Management.
- Validating network connectivity after configuration changes.

## Future Architecture

<!-- Insert future network architecture diagram here -->

I plan to introduce a dedicated router behind the Eero gateway to separate the homelab from the household network. This will give me greater control over routing, network segmentation, and access between devices.

I also plan to add a second managed switch to practice redundant links and more advanced switching configurations.

### Planned Network Features

- VLAN segmentation
- Inter-VLAN routing
- 802.1Q trunking
- LACP EtherChannel
- STP and RSTP
- DHCP scopes
- Access control lists
- Dedicated management and testing networks

### Proposed VLAN Allocation

| VLAN | Purpose | Subnet |
|---|---|---|
| 10 | Management | 10.10.10.0/24 |
| 20 | Servers | 10.10.20.0/24 |
| 30 | Clients | 10.10.30.0/24 |
| 40 | Testing | 10.10.40.0/24 |
| 50 | Storage | 10.10.50.0/24 |
| 60 | DMZ | 10.10.60.0/24 |
| 999 | Unused Native VLAN | None |

These VLANs and subnets are proposed and have not yet been implemented.

I intend to expand the network incrementally, maintaining reliable self-hosted services while creating a separate environment for networking experiments without disrupting household connectivity.
