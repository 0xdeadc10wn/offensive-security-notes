# Windows Local Privilege Escalation

## Objective

Determine whether the current Windows account can reach a more privileged local context through a verified weakness. Common targets are local Administrator or NT AUTHORITY\SYSTEM, but another user or service account may be the next useful step.

**Main rule:** Privilege escalation is evidence-driven. A service running as SYSTEM, an unusual privilege, an old build or a writable directory is a lead, not proof.

Detailed attack guides are in [Windows Privilege Escalation](./Attacks/Privilege-Escalation/README.md). Use that index when a finding matches a technique.

## 1. Establish the current context

Run these first. They help explain what the current process can already access.

**PowerShell**

~~~powershell
# Show the current Windows identity, groups and privileges.
whoami.exe /all
# Show the current process identity using .NET.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
# Show operating-system edition, build and architecture.
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture
# Show the current process integrity context indirectly through token group details.
whoami.exe /groups
~~~

**CMD.exe**

~~~cmd
REM Show the current Windows identity, groups and privileges.
whoami /all
REM Show the computer name.
hostname
REM Show operating-system edition, build and architecture.
systeminfo
REM Show Windows version information.
ver
~~~

If systeminfo returns Access is denied or is unavailable, do not assume the information does not exist. Use the PowerShell CIM query where possible. whoami and ver are useful lighter alternatives, but ver does not show the full build/patch context.

### Command breakdown

| Command or part | Meaning |
|---|---|
| whoami /all | Displays current identity, group membership and token privileges. |
| [Security.Principal.WindowsIdentity]::GetCurrent().Name | PowerShell/.NET: displays the identity of the current process. |
| Get-CimInstance Win32_OperatingSystem | Queries OS properties through CIM. |
| Select-Object | Displays selected properties from an object. |
| systeminfo | Displays Windows OS, hardware and patch-summary information. |
| hostname | Displays the computer name. |
| ver | Displays Windows version information. |

Record: username, SID, groups, enabled/disabled privileges, integrity level, hostname, OS build, architecture and domain membership.

## 2. Check groups and token privileges

**PowerShell**

~~~powershell
# Display the current token's groups and privileges.
whoami.exe /all
# List local groups.
Get-LocalGroup
# List members of the local Administrators group.
Get-LocalGroupMember -Group Administrators
~~~

**CMD.exe**

~~~cmd
REM Display the current token's groups and privileges.
whoami /all
REM List local groups.
net localgroup
REM List members of the local Administrators group.
net localgroup Administrators
REM List only token privileges.
whoami /priv
~~~

If Get-LocalGroup or Get-LocalGroupMember is unavailable, use net localgroup. Some PowerShell LocalAccounts cmdlets are unavailable in older systems or certain 32-bit sessions.

Pay attention to SeImpersonatePrivilege, SeAssignPrimaryTokenPrivilege, SeBackupPrivilege, SeRestorePrivilege, SeDebugPrivilege and SeTakeOwnershipPrivilege. A listed privilege is not automatically enabled or exploitable. Use the [Token Privilege Abuse guide](./Attacks/Privilege-Escalation/03-Token-Privileges/Token-Privileges.md).

## 3. Enumerate services and their execution accounts

Services are an important investigation area. Identify custom services, services running as privileged accounts, their executable paths and the permissions on relevant files/directories.

**PowerShell**

~~~powershell
# List service name, display name, state, run-as account and executable path.
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartName, PathName
# Inspect one service after finding its internal name.
Get-CimInstance Win32_Service -Filter "Name='__SERVICE_NAME__'" |
    Format-List Name, DisplayName, State, StartName, PathName, StartMode
~~~

**CMD.exe**

~~~cmd
REM List service states.
sc.exe query state= all
REM Show one service's configuration, including binary path and run-as account.
sc.exe qc __SERVICE_NAME__
REM List service configuration details where WMIC is available.
wmic service get Name,DisplayName,State,StartName,PathName
~~~

WMIC is deprecated and may be missing on newer systems. Use the PowerShell CIM command as the alternative. There is no direct native PowerShell cmdlet that replaces every sc.exe operation; PowerShell can invoke sc.exe directly.

For each interesting service, ask:

- Does it run as LocalSystem or another privileged account?
- Can the current user modify the executable or a parent directory?
- Can the current user change the service object's DACL/configuration?
- Is its path unquoted?
- Does it load DLLs or plugins from a writable location?
- Does it expose a management interface, API or script/plugin feature?
- Can the user trigger the service or its privileged functionality?

