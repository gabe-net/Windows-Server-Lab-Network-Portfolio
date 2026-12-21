# Network Configuration

## Overview

The internship lab is a separate `10.10.10.0/24` LAN. An Arista firewall provides the lab's default gateway, while a Windows Server provides DHCP and DNS services.

![Lab network topology](network-topology.webp)

## Addressing plan

| Device | Addressing | Address | Purpose |
|---|---|---:|---|
| Arista firewall (LAN) | Static | `10.10.10.1/24` | Default gateway for the lab |
| `WINLABSERVER` | Static | `10.10.10.10/24` | Windows Server infrastructure services |
| `WINLABSPRO` | DHCP | `10.10.10.52/24` | Domain-joined Windows Pro client |
| Lab subnet | — | `10.10.10.0/24` | Private lab network |

The subnet mask is `255.255.255.0` (`/24`).

## Traffic and service flow

1. The Windows client connects to the lab LAN.
2. The Windows Server DHCP service leases the client an address.
3. The client uses `10.10.10.10` as its DNS server.
4. The Arista firewall at `10.10.10.1` is the lab's default gateway.
5. The Windows Server hosts the `win.lab.test` domain and provides directory and name-resolution services.

## Windows Server network settings

The server uses a manually configured IPv4 address:

- IPv4 address: `10.10.10.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.10.10.1`
- Preferred DNS: `127.0.0.1` (loopback)

![Windows Server network settings](../Images/windows-server-network-settings.webp)

## Windows client network settings

The workstation uses DHCP for its IP configuration and has a manual DNS server entry:

- IPv4 address shown: `10.10.10.52`
- Address assignment: DHCP
- Default gateway: `10.10.10.1`
- DNS server: `10.10.10.10`
- DNS suffix: `win.lab.test`

![Windows client network settings](../Images/windows-pro-client-network-settings.webp)

## Design notes

Using the Windows Server as the client's DNS server allows domain clients to resolve Active Directory records for `win.lab.test`. The server itself points DNS queries to its local DNS service through the loopback address.

Upstream network details are deliberately excluded from this document.
