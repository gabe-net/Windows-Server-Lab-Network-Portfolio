# DHCP Configuration

## Overview

The DHCP role runs on `WINLABSERVER` (`10.10.10.10`) and provides IPv4 configuration to devices on the lab subnet `10.10.10.0/24`.

The DHCP console screenshot shows the IPv4 scope named **Lab-Network** and active leases for lab devices.

![DHCP address leases](../Images/dhcp-address-leases.webp)

## Scope and lease evidence

| Item | Value |
|---|---|
| DHCP server | `WINLABSERVER.win.lab.test` |
| Scope network | `10.10.10.0/24` |
| Scope name shown in console | `Lab-Network` |
| Windows client | `WINLABSPRO` |
| Client lease shown | `10.10.10.52` |
| Client DNS server | `10.10.10.10` |
| Default gateway | `10.10.10.1` |

The DHCP console screenshot also shows leases for other devices on the lab LAN. Client identifiers are redacted in the repository screenshot because they are not needed for this walkthrough.

## DHCP responsibilities

DHCP automatically supplies client network settings, reducing the need to configure each workstation manually. The client obtains its IP configuration from the Windows Server and uses the lab firewall as its default gateway and the Windows Server as its DNS resolver.

## Validation

Useful commands on a Windows client:

```powershell
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns
nslookup win.lab.test
```

`ipconfig /all` can be used to confirm the DHCP server, assigned address, gateway, DNS server, and DNS suffix.
