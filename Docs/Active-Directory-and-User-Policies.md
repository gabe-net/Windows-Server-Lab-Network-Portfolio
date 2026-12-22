# Active Directory and User Account Policy Notes

## Why I explored Active Directory

I configured Active Directory Domain Services to learn how Windows Server manages users, groups, and computers in a domain environment. The lab domain is `win.lab.test`, and the Windows Pro workstation `WINLABSPRO` is joined to it.

I also created organizational units and security groups, added user accounts to groups, and configured domain account policies through Group Policy.

## Domain environment

| Item | Value |
|---|---|
| Domain | `win.lab.test` |
| Domain controller | `WINLABSERVER` |
| Client | `WINLABSPRO` |

## Users and organizational structure

The Active Directory Users and Computers console shows the lab user accounts organized under the `Lab Users` organizational unit. The screenshots also show the groups used to organize access and the membership configured during the lab.

![Active Directory user accounts](../Images/Users.JPG)

![Active Directory security groups](../Images/Groups.JPG)

### Group membership examples

- **HR:** Becky H
- **IT-Admins:** Gabe F
- **Other Company Users:** jane doe
- **RDP-Users:** Gabe F, Help Desk, and Jeremy H

These screenshots document the membership configured in this lab. They do not imply that these example groups are a complete production access-control design.

![HR group membership](../Images/HRUSERS.JPG)

![IT-Admins group membership](../Images/ITADMINS.JPG)

![Other Company Users group membership](../Images/COMPANYBASICUSER.JPG)

![RDP-Users group membership](../Images/RDPUSERS.JPG)

## Password and account lockout policies

I configured the following domain account policies:

### Password policy

| Policy | Configured setting |
|---|---|
| Enforce password history | 10 passwords remembered |
| Minimum password length | 8 characters |
| Password must meet complexity requirements | Enabled |

### Account lockout policy

| Policy | Configured setting |
|---|---|
| Account lockout duration | 15 minutes |
| Account lockout threshold | 5 invalid logon attempts |
| Allow administrator account lockout | Enabled |
| Reset account lockout counter after | 15 minutes |

![Password and account lockout policy settings](../Images/LoginPolicy.JPG)

## Checking policy on the client

I can use these commands on the domain-joined Windows Pro workstation to refresh policy and review the resultant Group Policy:

```powershell
gpupdate /force
gpresult /r
gpresult /h "$env:USERPROFILE\Desktop\GroupPolicy-Report.html"
```

## What I learned

This part of the lab helped me explore how Active Directory organizes users and security groups, how group membership can be used to manage access, and how domain account policies can be applied centrally. It also gave me practical experience reviewing policy settings and verifying the configuration through the management consoles.
