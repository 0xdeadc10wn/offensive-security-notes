# Windows Built-in Privileged Groups

## Objective
Identify local or domain group memberships that grant powerful rights on a particular Windows host, then determine what those rights actually permit.

## Minimal theory
Groups such as Administrators, Backup Operators, Server Operators and Remote Management Users can grant significant host capabilities. The effective rights vary by OS, policy and group configuration. Membership in a group is not automatically equivalent to Domain Admin.

## Enumeration

**PowerShell**
```powershell
# List local groups.
Get-LocalGroup
# List members of the local Administrators group.
Get-LocalGroupMember -Group Administrators
# Inspect current token groups and privileges.
whoami.exe /all
```

**CMD.exe**
```cmd
REM List local groups.
net localgroup
REM List members of the local Administrators group.
net localgroup Administrators
REM List domain groups for the current domain context.
net group /domain
REM Display current token group membership.
whoami /groups
```

## Additional enumeration
```powershell
# Inspect members of selected built-in groups where present.
Get-LocalGroupMember -Group 'Backup Operators' -ErrorAction SilentlyContinue
Get-LocalGroupMember -Group 'Remote Management Users' -ErrorAction SilentlyContinue
```

## Command breakdown
- `Get-LocalGroup`: lists local groups.
- `Get-LocalGroupMember`: lists members of a local group.
- `net localgroup`: CMD utility for local group enumeration.
- `net group /domain`: lists domain groups, not local groups.
- `whoami /groups`: displays groups in the current access token.

## Verification
Distinguish local group membership from domain group membership. Check whether the group is local or domain-scoped and identify the host on which it grants rights.

## Troubleshooting
- **PowerShell cmdlet unavailable**: use `net localgroup` or query the local SAM via an approved tool.
- **Group not present**: not all groups exist or are enabled on every Windows edition.
- **Membership differs from effective rights**: inspect token, policy and user-right assignments.

## OSCP notes
Always run `whoami /all` after obtaining a shell. Pay attention to local Administrators, Backup Operators, Server Operators, Remote Management Users and the privileges assigned to the current token.

## References
- https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-localgroup
