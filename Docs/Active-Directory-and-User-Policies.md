# Active Directory and User Account Policy Notes

## Why I explored Active Directory

I configured Active Directory Domain Services to learn how Windows Server manages users and computers in a domain environment. The lab domain is `win.lab.test`, and the Windows Pro workstation `WINLABSPRO` is joined to it.

I also explored user account policies and Group Policy to understand how an administrator can apply consistent security and account settings.

## Domain environment

| Item | Value |
|---|---|
| Domain | `win.lab.test` |
| Domain controller | `WINLABSERVER` |
| Client | `WINLABSPRO` |
| Example user in supplied notes | `John Doe` |

## Policy areas explored

| Policy area | What it controls |
|---|---|
| Password Policy | Password requirements and password-related behavior |
| Account Lockout Policy | Lockout behavior after unsuccessful sign-in attempts |
| Audit Policy | Which security activities are recorded |
| Security Options | Additional Windows security configuration |
| Event Log Options | Security and system event-log settings |

The source notes identify the policy areas but do not establish exact configured values. I have not added assumed password lengths, lockout thresholds, or audit settings.

## Checking policy on the client

```powershell
gpupdate /force
gpresult /r
gpresult /h "$env:USERPROFILE\Desktop\GroupPolicy-Report.html"
```

I can use these commands to refresh policy and review the resultant Group Policy applied to the Windows Pro workstation.

## What I learned

This part of the lab helped me explore the relationship between domain users, domain-joined computers, and centrally managed policy. It also provided a place to test account and security settings without changing the configuration of my everyday home network.
