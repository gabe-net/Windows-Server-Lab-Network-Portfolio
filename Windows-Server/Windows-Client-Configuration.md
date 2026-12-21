# Windows Client Configuration

## Client overview

The Windows Pro workstation is joined to the `win.lab.test` domain.

| Setting | Configuration |
|---|---|
| Hostname | `WINLABSPRO` |
| IPv4 assignment | Automatic (DHCP) |
| IPv4 address shown | `10.10.10.52` |
| Default gateway | `10.10.10.1` |
| DNS server | `10.10.10.10` |
| DNS suffix | `win.lab.test` |

![Windows client network settings](../Images/windows-pro-client-network-settings.webp)

## How the client receives network settings

The workstation receives its IPv4 configuration from the DHCP service hosted on `WINLABSERVER`. DNS is manually set to the Windows Server so the workstation can locate domain services and resolve internal domain names.

## Useful verification commands

```powershell
ipconfig /all
whoami
systeminfo
nslookup win.lab.test
nltest /dsgetdc:win.lab.test
gpresult /r
```

These commands can help verify the client's network configuration, domain identity, domain-controller discovery, and applied Group Policy.
