# Active Directory and User Account Policy Notes

## Domain environment

- Active Directory domain: `win.lab.test`
- Domain controller: `WINLABSERVER`
- Test/default user: `John Doe`
- Intended baseline: the **Default User** Group Policy configuration described in the lab notes.

A default user account was created to represent the baseline access provided to an average employee account in the lab scenario.

## Policy areas documented

The supplied notes identify the following policy areas:

| Policy area | Purpose |
|---|---|
| Password Policy | Defines password requirements and password-related behavior. |
| Account Lockout Policy | Controls account lockout behavior after failed sign-in attempts. |
| Audit Policy | Determines which security activities are recorded. |
| Security Options | Contains additional local/domain security configuration. |
| Event Log Options | Controls security and system event-log behavior. |

The source notes list these policy areas but do not provide their exact configured values. This document therefore describes their purpose without inventing password lengths, lockout thresholds, audit subcategories, or event-log limits.

## Reviewing applied policy

On a domain-joined Windows client, the following commands can help inspect policy application:

```powershell
gpupdate /force
gpresult /r
gpresult /h "$env:USERPROFILE\Desktop\GroupPolicy-Report.html"
```

`gpupdate /force` refreshes policy. The `gpresult` commands report the resultant policy applied to the current user and computer.

## Documentation improvement

For a more complete policy record, add the actual configured values for password complexity, minimum password length, password age, lockout threshold, lockout duration, audit categories, and event-log sizes after verifying them in Group Policy Management. Do not publish real employee information or credentials.
