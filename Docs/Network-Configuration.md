# Network Configuration

## Why I built this network

I wanted a separate network where I could experiment with Windows Server and learn how to configure services that I could not easily test on my normal home network. I built this small lab behind an Arista firewall so I could manage the lab environment independently.

The lab uses the `10.10.10.0/24` subnet. The Windows Server provides DNS and DHCP to the lab, while the Arista firewall is the lab's default gateway.

![Lab network topology](network-topology.webp)

## Lab addressing

| Device | Addressing | Address | Purpose |
|---|---|---:|---|
| Arista firewall (LAN) | Static | `10.10.10.1/24` | Lab default gateway |
| `WINLABSERVER` | Static | `10.10.10.10/24` | Windows Server services |
| `WINLABSPRO` | DHCP | `10.10.10.52/24` | Domain-joined Windows Pro client |
| Lab subnet | — | `10.10.10.0/24` | Private lab network |

Subnet mask: `255.255.255.0` (`/24`).

## Windows Server network settings

I configured the Windows Server with a static IPv4 address so the client machines and network services could consistently find it.

- IPv4 address: `10.10.10.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.10.10.1`
- Preferred DNS: `127.0.0.1`

![Windows Server network settings](../Images/windows-server-network-settings.webp)

## Windows Pro client settings

I used these settings on the Windows Pro workstation that I joined to the `win.lab.test` domain. The workstation receives its IPv4 address through DHCP and uses the Windows Server for DNS.

- Hostname: `WINLABSPRO`
- IPv4 address shown: `10.10.10.52`
- Address assignment: DHCP
- Default gateway: `10.10.10.1`
- DNS server: `10.10.10.10`
- DNS suffix: `win.lab.test`

![Windows Pro client network settings](../Images/windows-pro-client-network-settings.webp)

## How the services fit together

1. The Windows Pro client connects to the lab LAN.
2. The DHCP service on `WINLABSERVER` leases the client an IP address and supplies its network settings.
3. The client uses `10.10.10.10` for DNS so it can resolve the domain and locate Windows domain services.
4. The Arista firewall at `10.10.10.1` provides the lab's default gateway.
5. Active Directory provides centralized domain identity and management.

I kept the upstream/main-office network details out of this documentation. The addresses shown here are only for the lab network.
