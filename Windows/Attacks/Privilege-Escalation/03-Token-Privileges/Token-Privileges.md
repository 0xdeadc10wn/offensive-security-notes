# Windows Token Privilege Abuse

## What this technique means

Windows gives each process an **access token**. The token contains the user's identity, group memberships and privileges.

Some privileges allow sensitive actions, such as impersonating another user, reading protected files for backup, debugging another process or changing ownership of an object.

A privilege shown by whoami is not automatically exploitable. Check whether it is enabled, what it allows and what other conditions the technique needs.

## 1. Enumerate the current token

**PowerShell**
~~~powershell
# Display the current identity, groups and privileges.
whoami.exe /all

# Display only the current process identity through .NET.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
~~~

**CMD.exe**
~~~cmd
REM Display the current identity, groups and privileges.
whoami /all

REM Display only privileges in the current token.
whoami /priv

REM Display group membership in the current token.
whoami /groups
~~~

whoami.exe is a Windows executable, so PowerShell can run it directly.

## 2. Understand the privilege state

The whoami /priv output shows each privilege and its state:

- **Enabled:** the privilege is enabled in the current token.
- **Disabled:** the privilege is present but not currently enabled.
- **Not listed:** the privilege is not present in the current token.

A normal user cannot add a privilege to their own token just by running a command. The privilege must be assigned to the account/token by Windows policy or an administrator.

## 3. Privileges worth recognising

| Privilege | Why it matters | What must be checked |
|---|---|---|
| SeImpersonatePrivilege | May allow a process to impersonate a client token after a suitable authentication interaction. | A usable token source, required services and a technique that works on the target build. |
| SeAssignPrimaryTokenPrivilege | May allow a process to assign a primary token when creating another process. | A suitable primary token and the required process-creation conditions. |
| SeBackupPrivilege | Backup APIs can read protected files while using backup semantics. | The privilege must be available and the tool must use the required Windows backup APIs. |
| SeRestorePrivilege | Restore APIs can write protected files while using restore semantics. | The privilege must be available and the operation must use the required restore APIs. |
| SeDebugPrivilege | Can allow access to other processes for debugging. | The target process, token and Windows protections may still limit access. |
| SeTakeOwnershipPrivilege | Can allow the user to take ownership of securable objects. | Taking ownership is not the same as having full access. The DACL may still need to be changed. |
| SeLoadDriverPrivilege | Can allow a driver to be loaded. | A suitable driver, required configuration and driver-signing/security policy. |

## 4. How to investigate a useful privilege

1. Record the exact privilege name and whether it is enabled or disabled.
2. Check the Windows build, architecture and relevant system configuration.
3. Identify the operation the privilege allows.
4. Check whether the current process can perform that operation.
5. Research the technique for the exact target conditions.
6. Test only in an authorised lab and verify the resulting identity.

Examples:

- **SeImpersonatePrivilege:** investigate token-impersonation techniques. These need a suitable token source and may depend on OS build and service configuration.
- **SeBackupPrivilege:** investigate backup-semantics access to protected files. A normal copy command does not automatically use this privilege.
- **SeRestorePrivilege:** investigate restore-semantics writes. A normal file-write command does not automatically use this privilege.
- **SeTakeOwnershipPrivilege:** ownership may allow a later permission change, but ownership alone does not automatically grant access to the file contents.

Do not select a tool just because its name matches a privilege. Verify its prerequisites first.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| whoami | Displays the current Windows identity. |
| /all | Displays user, groups and privileges. |
| /priv | Displays privileges and their enabled/disabled state. |
| /groups | Displays group SIDs and attributes. |
| WindowsIdentity.GetCurrent() | Returns the identity of the current process using .NET. |
| Format-List | Displays PowerShell object properties as a vertical list. |

## 6. Common problems

- **Privilege is not listed:** The current token does not contain it. Do not assume it can be enabled.
- **Privilege is disabled:** Check whether the current process is allowed to enable an assigned privilege and whether the chosen technique needs it enabled.
- **Exploit fails:** Recheck OS build, architecture, privilege state, required services, token source and mitigations.
- **Access is still denied:** The privilege may not cover that operation, or the tool may not use the required Windows API.
- **A tool reports success but no new access:** Verify the actual identity and the action performed. Do not assume elevation.

## 7. Verify the result

**PowerShell**
~~~powershell
[Security.Principal.WindowsIdentity]::GetCurrent().Name
whoami.exe /all
~~~

**CMD.exe**
~~~cmd
whoami
whoami /all
~~~

## References

- [Microsoft: Privilege Constants](https://learn.microsoft.com/en-us/windows/win32/secauthz/privilege-constants)
- [Microsoft: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
