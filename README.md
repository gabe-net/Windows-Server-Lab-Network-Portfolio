# Network Documents and Configuration

Documentation and configuration notes for a small Windows Server internship lab. This repository is intended as a technical reference and portfolio record of the lab's network, Windows Server roles, client configuration, and administrative commands.

> **Scope and privacy:** The documentation includes the lab's private LAN addressing because it describes the internal lab design. Upstream/main-office network addressing and connection details are intentionally omitted. No passwords, private keys, or other credentials belong in this repository.

## Lab overview

The lab uses an Arista firewall to separate the lab LAN from the upstream network. Windows Server provides core infrastructure services, and a Windows Pro workstation joins the `win.lab.test` domain.

| Component | Hostname / role | Lab address |
|---|---|---:|
| Firewall LAN | Arista gateway | `10.10.10.1/24` |
| Windows Server | `WINLABSERVER` | `10.10.10.10/24` |
| Windows client | `WINLABSPRO` | `10.10.10.52/24` (DHCP) |
| Lab network | LAN subnet | `10.10.10.0/24` |

The Windows Server is configured with a static address. The workstation receives its address through DHCP and uses the Windows Server for DNS.

## Network topology

![Sanitized lab network topology](Network-Documentation/network-topology.webp)

The topology image intentionally excludes upstream/main-office addressing. The client address is shown as `10.10.10.52`, matching the supplied Windows client settings and DHCP lease screenshot.

## Documentation

- [Network configuration and topology](Network-Documentation/Network-Configuration.md)
- [DHCP configuration](Network-Documentation/DHCP-Configuration.md)
- [Windows Server configuration](Windows-Server/Windows-Server-Configuration.md)
- [Windows client configuration](Windows-Server/Windows-Client-Configuration.md)
- [Active Directory and user account policy notes](Active-Directory-and-Group-Policy/Active-Directory-and-User-Policies.md)
- [PowerShell command reference](PowerShell/PowerShell-Commands.md)

## Evidence and screenshots

Screenshots are stored in [`Images/`](Images/) and embedded in the relevant documentation pages. The DHCP screenshot has its client identifier column redacted because those identifiers are not necessary to explain the configuration.

## Notes

- IP addresses and settings are documented from the supplied lab screenshots and notes.
- The topology diagram is a sanitized version of the supplied diagram; upstream network details were removed.
- Policy names are documented where known. Exact policy values are not claimed unless they were included in the supplied notes.
- Commands that install updates or automatically restart a computer should be reviewed before execution.
