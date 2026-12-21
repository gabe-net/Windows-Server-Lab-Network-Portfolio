# DHCP Configuration

## Why I configured DHCP

I wanted to learn how Windows Server can automatically configure client devices on a network. I installed and configured the DHCP Server role on `WINLABSERVER` so the Windows Pro client could receive its IPv4 configuration from the lab server instead of requiring a fully manual setup.

## Lab scope

| Item | Value |
|---|---|
| DHCP server | `WINLABSERVER` (`10.10.10.10`) |
| Scope name shown in console | `Lab-Network` |
| Scope network | `10.10.10.0/24` |
| Client | `WINLABSPRO` |
| Client lease shown | `10.10.10.52` |
| Default gateway | `10.10.10.1` |
| DNS server | `10.10.10.10` |

![DHCP address leases](../Images/dhcp-address-leases.webp)

The screenshot shows the DHCP console and active leases from the lab. Client identifiers are redacted in the repository image because they are not needed to explain the configuration.

## What DHCP provides

The Windows Server DHCP role automatically leases IP configuration to client devices. In this lab, the client receives its address and uses the Arista firewall as its default gateway and the Windows Server as its DNS server.

## Testing from the Windows client

```powershell
ipconfig /all
ipconfig /release
ipconfig /renew
```

The `ipconfig /all` output shows whether the client is using DHCP and identifies the DHCP server, assigned address, gateway, and DNS server.
