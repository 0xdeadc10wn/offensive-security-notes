# Windows UAC Assessment and Bypass

## What this technique means

User Account Control (UAC) helps stop programs from silently using administrative rights.

A local user who belongs to the Administrators group commonly receives a filtered token for normal activity. When that user approves elevation, Windows can start a process with a full administrative token.

A UAC bypass normally targets this filtered-token boundary. It does **not** usually turn a standard user into a local administrator.

## 1. Check the current user and token

**PowerShell**
~~~powershell
# Show the current identity, groups and privileges.
whoami.exe /all

# Show the current process identity.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
~~~

**CMD.exe**
~~~cmd
REM Show the current identity, groups and privileges.
whoami /all

REM Show group membership and group attributes.
whoami /groups

REM Show token privileges.
whoami /priv
~~~

Look for:

- The local Administrators group SID: S-1-5-32-544.
- The mandatory integrity label in whoami /groups.
- Whether the Administrators group is enabled or marked as deny-only.

Common integrity labels include Medium and High. A normal, non-elevated administrator process commonly runs with a filtered token at Medium integrity. An elevated administrator process commonly runs at High integrity.

## 2. Check UAC policy

**PowerShell**
~~~powershell
# Read the main UAC policy values.
Get-ItemProperty -Path 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
~~~

**CMD.exe**
~~~cmd
REM Read the main UAC policy values.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System"
~~~

These values describe system policy. They do not prove that a particular bypass technique will work.

## 3. Decide whether UAC is relevant

| Current context | Next step |
|---|---|
| Standard user, not a local administrator | Focus on normal local privilege-escalation vectors first. |
| Member of local Administrators with a filtered token | UAC may limit access to protected resources. Check whether an applicable bypass exists. |
| Process already has a High-integrity administrative token | A UAC bypass may not be needed for that process. |
| Running as SYSTEM | UAC is not normally the barrier being investigated. |

A bypass technique must match the target's Windows build, configuration and patch level. Many public bypasses work only under specific conditions.

## 4. What to verify before testing a bypass

- The current account is already a member of local Administrators.
- The current process is using a filtered token.
- The exact Windows build and architecture are known.
- The technique's required registry settings, trusted binaries or application behaviour exist.
- The technique is not blocked by the target's configuration or security controls.
- The result is a High-integrity administrative process, not just another process running as the same standard user.

Use UAC bypass research only in an authorised lab. Do not disable UAC as a shortcut during enumeration.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| whoami /all | Displays the current user, groups and privileges. |
| whoami /groups | Displays group SIDs and attributes in the current token. |
| whoami /priv | Displays privileges and their state. |
| WindowsIdentity.GetCurrent() | Returns the identity of the current process through .NET. |
| Get-ItemProperty | Reads registry values. |
| reg query | Reads registry keys and values from CMD. |
| EnableLUA | Main UAC enablement policy value. |
| ConsentPromptBehaviorAdmin | Controls administrator consent behaviour. |
| PromptOnSecureDesktop | Controls whether consent prompts use the secure desktop. |
| S-1-5-32-544 | SID for the local Administrators group. |

## 6. Common mistakes

- Calling a standard-user-to-administrator technique a UAC bypass.
- Assuming Administrators group membership means the current process is elevated.
- Treating a registry value as proof that a bypass works.
- Ignoring the exact Windows build and patch level.
- Using an old proof of concept without checking its requirements.
- Claiming success without verifying High integrity and the resulting process token.

## 7. Verify the result

After a lab test, inspect the new process token.

**PowerShell**
~~~powershell
[Security.Principal.WindowsIdentity]::GetCurrent().Name
whoami.exe /groups
whoami.exe /all
~~~

**CMD.exe**
~~~cmd
whoami
whoami /groups
whoami /all
~~~

## References

- [Microsoft: User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/)
- [Microsoft: How User Account Control works](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works)