Use the [Service Attack Guides](./Attacks/Privilege-Escalation/README.md#attack-guides).

## 4. Enumerate listening ports and processes

A service may expose an interface only on localhost. Correlate listening ports with process IDs and service names.

**PowerShell**

~~~powershell
# List TCP listeners and the owning process IDs.
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
# Map process IDs to process names and executable paths.
Get-Process | Select-Object Id, ProcessName, Path
~~~

**CMD.exe**

~~~cmd
REM List network connections and listening ports with numeric addresses and PIDs.
netstat -ano
REM Map running processes to hosted services.
tasklist /svc
REM Display process names and IDs.
tasklist
~~~

CMD has no direct built-in command with the same structured output as Get-NetTCPConnection. netstat -ano is the practical alternative. A loopback-only interface may still be reachable through an authorised local port forward from Kali/Linux.

## 5. Inspect scheduled tasks and startup items

**PowerShell**

~~~powershell
# List scheduled tasks and their principals.
Get-ScheduledTask | Select-Object TaskName, TaskPath, State, Principal
# List startup commands and their configured locations/users.
Get-CimInstance Win32_StartupCommand |
    Select-Object Name, Command, Location, User
~~~

**CMD.exe**

~~~cmd
REM Query scheduled tasks in detailed list format.
schtasks /query /fo LIST /v
REM Inspect common machine-wide Run startup values.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
REM Inspect current-user Run startup values.
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
~~~

For a candidate task, identify its run-as principal, action, trigger, working directory and permissions on the executable/script and all parent directories. A task running as SYSTEM is not automatically exploitable.

See [Scheduled Task Abuse](./Attacks/Privilege-Escalation/02-Scheduled-Tasks/Scheduled-Task-Abuse.md) and [Startup and Autorun Abuse](./Attacks/Privilege-Escalation/04-File-and-Registry/Startup-and-Autorun-Abuse.md).

## 6. Inspect installed applications and relevant configuration

Do not search thousands of files without a reason. First identify the service or application, then inspect its installation directory and configuration.

**PowerShell**

~~~powershell
# Read installed application metadata from common registry locations.
$uninstall = @(
  'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*',
  'HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
  'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*'
)
Get-ItemProperty -Path $uninstall -ErrorAction SilentlyContinue |
    Select-Object DisplayName, DisplayVersion, Publisher, InstallLocation
# List files in a known application directory, including hidden entries.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -Force
~~~

**CMD.exe**

~~~cmd
REM Query common 64-bit installed application metadata.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Uninstall" /s
REM Query common 32-bit installed application metadata on 64-bit Windows.
reg query "HKLM\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall" /s
REM List files in the identified application directory, including hidden entries.
dir /a "__APP_DIRECTORY__"
~~~

The registry output can be large. Narrow it to an identified product or key. Avoid WMIC product as a general inventory method because Win32_Product queries can trigger Windows Installer consistency checks.

Inspect likely application configuration files such as .ini, .config, .xml, .json, scripts, logs and backups. Search only the relevant application's directory first.

See [Windows Credential Discovery](./05-Credential-Discovery.md) and [Local Application Exploitation](./Attacks/Privilege-Escalation/09-Local-Software-Exploitation/Local-Application-Exploitation.md).

## 7. Check file, directory and registry permissions

**PowerShell**

~~~powershell
# Inspect permissions on a known file.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List
# Inspect permissions on a known directory.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
# Inspect permissions on a relevant registry key.
Get-Acl -LiteralPath 'Registry::HKEY_LOCAL_MACHINE\__REGISTRY_KEY__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM Inspect permissions on a known file or directory.
icacls "__FILE_PATH__"
icacls "__DIRECTORY_PATH__"
REM Read values from a relevant registry key.
reg query "HKLM\__REGISTRY_KEY__"
~~~

CMD reg query reads registry values but does not display the key's security descriptor. Use a trusted AccessChk build for registry-key permission checks. Do not confuse the ability to read a registry value with the ability to modify it.

## 8. Choose the next guide based on evidence

| Observation | Next investigation |
|---|---|
| Service runs as SYSTEM and its binary/configuration path may be writable | [Service Misconfiguration](./Attacks/Privilege-Escalation/01-Service/Service-Misconfiguration.md) |
| Current user may control service start/stop/configuration rights | [Service DACL Abuse](./Attacks/Privilege-Escalation/01-Service/Service-DACL-Abuse.md) |
| Service path contains spaces and is not quoted | [Unquoted Service Paths](./Attacks/Privilege-Escalation/01-Service/Unquoted-Service-Paths.md) |
| Privileged service exposes an API, plugin or script feature | [Privileged Service Abuse](./Attacks/Privilege-Escalation/01-Service/Privileged-Service-Abuse.md) |
| Privileged process may load a DLL from a writable directory | [DLL Hijacking](./Attacks/Privilege-Escalation/05-DLL-Hijacking/DLL-Hijacking.md) |
| Scheduled task runs as a privileged account and uses a writable target | [Scheduled Task Abuse](./Attacks/Privilege-Escalation/02-Scheduled-Tasks/Scheduled-Task-Abuse.md) |
| whoami /priv shows a relevant assigned privilege | [Token Privileges](./Attacks/Privilege-Escalation/03-Token-Privileges/Token-Privileges.md) |
| Both AlwaysInstallElevated registry values may be 1 | [AlwaysInstallElevated](./Attacks/Privilege-Escalation/04-File-and-Registry/AlwaysInstallElevated.md) |
| Startup item or autorun target may be writable | [Startup and Autorun Abuse](./Attacks/Privilege-Escalation/04-File-and-Registry/Startup-and-Autorun-Abuse.md) |
| Current account belongs to a powerful local group | [Privileged Groups](./Attacks/Privilege-Escalation/06-Privileged-Groups/Privileged-Groups.md) |
| Current account is already a local admin with a filtered token | [UAC Assessment](./Attacks/Privilege-Escalation/07-UAC/UAC-Bypass.md) |
| Exact OS build or driver may match a local vulnerability | [Kernel and Driver Exploitation](./Attacks/Privilege-Escalation/08-Kernel/Kernel-Exploitation.md) |
| Installed application/component may have a local vulnerability | [Local Application Exploitation](./Attacks/Privilege-Escalation/09-Local-Software-Exploitation/Local-Application-Exploitation.md) |
| New username/password/hash or application secret discovered | [Credential Discovery](./05-Credential-Discovery.md) |

## 9. Automated enumeration

Tools such as WinPEAS and PrivescCheck can help identify leads. Use them alongside manual enumeration, not as a replacement.

For every interesting result:

1. Reproduce it with built-in commands.
2. Identify the exact object and its owner/ACL.
3. Confirm the current principal has the relevant effective permission.
4. Identify the privileged account or process that consumes the object.
5. Confirm the trigger and exploit prerequisites.
6. Verify the resulting identity after a lab test.

Automated output can be incomplete, noisy or misinterpreted.

## 10. Troubleshooting access-denied results

An Access is denied message does not prove that the information is absent. It means the current principal or session could not perform that query.

Try a different built-in query, use a less detailed query, inspect the relevant service/application configuration, or continue with the evidence already available. Do not repeatedly run the same blocked command or assume a missing output means a clean system.

Examples:
- If systeminfo is denied, try the PowerShell Win32_OperatingSystem CIM query.
- If WMIC is unavailable, use PowerShell Get-CimInstance.
- If Get-LocalGroupMember is unavailable, use net localgroup.
- If structured TCP enumeration is unavailable, use netstat -ano.
- If a service's application-specific interface is local-only, consider an authorised port forward from Kali/Linux.

## 11. Finish with proof

After any successful escalation, verify the actual identity.

**PowerShell**

~~~powershell
# Display the current Windows identity.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
# Display token groups and privileges.
whoami.exe /all
~~~

**CMD.exe**

~~~cmd
REM Display the current Windows identity.
whoami
REM Display token groups and privileges.
whoami /all
~~~

Record the evidence, required conditions, exact weakness and remediation. Do not publish machine flags, real credentials, hashes, tokens or private keys.

## References

- [HTB Academy: Windows Privilege Escalation](https://academy.hackthebox.com/course/preview/windows-privilege-escalation)
- [HackTricks: Windows Local Privilege Escalation](https://book.hacktricks.wiki/en/windows-hardening/windows-local-privilege-escalation/)
- [Microsoft: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Microsoft: Win32_Service](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service)
- [Microsoft: sc.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc)
- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft: schtasks](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
