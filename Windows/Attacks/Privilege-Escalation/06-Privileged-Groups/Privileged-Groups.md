# Windows Privileged Groups

## Objective

Identify local group membership that grants useful rights on the current Windows host and determine what those rights actually permit.

## Minimal theory

Groups such as Administrators, Backup Operators, Server Operators and Remote Management Users can grant important capabilities. Rights depend on Windows edition, policy, service configuration and the exact host.

Membership in a group is not automatically equivalent to Domain Admin or SYSTEM.

## 1. Enumerate local groups and membership

**PowerShell**

~~~powershell
# List local groups.
Get-LocalGroup
# List members of the local Administrators group.
Get-LocalGroupMember -Group Administrators
# List members of selected built-in groups if they exist.
Get-LocalGroupMember -Group 'Backup Operators' -ErrorAction SilentlyContinue
Get-LocalGroupMember -Group 'Remote Management Users' -ErrorAction SilentlyContinue
~~~

**CMD.exe**

~~~cmd
REM List local groups.
net localgroup
REM List members of the local Administrators group.
net localgroup Administrators
REM List members of the local Backup Operators group.
net localgroup "Backup Operators"
REM List members of the local Remote Management Users group.
net localgroup "Remote Management Users"
~~~

Some PowerShell LocalAccounts cmdlets may be unavailable in older systems or 32-bit PowerShell on 64-bit Windows. Use net localgroup as the CMD alternative.

## 2. Inspect the current token

**PowerShell**

~~~powershell
# Display the current user's groups and privileges.
whoami.exe /all
~~~

**CMD.exe**

~~~cmd
REM Display the current user's groups and privileges.
whoami /all
~~~

## 3. Groups worth recognising

| Group | Why it matters | What to verify |
|---|---|---|
| Administrators | Broad local administrative rights. | Whether the current token is elevated or filtered by UAC. |
| Backup Operators | Backup/restore-related rights may permit sensitive file access. | Assigned privileges, enabled state and supported backup operations. |
| Server Operators | On some server configurations, members may manage services and perform other powerful actions. | User-right assignments and service permissions on this host. |
| Remote Management Users | May permit remote PowerShell/WinRM access. | Whether WinRM is enabled and what operations the account can perform. |
| Event Log Readers | Can read event logs that may contain useful operational information. | Which logs are accessible and whether they contain relevant data. |

## 4. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-LocalGroup | Lists local groups. |
| Get-LocalGroupMember | Lists members of a selected local group. |
| -Group | Selects the group to inspect. |
| -ErrorAction SilentlyContinue | Hides errors such as a missing group; verify the group separately if needed. |
| net localgroup | Lists local groups. |
| net localgroup "GROUP NAME" | Lists members of the named local group. |
| whoami /all | Displays identity, group membership and privileges in the current token. |
| Administrators | Local built-in Administrators group. |
| Backup Operators | Local built-in Backup Operators group. |
| Remote Management Users | Local built-in Remote Management Users group. |

## 5. Troubleshooting

- **Get-LocalGroupMember unavailable:** Use net localgroup or an approved local-account enumeration method.
- **Group does not exist:** Not every group is present or enabled on every Windows edition.
- **Membership differs from effective rights:** Inspect the current token, user-right assignments, local policy and service permissions.
- **Administrators listed but commands are denied:** Check whether UAC has created a filtered token and whether the process is elevated.

## References

- [Microsoft: LocalAccounts PowerShell module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/)
- [Microsoft: net localgroup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-localgroup)
