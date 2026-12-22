# Windows Server Configuration

## Purpose

I set up Windows Server to learn how it can provide core services to a Windows network. Rather than using the services built into my everyday home network, I wanted to configure the roles myself and understand how they work together with a domain-joined Windows client.

## Server details

| Setting | Configuration |
|---|---|
| Hostname | `WINLABSERVER` |
| Domain | `win.lab.test` |
| IPv4 address | `10.10.10.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.10.10.1` |
| DNS client setting | `127.0.0.1` |

![Windows Server network settings](../Images/windows-server-network-settings.webp)

## Roles and services I configured

- **DNS Server:** Handles DNS for the lab network and allows domain clients to resolve Active Directory records.
- **DHCP Server:** Assigns IPv4 settings to client devices on the lab subnet.
- **Active Directory Domain Services:** Hosts the `win.lab.test` domain and provides centralized identity and domain management.
- **Enterprise Root Certificate Authority:** Lets me explore issuing and managing certificates in a Windows domain environment.

## Windows Admin Center

I installed Windows Admin Center on the Windows Pro workstation and used its connection list to access the Windows Server and manage the lab environment through a browser-based interface.

![Windows Admin Center connections](../Images/AdminCenter.png)

## How the server is used

The server has a static IP address so its services remain reachable at a consistent address. Its DNS client setting points to the local DNS service using `127.0.0.1`. The Windows Pro client uses `10.10.10.10` as its DNS server and receives its IP configuration through DHCP.

## Basic checks

```powershell
Get-Service DNS,DHCPServer,NTDS
ipconfig /all
nslookup win.lab.test
dcdiag
```

These commands can help check the network configuration, DNS resolution, Windows services, and domain-controller health.
