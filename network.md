# Network Architecture

## Overview

My homelab operates on my existing home network using a Cisco Catalyst 2960CX managed switch, an Eero gateway, and a Proxmox virtualization host.

The goal is to maintain reliable self-hosted services while providing an environment to practice networking, systems administration, infrastructure management, and hybrid cloud connectivity.

## Current Architecture

![Network Architecture](Images/Net%20Diagram.png)

- Frontier fiber provides internet connectivity.
- The Eero gateway handles routing, NAT, DHCP, and household Wi-Fi.
- Additional Eero access points provide mesh Wi-Fi coverage throughout the house.
- The Cisco Catalyst 2960CX provides wired connectivity for the homelab.
- A Dell OptiPlex 7010 runs Proxmox VE and hosts virtual machines.
- The homelab currently shares the household subnet without dedicated VLAN segmentation.

### Network Devices

| Hostname | Device | Role |
|---|---|---|
| R1 | Eero Gateway | Routing, NAT, DHCP, and Wi-Fi |
| sw01 | Cisco Catalyst 2960CX | Layer 2 switching |
| pve01 | Dell OptiPlex 7010 | Proxmox hypervisor |
| dev01 | Debian VM | Remote development environment |
| PC01 | Windows workstation | Administration and daily use |

### Switch Port Allocation

| Interface | Assigned Device | Purpose |
|---|---|---|
| Gi0/1 | pve01 | Hypervisor connectivity |
| Gi0/2 | R1 | Gateway uplink |
| Gi0/4 | PC01 | Workstation access port |
| Remaining interfaces | Unassigned | Reserved for expansion |

### Switch Configuration

The Cisco Catalyst 2960CX is configured with the following features:

- Rapid PVST+ for spanning-tree convergence and Layer 2 loop prevention.
- PortFast on the workstation access port (Gi0/4).
- Global BPDU Guard on PortFast edge ports to prevent unauthorized switches from introducing Layer 2 loops.
- Interface descriptions to identify connected devices.
- Persistent management IP address on the VLAN 1 interface.
- SSH-only remote CLI access using local authentication.
- Two-minute inactivity timeout for remote CLI sessions.
- MOTD banner for administrative access.
- DNS lookup disabled to prevent unintended hostname lookups from the CLI.

## IP Address Management (IPAM)

The homelab currently uses the existing household subnet, with DHCP provided by the Eero gateway.

| Parameter | Value |
|---|---|
| Network | 192.168.4.0/22 |
| Subnet Mask | 255.255.252.0 |
| Default Gateway | 192.168.4.1 |
| Broadcast Address | 192.168.7.255 |
| DHCP Server | Eero |
| Management VLAN | VLAN 1 |

### Addressing Conventions

- Static IP addresses for infrastructure devices where appropriate.
- DHCP reservations for devices that require persistent addressing.
- Dynamic DHCP for regular client devices.
- Docker-managed addressing for future container networks.

IP assignments are documented in the dedicated IPAM inventory, which serves as the single source of truth for device addressing.

Dedicated subnets and DHCP scopes will be introduced when VLAN segmentation is implemented.

## Naming Conventions

Devices are assigned hostnames based on their role and a numerical identifier.

| Device Type | Convention | Example |
|---|---|---|
| Switch | swXX | sw01 |
| Router | R# | R1 |
| Hypervisor | pveXX | pve01 |
| Workstation | PCXX | PC01 |
| Development Server | devXX | dev01 |
| Docker Host | dockerXX | docker01 |
| Monitoring Server | monitorXX | monitor01 |
| Storage Server | nasXX | nas01 |
| Domain Controller | dcXX | dc01 |

Hostnames are assigned as devices and services are deployed.

## Virtual Networking

Proxmox uses a Linux bridge (vmbr0) to connect virtual machines to the physical network. Each bridged VM has its own virtual network interface, MAC address, and LAN IP address.

Virtual machines currently receive network connectivity through the Cisco switch and Eero gateway without requiring a separate NAT layer on the hypervisor.

### Development Environment

dev01 is a Debian virtual machine used for software development and remote access to Claude Code.

- Connected to the physical network through vmbr0.
- Accessible through SSH.
- Uses tmux to maintain terminal sessions independently of SSH connections.
- Supports Claude Code Remote Control without inbound port forwarding.

### Container Networking (Planned)

Docker will run inside a dedicated Debian VM (docker01) rather than directly on the Proxmox host.

Containers will use Docker-managed networks, with selected services accessible through the VM's LAN IP address and published ports.

Isolated virtual networks may also be introduced for experiments that do not require access to the household network.

## Network Management and Security

The current network management approach includes:

- SSH for remote CLI administration.
- Persistent IP addressing for infrastructure devices.
- Rapid PVST+, PortFast, and BPDU Guard on the managed switch.
- Local authentication and administrative session timeouts.
- Keeping homelab management interfaces off the public internet.
- Tracking configuration changes and troubleshooting through Jira Service Management.
- Validating connectivity following infrastructure changes.

## Remote Access and Hybrid Cloud (Planned)

An existing Linode VPS will serve as a jump server for remote access to selected homelab systems.

Tailscale will provide encrypted private connectivity between the Linode VPS and authorized homelab virtual machines without requiring inbound port forwarding on the Eero gateway.

The initial deployment will focus on dev01, with additional systems added as needed.

Planned configuration:

- Tailscale connectivity between Linode and dev01.
- SSH access through the Linode jump server.
- Restricted access between cloud and homelab devices.
- SSH security hardening on the public-facing VPS.
- Potential integration with Azure virtual machines for cloud networking and infrastructure testing.

This architecture has not yet been deployed.

## Future Network Architecture

I plan to introduce a dedicated router behind the Eero gateway to separate the homelab from the household network. This will provide greater control over routing, segmentation, DHCP, and access between devices.

A second managed switch may also be introduced to practice redundant links, link aggregation, and spanning-tree behavior.

### Planned Network Features

- VLAN segmentation
- Inter-VLAN routing
- 802.1Q trunking
- LACP EtherChannel
- Redundant switching and spanning-tree failover testing
- Dedicated DHCP scopes
- Access control lists
- Dedicated management and testing networks
- Hybrid cloud connectivity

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

The network will be expanded incrementally to support additional services and networking experiments without disrupting household connectivity.
