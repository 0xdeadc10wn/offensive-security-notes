# Windows Token Privilege Abuse

## Objective
Identify enabled Windows privileges that may permit sensitive operations and determine whether the current token can use them in the current security context.

## Minimal theory
A Windows access token contains identity, group SIDs and privileges. Some privileges can enable sensitive file access, impersonation or backup/restore operations. A privilege being listed does not automatically mean it is enabled or exploitable.

## Enumeration

**PowerShell**
```powershell
# Display the current user's complete token information.
whoami.exe /all
# Inspect current process identity.
[Security.Principal.WindowsIdentity]::GetCurrent() | Format-List Name,User,Groups
```

**CMD.exe**
```cmd
REM Display groups and privileges in the current token.
whoami /all
REM Display only privileges.
whoami /priv
```

## Privileges worth recognising
- **SeImpersonatePrivilege**: may allow a process to impersonate a client token after an eligible authentication interaction. Exploitation depends on OS build, available services and token conditions.
- **SeBackupPrivilege / SeRestorePrivilege**: can enable backup/restore-style access that bypasses ordinary file ACL checks when used through supported APIs/tools.
- **SeDebugPrivilege**: permits debugging processes subject to OS protections and context.
- **SeTakeOwnershipPrivilege**: permits taking ownership of securable objects, but ownership is not identical to full access.

## Additional commands

**PowerShell**
```powershell
# Inspect the current identity's group membership.
whoami.exe /groups
# Inspect privileges and their state.
whoami.exe /priv
```

**CMD.exe**
```cmd
REM Show group SIDs and attributes.
whoami /groups
REM Show privilege names and whether each is enabled.
whoami /priv
```

## Command breakdown
- `whoami /all`: displays user, groups and privileges.
- `whoami /priv`: lists token privileges and their enabled/disabled state.
- `WindowsIdentity.GetCurrent()`: returns the current process identity.
- A privilege marked Disabled may sometimes be enabled by a process with the right token; do not assume an ordinary user can enable arbitrary privileges.

## Verification and next steps
Record the exact privilege and state. Identify the OS build and available services before selecting a technique. Use a lab-specific proof and re-check the resulting identity with `whoami /all`.

## Troubleshooting
- **Privilege absent**: the account/token does not have it.
- **Privilege disabled**: check whether the current process can enable it; a normal user cannot add a privilege that is not assigned.
- **Technique fails on newer Windows**: mitigations and build differences matter.

## OSCP notes
Prioritise recognising SeImpersonate, SeBackup, SeRestore, SeTakeOwnership and SeDebug. Learn the conditions and practical checks, not just exploit names.

## References
- https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-rights-assignment
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami
