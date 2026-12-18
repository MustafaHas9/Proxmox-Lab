# Proxmox Lab

## Overview

I built this homelab to gain hands-on experience with ticketing systems, virtualization, networking, Linux administration, infrastructure management, and self-hosted services.

The lab is designed to operate 24/7, providing a dedicated software development environment, personal services, and a platform for networking and systems administration projects.

I manage infrastructure changes and troubleshooting through Jira Service Management and maintain technical documentation and IP address inventory through GitHub.

## Physical Lab Setup

![Proxmox Lab](Images/Proxmox%20Homelab.jpg)

*Physical homelab setup featuring the Proxmox server and networking equipment.*

## Hardware

| Device | Specifications | Purpose |
|---|---|---|
| Dell OptiPlex 7010 SFF | Intel i5-3570, 16 GB DDR3 RAM | Proxmox hypervisor |
| 128 GB SATA SSD | Solid-state storage | Hypervisor and development VM |
| 500 GB SATA HDD | Mechanical storage | Planned service and media storage |
| Cisco Catalyst 2960CX | 8-port managed Gigabit switch | Network connectivity and management |
| Raspberry Pi 4 | ARM-based single-board computer | Independent services and monitoring |
| Eero Gateway | Existing household router | Routing, DHCP and wireless connectivity |

## Network Architecture

The lab currently operates on my existing household network. The Cisco Catalyst switch connects directly to the Eero gateway and provides wired connectivity to the Proxmox host.

The Eero gateway handles routing and DHCP, while the Cisco switch provides Layer 2 connectivity and remote management through SSH.

Infrastructure devices use persistent IP addresses through either static configuration or DHCP reservations. IP assignments and device information are maintained in a separate IPAM document.

### Physical Networking

- Gigabit Ethernet connectivity between infrastructure devices.
- Managed Cisco switch with SSH administration.
- Custom-length Ethernet cable fabrication and continuity testing.
- Documented switch port assignments and device connectivity.
- Planned cable organization and labeling.

The network is designed to support future expansion without requiring a complete redesign of the existing infrastructure.

## Virtualization

Proxmox VE runs directly on the Dell OptiPlex and provides centralized management of virtual machines, storage, and virtual networking.

Virtual machines connect to the physical network through the Proxmox Linux bridge (`vmbr0`), allowing each VM to maintain its own IP address and network identity.

### Virtual Machine Inventory

| Hostname | Operating System | CPU | RAM | Storage | Status |
|---|---|---|---|---|---|
| dev01 | Debian 13 | 2 vCPUs | 4 GB | 40 GB SSD | Provisioned |
| docker01 | Debian | 2 vCPUs | 4 GB | HDD | Planned |

### Development Environment — dev01

A dedicated Linux VM for software development, website maintenance, scripting, and lab documentation.

Planned software includes:

- Claude Code and Remote Control
- Git
- Node.js
- Python
- tmux

The VM is configured to start automatically with the hypervisor.

### Application Server — docker01

A planned dedicated Docker host for running personal services independently of the development environment.

Planned services include:

- Jellyfin for media streaming
- Uptime Kuma for service availability monitoring
- Grafana and Prometheus for infrastructure monitoring
- Reverse proxy for internal service access
- Additional containerized applications as needed

Docker Compose will be used to manage application configurations and persistent storage.

## Remote Access

A Linode VPS (jump01) provides remote SSH access to the development VM through an encrypted Tailscale connection.

- Linux cloud server administration and SSH hardening.
- Fail2ban protection against repeated authentication failures.
- Tag-based access controls restricting connectivity to authorized services.
- Remote homelab access without inbound port forwarding.

[Remote Access Documentation](remote-access.md)

## Storage Architecture

Storage is separated according to workload requirements.

| Storage | Intended Workload |
|---|---|
| SSD | Proxmox operating system, development VM and development files |
| HDD | Application server, media library, bulk storage and local backups |

LVM thin provisioning is used for the existing VM storage to reduce unnecessary physical disk allocation.

The secondary HDD will be reclaimed and configured after verifying its existing contents and health.

A dedicated NAS may be introduced in the future for centralized storage and independent backups.

## Infrastructure Management

I manage the lab using practices commonly found in IT infrastructure environments.

- Jira Service Management for tracking requests, configuration changes, maintenance and troubleshooting.
- GitHub for technical documentation and configuration history.
- IPAM for maintaining device addresses and naming conventions.
- SSH for remote administration of infrastructure devices.
- Configuration validation following infrastructure changes.
- Planned monitoring, alerting and backup procedures.

## Current Implementation

- Proxmox VE installation and configuration.
- Cisco managed switch deployment.
- Persistent infrastructure IP addressing.
- Remote SSH access to the switch and hypervisor.
- Custom Ethernet cable fabrication and testing.
- Debian development VM provisioning.
- Virtual network bridge configuration.
- Network architecture and IPAM documentation.

## Future Expansion

The lab will be expanded incrementally based on resource availability and practical requirements.

Planned improvements include:

- Docker application hosting and Jellyfin deployment.
- Remote software development through Claude Code.
- Infrastructure monitoring and alerting.
- Centralized DNS and internal service access.
- Automated configuration management using Ansible.
- VM backups and recovery testing.
- Dedicated routing and VLAN segmentation.
- Additional managed switches for EtherChannel, trunking and spanning tree configurations.
- Dedicated network-attached storage.

The goal is to maintain reliable everyday services while providing an environment for experimenting with enterprise networking and systems administration concepts.

## IT Service Management

I use Jira Service Management to manage the homelab as an IT environment rather than making undocumented configuration changes.

Infrastructure deployments, maintenance, troubleshooting, and research are tracked through individual tickets from creation to resolution.

### Ticket Categories

- Incident troubleshooting
- Infrastructure requests
- Configuration changes
- Hardware and software requests
- Preventive maintenance
- Research and planning

### Ticketing Workflow

1. Create a ticket describing the request or issue.
2. Assign a priority based on impact and urgency.
3. Investigate the issue or plan the implementation.
4. Perform the necessary configuration changes.
5. Validate functionality.
6. Document the resolution and close the ticket.

### Example Tickets

| Ticket | Description |
|---|---|
| IT-2 | Configure persistent IP address for Cisco switch |
| IT-3 | Configure SSH access to Cisco switch |
| IT-4 | Configure persistent IP address for Proxmox host |
| IT-5 | Troubleshoot workstation Ethernet connectivity |
| IT-6 | Fabricate and test custom Ethernet cable |
| IT-8 | Configure SSH access to Proxmox host |
| IT-9 | Install Docker Engine and Compose |
| IT-12 | Deploy Jellyfin |
| IT-14 | Research infrastructure monitoring solutions |

This workflow helps me maintain a record of infrastructure changes, practice technical documentation, prioritize tasks, and develop experience with IT service management processes.
