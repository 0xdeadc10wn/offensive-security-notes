# Windows Privileged Groups

## What this technique means

Windows groups collect users and other groups under one identity. Membership can grant rights on the local computer, such as managing services, accessing protected files or connecting through remote management.

Group membership is not automatically equivalent to local Administrator, Domain Admin or SYSTEM. Check what the group can do on this specific host.

## 1. Enumerate local groups

**PowerShell**
~~~powershell
# List local groups.
Get-LocalGroup

# List members of the local Administrators group.
Get-LocalGroupMember -Group 'Administrators'

# Check selected groups if they exist on this computer.
Get-LocalGroupMember -Group 'Backup Operators' -ErrorAction SilentlyContinue
Get-LocalGroupMember -Group 'Remote Management Users' -ErrorAction SilentlyContinue
Get-LocalGroupMember -Group 'Server Operators' -ErrorAction SilentlyContinue
~~~

**CMD.exe**
~~~cmd
REM List local groups.
net localgroup

REM List members of the local Administrators group.
net localgroup Administrators

REM List members of selected built-in groups.
net localgroup "Backup Operators"
net localgroup "Remote Management Users"
net localgroup "Server Operators"
~~~

Some PowerShell LocalAccounts cmdlets may be unavailable in older systems or 32-bit PowerShell on 64-bit Windows. Use net localgroup as the CMD alternative.

## 2. Check the current token

The local group list shows configured membership. The current access token shows the groups and privileges that apply to the current process.

**PowerShell**
~~~powershell
# Show the current identity, groups and privileges.
whoami.exe /all
~~~

**CMD.exe**
~~~cmd
REM Show the current identity, groups and privileges.
whoami /all

REM Show only groups in the current token.
whoami /groups

REM Show only privileges in the current token.
whoami /priv
~~~

A group may contain another group, so inspect nested membership where possible. Also check whether the current process token has a filtered or deny-only group.

## 3. Groups worth recognising

| Group | Why it matters | What to verify |
|---|---|---|
| Administrators | Broad local administrative rights. | Whether the current process has an elevated token or a filtered token. |
| Backup Operators | Backup and restore rights may allow access to protected files. | Assigned privileges and whether the needed backup/restore operation is possible. |
| Server Operators | On some Windows Server systems, members may manage services and perform other sensitive tasks. | Actual user-right assignments and service permissions on this host. |
| Remote Management Users | May allow remote PowerShell/WinRM sign-in. | Whether WinRM is enabled and what the account can do after connecting. |
| Event Log Readers | Can read event logs. | Which logs are accessible and whether they contain useful configuration or credential clues. |
| Remote Desktop Users | May allow remote interactive sign-in. | Whether RDP is enabled and what access the account receives after login. |

The rights of these groups can vary by Windows edition, local policy and server configuration. Always verify the actual token and allowed operations.

## 4. Investigate the rights

For each interesting group:

1. Confirm the current user is a direct or nested member.
2. Check whether the group appears in whoami /groups.
3. Review privileges in whoami /priv.
4. Identify the exact resource or operation the group controls.
5. Check whether that operation can reach a higher-privileged context.
6. Verify the result in an authorised lab.

Examples:

- Backup Operators: investigate backup/restore privileges and tools that use backup semantics.
- Server Operators: inspect service and server-management rights on the target.
- Remote Management Users: test whether WinRM is available and whether the session grants more access than the current one.
- Event Log Readers: treat log access as an information source, not direct elevation.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-LocalGroup | Lists local groups. |
| Get-LocalGroupMember | Lists members of a selected local group. |
| -Group | Selects the group to inspect. |
| -ErrorAction SilentlyContinue | Hides errors such as a missing group. Verify the group separately if needed. |
| net localgroup | Lists local groups. |
| net localgroup "GROUP NAME" | Lists members of the named group. |
| whoami /all | Displays identity, group membership and privileges in the current token. |
| whoami /groups | Displays groups and their attributes in the current token. |
| whoami /priv | Displays token privileges and their enabled/disabled state. |

## 6. Common problems

- **Get-LocalGroupMember unavailable:** Use net localgroup.
- **Group does not exist:** Not every group is present on every Windows edition.
- **Group membership does not match effective rights:** Check nested groups, current token, user-right assignments and local policy.
- **Administrators appears but commands are denied:** Check whether UAC has created a filtered token.
- **Remote Management Users membership gives no session:** Check WinRM configuration, firewall rules and endpoint permissions.

## Related guides

- [Token privilege abuse](../03-Token-Privileges/Token-Privileges.md)
- [UAC assessment](../07-UAC/UAC-Bypass.md)
- [Service DACL abuse](../01-Service/Service-DACL-Abuse.md)

## References

- [Microsoft: LocalAccounts PowerShell module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/)
- [Microsoft: net localgroup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/net-localgroup)
- [Microsoft: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
