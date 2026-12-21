# Windows Pro Client Configuration

## Purpose

I set up a Windows Pro workstation as a client of my Windows Server lab. This let me explore what it is like to connect a Windows workstation to a domain, use centralized DNS and DHCP, and manage the client with additional administration and security tools.

## Client details

| Setting | Configuration |
|---|---|
| Hostname | `WINLABSPRO` |
| Operating system | Windows Pro |
| Domain | `win.lab.test` |
| IPv4 assignment | DHCP |
| IPv4 address shown | `10.10.10.52` |
| Default gateway | `10.10.10.1` |
| DNS server | `10.10.10.10` |
| DNS suffix | `win.lab.test` |

![Windows Pro client network settings](../Images/windows-pro-client-network-settings.webp)

## Windows Admin Center

I installed Windows Admin Center on the Windows Pro workstation to explore browser-based administration of Windows systems. This gave me experience with another way to manage Windows machines beyond using traditional desktop tools and remote PowerShell.

## Duo MFA

I also configured Duo for multi-factor authentication when signing in to the Windows Pro workstation. I wanted to learn how MFA can add another verification step to workstation logins, beyond a username and password.

## Verification commands

```powershell
ipconfig /all
whoami
systeminfo
nslookup win.lab.test
nltest /dsgetdc:win.lab.test
gpresult /r
```

These commands help verify the client's network settings, domain identity, domain-controller discovery, and applied Group Policy.
