# Windows Server Configuration

## Server overview

| Setting | Configuration |
|---|---|
| Hostname | `WINLABSERVER` |
| Domain | `win.lab.test` |
| IPv4 address | `10.10.10.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.10.10.1` |
| DNS setting | `127.0.0.1` |

![Windows Server network configuration](../Images/windows-server-network-settings.webp)

## Roles and services

The Windows Server is used for the following lab services:

- **Active Directory Domain Services (AD DS):** Provides the `win.lab.test` domain and centralized identity management.
- **DNS Server:** Provides name resolution for domain resources and domain clients.
- **DHCP Server:** Assigns IPv4 configuration to devices on the lab subnet.
- **Enterprise Root Certificate Authority:** Provides certificate authority functionality for the lab.

## DNS configuration

The server's DNS client setting points to `127.0.0.1`, allowing it to query the DNS service running locally. Domain clients use `10.10.10.10` as their DNS server so they can resolve domain records.

## Operational checks

```powershell
Get-Service DNS,DHCPServer,NTDS
ipconfig /all
nslookup win.lab.test
dcdiag
```

These commands provide basic service, network, DNS, and domain-controller checks. Run administrative diagnostics from an elevated PowerShell session where required.
