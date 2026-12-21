# Network Documents and Configuration

## About this project

I created this lab network because I wanted to explore Windows Server, learn how its infrastructure roles work, and get hands-on experience configuring services that I could not easily experiment with on my home network.

The goal was to build a small, separate environment where I could learn by setting things up, connecting a Windows client to a Windows Server, and managing the client and network centrally. This repository documents the lab I built, the settings I used, and the tools I explored.

## What I built

- A separate `10.10.10.0/24` lab LAN behind an Arista firewall.
- A Windows Server named `WINLABSERVER` running DNS, DHCP, Active Directory, and Enterprise Root Certificate Authority services.
- A Windows Pro client named `WINLABSPRO`, joined to the `win.lab.test` domain.
- Windows Admin Center installed on the Windows Pro client.
- Duo for multi-factor authentication (MFA) when signing in to the Windows Pro machine.

The Windows Server handled DNS and DHCP for the lab network. It also hosted the certificate authority, allowing me to explore certificate services in a Windows domain environment. I configured the Windows Pro client to use the server for DNS and receive its IP configuration through DHCP.

## Lab network

| Device | Hostname / role | Lab address |
|---|---|---:|
| Arista firewall | Lab default gateway | `10.10.10.1/24` |
| Windows Server | `WINLABSERVER` | `10.10.10.10/24` |
| Windows Pro client | `WINLABSPRO` | `10.10.10.52/24` (DHCP) |
| Lab subnet | Private LAN | `10.10.10.0/24` |
| Active Directory domain | Domain | `win.lab.test` |

The upstream/main-office network is intentionally not documented. Only lab-side addressing is included.

## Network topology

![Sanitized lab network topology](Images/network-topology-no-main-router-ip.webp)

## What I explored

### Windows Server infrastructure
I configured and explored DNS, DHCP, Active Directory, and Certificate Services to understand how Windows Server can provide centralized network and identity services.

### Windows client and domain integration
I configured a Windows Pro workstation as a client of the `win.lab.test` domain. The client uses the Windows Server for DNS and DHCP-based network configuration.

### Windows administration
I installed Windows Admin Center on the Pro workstation to explore browser-based Windows administration.

### Multi-factor authentication
I configured Duo MFA for sign-in to the Windows Pro machine to learn how an additional authentication factor can strengthen workstation access.

## Documentation

- [Network configuration and topology](Network-Documentation/Network-Configuration.md)
- [DHCP configuration](Network-Documentation/DHCP-Configuration.md)
- [Windows Server configuration](Windows-Server/Windows-Server-Configuration.md)
- [Windows client configuration](Windows-Server/Windows-Client-Configuration.md)
- [Active Directory and user account policy notes](Active-Directory-and-Group-Policy/Active-Directory-and-User-Policies.md)
- [PowerShell command reference](PowerShell/PowerShell-Commands.md)

## Screenshots and evidence

The `Images` directory contains screenshots of the Windows Server network settings, Windows Pro client network settings, and DHCP leases. The supplied network topology has been adapted to show the lab-side design without exposing upstream/main-office details.

## Project notes

This was a self-directed learning lab. Its purpose was to experiment with Windows Server roles, domain-joined client configuration, Windows administration, and MFA in an environment separate from my everyday home network. Settings are documented as they were used in the lab; this is not intended to be a production deployment guide.
