# Windows UAC Assessment

## Objective

Determine whether the current account is already a local administrator running with a filtered token, and understand whether UAC is relevant to the current privilege-escalation path.

## Minimal theory

User Account Control (UAC) helps limit the privileges of processes. A local administrator commonly receives a filtered token for normal activity and can use elevation to obtain a full administrative token.

A UAC bypass does not normally turn a standard user into an administrator. UAC bypass techniques generally require an existing local-administrator context and target the elevation prompt/token-filtering boundary.

Do not confuse UAC bypass with an ordinary standard-user-to-administrator escalation.

## 1. Check group membership and token integrity

**PowerShell**

~~~powershell
# Display the current identity, groups and privileges.
whoami.exe /all
# Display the current process identity.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
~~~

**CMD.exe**

~~~cmd
REM Display the current identity, groups and privileges.
whoami /all
REM Display only group membership from the current token.
whoami /groups
~~~

In whoami /groups output, look for the local Administrators SID S-1-5-32-544 and the mandatory integrity label. A filtered token may show the Administrators group as deny-only rather than enabled for normal access.

## 2. Check UAC policy

**PowerShell**

~~~powershell
# Read the machine UAC policy values.
Get-ItemProperty -Path 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Policies\System' |
    Select-Object EnableLUA, ConsentPromptBehaviorAdmin, PromptOnSecureDesktop
~~~

**CMD.exe**

~~~cmd
REM Read the machine UAC policy values.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System"
~~~

## 3. Decide whether UAC is relevant

- If the current user is not a local administrator, investigate ordinary privilege-escalation vectors first.
- If the current user is a local administrator with a filtered token, UAC may affect access to protected resources.
- If the process already has a high-integrity administrative token, UAC bypass may not be needed.
- A UAC policy value alone does not prove that a particular bypass works.

## 4. Command breakdown

| Command or part | Meaning |
|---|---|
| whoami /all | Displays current user, groups and token privileges. |
| whoami /groups | Displays groups and their attributes in the current token. |
| WindowsIdentity.GetCurrent() | Returns the current process identity through .NET. |
| Get-ItemProperty | Reads registry values. |
| EnableLUA | UAC enablement policy value. |
| ConsentPromptBehaviorAdmin | Controls administrator consent behaviour. |
| PromptOnSecureDesktop | Controls whether consent prompts use the secure desktop. |
| S-1-5-32-544 | SID for the local Administrators group. |

## 5. Common mistakes

- Calling a standard-user-to-admin technique a UAC bypass.
- Assuming membership in Administrators means the current process is elevated.
- Treating a registry setting as proof of exploitability.
- Ignoring the OS build, patch level and technique-specific prerequisites.
- Using an old UAC bypass proof of concept without checking whether it applies to the target.

## References

- [Microsoft: User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/)
- [Microsoft: How User Account Control works](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/how-it-works)
