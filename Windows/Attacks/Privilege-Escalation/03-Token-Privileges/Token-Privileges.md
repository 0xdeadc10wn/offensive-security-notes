# Windows Token Privilege Abuse

## Objective

Identify privileges assigned to the current Windows access token and determine whether an enabled privilege permits a sensitive operation that can lead to higher access.

## Minimal theory

A Windows access token contains the user's SID, group SIDs and privileges. Some privileges permit sensitive operations such as impersonating a client, accessing files for backup, debugging processes or taking ownership.

A privilege listed as Disabled is not automatically usable. A normal user cannot grant themselves a privilege that is not assigned to their token.

## 1. Enumerate the current token

**PowerShell**

~~~powershell
# Display the current identity, groups and token privileges.
whoami.exe /all
# Display the current process identity through the .NET WindowsIdentity class.
[Security.Principal.WindowsIdentity]::GetCurrent() | Format-List Name, User, Groups
~~~

**CMD.exe**

~~~cmd
REM Display the current identity, groups and token privileges.
whoami /all
REM Display only privileges in the current access token.
whoami /priv
REM Display groups in the current access token.
whoami /groups
~~~

whoami.exe is a Windows executable and can also be called from PowerShell.

## 2. Privileges worth recognising

| Privilege | Why it matters | Important condition |
|---|---|---|
| SeImpersonatePrivilege | May permit impersonation of a client token after an eligible authentication interaction. | Requires a suitable token source and technique for the OS/build. |
| SeAssignPrimaryTokenPrivilege | Can permit assigning a primary token to a process. | Requires a suitable token and applicable process-creation conditions. |
| SeBackupPrivilege | Supports backup-style access that can bypass ordinary file ACL checks through supported backup APIs. | Must be assigned and usable; the relevant API/tool must use backup semantics. |
| SeRestorePrivilege | Supports restore-style operations and writing protected data through supported APIs. | Must be assigned and usable; ownership and other restrictions still matter. |
| SeDebugPrivilege | Allows debugging processes, subject to Windows protections and process restrictions. | Protected processes and platform mitigations can limit access. |
| SeTakeOwnershipPrivilege | Allows taking ownership of securable objects. | Ownership is not the same as full access; permissions may still need to be changed. |
| SeLoadDriverPrivilege | Allows loading a driver under applicable conditions. | Requires a suitable driver and is highly dependent on system policy and driver signing. |

## 3. Interpret whoami /priv

Look at the privilege name and its state:

- Enabled: the privilege is enabled in the current token.
- Disabled: it is assigned but not enabled in the current token.
- Not listed: the privilege is not present in the current token.

A listed privilege does not prove that a particular exploit works. Check OS version, service availability, required token conditions and the exact technique.

## 4. Command breakdown

| Command or part | Meaning |
|---|---|
| whoami | Displays the current Windows identity. |
| /all | Displays user, groups and privileges. |
| /priv | Displays privileges and their enabled/disabled state. |
| /groups | Displays group SIDs and attributes. |
| WindowsIdentity.GetCurrent() | Returns the current process identity using .NET. |
| Format-List | Displays object properties as a vertical list. |

## 5. Troubleshooting

- **Privilege not listed:** The account/token has not been assigned that privilege. Do not assume it can be enabled.
- **Privilege disabled:** Check whether the process can enable an assigned privilege; this depends on the token and API.
- **Exploit fails:** Recheck OS build, token state, required services, authentication interaction and mitigations.
- **Access still denied:** The privilege may not cover the requested operation or the tool may not use the required Windows API.

## 6. Verification

After a lab privilege escalation:

**PowerShell**

~~~powershell
# Display the current Windows identity.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
# Display groups and privileges.
whoami.exe /all
~~~

**CMD.exe**

~~~cmd
REM Display the current Windows identity.
whoami
REM Display groups and privileges.
whoami /all
~~~

## References

- [Microsoft: Privilege Constants](https://learn.microsoft.com/en-us/windows/win32/secauthz/privilege-constants)
- [Microsoft: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
