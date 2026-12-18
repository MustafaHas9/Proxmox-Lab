# Remote Access and Cloud Connectivity

## Overview

I configured an existing Linode VPS as a jump server to access my homelab remotely without exposing home infrastructure to inbound internet connections.

Tailscale provides encrypted private connectivity between the cloud VPS and my Debian development VM.

## Infrastructure

| Hostname | Platform | Operating System | Role |
|---|---|---|---|
| jump01 | Linode Nanode | Ubuntu 24.04 LTS | Remote SSH jump server |
| dev01 | Proxmox VE | Debian 13 | Development environment |

The Linode VPS has 1 vCPU and 1 GB of RAM.

## Connection Architecture

```text
Remote SSH Client
        |
        | Public SSH (TCP 22)
        |
     jump01
    Linode VPS
        |
        | Tailscale encrypted connection
        | SSH (TCP 22)
        |
      dev01
    Proxmox VM
```

No inbound port forwarding or changes to the household gateway are required.

## SSH Security

The Linode VPS was configured with the following security controls:

- Dedicated administrative account with sudo privileges.
- Disabled direct root SSH login.
- Restricted SSH authentication to the authorized administrative account.
- Maximum of three authentication attempts per connection.
- Reduced SSH login grace period.
- Fail2ban for automated blocking of repeated failed authentication attempts.

Password authentication remains enabled to support remote access requirements. Key-based authentication is a potential future security improvement.

## Tailscale Configuration

Tailscale was installed on jump01 and dev01, connecting both systems to the same private network.

Device tags are used to identify infrastructure roles and control access.

| Device | Tag |
|---|---|
| jump01 | tag:jump |
| dev01 | tag:dev |

### Access Policy

The default allow-all access rule was replaced with a restricted grant.

```json
{
  "src": ["tag:jump"],
  "dst": ["tag:dev"],
  "ip": ["tcp:22"]
}
```

This permits SSH connections from the jump server to development servers. Other connections are denied unless explicitly permitted by additional rules.

Subnet routing and exit nodes are not configured.

## Remote Development

The jump server provides SSH access to dev01, where Claude Code and tmux are installed.

Persistent tmux sessions allow development processes to continue running after the SSH client disconnects.

## Validation

- Verified administrative access through a non-root account.
- Verified effective SSH authentication settings.
- Confirmed Fail2ban was actively blocking repeated failed authentication attempts.
- Registered both servers with Tailscale.
- Configured device tags and restricted network access.
- Successfully established SSH connectivity from jump01 to dev01.

## Troubleshooting

During SSH hardening, public SSH connectivity was temporarily interrupted.

The Linode LISH console was used to inspect the SSH service and investigate authentication and Fail2ban settings. SSH connectivity subsequently recovered.

The exact cause of the temporary interruption was not confirmed.

## Future Expansion

Additional homelab and cloud VMs can be connected to Tailscale using device tags and explicit access rules.

Potential improvements include key-based SSH authentication, Azure VM integration, and additional access policy testing.
