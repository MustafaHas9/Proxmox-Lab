# Network Architecture

## Overview

I designed my homelab to operate on my existing home network while allowing for future expansion. My goal is to run reliable self-hosted services while building an environment where I can practice networking and systems administration.

I am currently using a Cisco Catalyst 2960CX managed switch and my existing Eero gateway. I plan to introduce a dedicated router and additional switches as the lab grows.

## Current Architecture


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
|
