# Remote Access

## Overview

An existing Linode VPS serves as an SSH jump server for remote access to the homelab. Tailscale connects the VPS to the development VM without requiring inbound port forwarding on the home network.

## Infrastructure

| Hostname | Platform | OS | Role |
|---|---|---|---|
| jump01 | Linode Nanode | Ubuntu 24.04 LTS | SSH jump server |
| dev01 | Proxmox VE | Debian 13 | Development server |

## Connection Path

Remote client → Public SSH → jump01 → Tailscale → dev01

## SSH Configuration

The following security controls are configured on jump01:

- Dedicated administrative account with sudo privileges.
- Direct root SSH login disabled.
- SSH access restricted to the authorized user.
- Maximum of three authentication attempts per connection.
- 30-second login grace period.
- Fail2ban protection against repeated authentication failures.

Password authentication remains enabled to accommodate remote access requirements.

## Tailscale Access Policy

Both servers are connected to the same tailnet. Access is restricted using device tags.

| Source | Destination | Protocol | Port |
|---|---|---|---|
| tag:jump | tag:dev | TCP | 22 |

The default allow-all policy was removed. Subnet routing and exit nodes are not configured.

## Troubleshooting

Public SSH connectivity was temporarily interrupted during server hardening. The Linode LISH console was used to inspect the SSH service, authentication settings, and Fail2ban configuration.

Connectivity recovered, but the root cause was not confirmed.

## Validation

- Verified restricted SSH authentication settings.
- Confirmed Fail2ban was actively blocking failed authentication attempts.
- Established SSH connectivity from jump01 to dev01 over Tailscale.
- Validated access without inbound port forwarding on the household gateway.

## Known Limitations

- Public SSH password authentication remains enabled.
- Explicit testing of denied Tailscale connections is pending.
- Remote access is currently limited to dev01.
