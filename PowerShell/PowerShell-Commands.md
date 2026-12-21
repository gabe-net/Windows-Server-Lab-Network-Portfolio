# PowerShell Command Reference

A curated reference based on the supplied internship PowerShell notes, with command formatting corrected and short explanations added.

## Windows Update

Install the PSWindowsUpdate module (requires an elevated PowerShell session and an approved PowerShell Gallery source):

```powershell
Install-PackageProvider -Name NuGet -Force
Install-Module -Name PSWindowsUpdate -Force
Import-Module PSWindowsUpdate
```

Check for available updates:

```powershell
Get-WindowsUpdate
```

Install all offered updates:

```powershell
Install-WindowsUpdate -AcceptAll
```

Install updates and allow an automatic restart:

```powershell
Install-WindowsUpdate -AcceptAll -AutoReboot
```

> **Caution:** `-AutoReboot` can restart the computer automatically. Save work and schedule this command appropriately, especially on servers.

## Windows Package Manager (winget)

Search for a package:

```powershell
winget search Mozilla Firefox
```

Install Firefox silently and accept package/source agreements:

```powershell
winget install Mozilla.Firefox --silent --accept-package-agreements --accept-source-agreements
```

Install Discord:

```powershell
winget install Discord.Discord --silent --accept-package-agreements --accept-source-agreements
```

Update package sources:

```powershell
winget source update
```

## Example workstation setup commands

The following commands were included in the supplied personal PC reinstall notes. They are optional workstation setup examples, not Windows Server role configuration:

```powershell
winget install Valve.Steam --silent --accept-package-agreements --accept-source-agreements
winget install 7zip.7zip --silent --accept-package-agreements --accept-source-agreements
```

## Network and domain troubleshooting

```powershell
ipconfig /all
ipconfig /flushdns
ipconfig /release
ipconfig /renew
nslookup win.lab.test
Test-NetConnection 10.10.10.10
whoami
gpresult /r
```

Use these commands to inspect IP configuration, refresh DHCP/DNS state, test DNS resolution and connectivity, and review applied Group Policy.

## Notes

- Run administrative commands in an elevated PowerShell session when required.
- Review update behavior before installing updates on a production system.
- Do not store passwords, tokens, or other secrets in scripts committed to Git.
