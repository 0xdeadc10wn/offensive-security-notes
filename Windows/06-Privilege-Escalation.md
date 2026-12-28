# Windows Local Privilege Escalation

## Objective

Determine whether the current Windows principal can reach a more privileged local context through a verified weakness. The usual targets are membership in the local Administrators group or execution as NT AUTHORITY\SYSTEM, but another user context may be the required next step.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, comments and command breakdowns.

Privilege escalation is evidence-driven. A suspicious service, privilege or old OS build is a lead, not proof.

## 1. Establish the current context first

~~~cmd
REM Display information about the current Windows identity.
whoami
REM Display information about the current Windows identity.
whoami /all
REM Display the computer's hostname.
hostname
REM Display Windows system information.
systeminfo
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `whoami` | Command/tool | Displays the identity of the current Windows user. |
| `/all` | Flag/option | whoami: displays the full current identity and token information. |
| `hostname` | Command/tool | Displays the computer's hostname. |
| `systeminfo` | Command/tool | Displays Windows operating-system and computer information. |
PowerShell:

~~~powershell
# Query Windows service or operating-system information.
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture
# List installed Windows updates.
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 20 HotFixID, InstalledOn
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `Get-CimInstance` | Command/tool | PowerShell cmdlet that queries Windows system information through CIM/WMI. |
| `Get-HotFix` | Command/tool | PowerShell cmdlet that lists installed Windows updates/hotfixes. |
| `-Descending` | Flag/option | PowerShell: sorts results from newest/highest to oldest/lowest. |
| `-First` | Flag/option | PowerShell: limits output to the first specified number of objects. |


Record the current user, SID, groups, enabled privileges, integrity level, build, architecture and patch context.

## 2. Check user rights and built-in groups

~~~cmd
REM Display information about the current Windows identity.
whoami /priv
REM Display information about the current Windows identity.
whoami /groups
REM List the members of the local Administrators group.
net localgroup administrators
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `whoami` | Command/tool | Displays the identity of the current Windows user. |
| `/priv` | Flag/option | Displays privileges in the current access token. |
| `/groups` | Flag/option | Displays the current user's group memberships. |
| `net localgroup administrators` | Command | Lists accounts and groups in the local Administrators group. |
| `net localgroup administrators` | Command | Lists accounts and groups in the local Administrators group. |


Pay attention to privileges such as:
- SeImpersonatePrivilege
- SeAssignPrimaryTokenPrivilege
- SeBackupPrivilege
- SeRestorePrivilege
- SeDebugPrivilege
- SeTakeOwnershipPrivilege
- SeLoadDriverPrivilege

A privilege being listed does not automatically mean it is enabled or exploitable. Understand its semantics, operating-system context and required conditions. Group membership can also provide rights not obvious from the username.

## 3. Services

Inventory services and their execution identities:

~~~cmd
REM List all Windows services, including stopped services.
sc.exe query state= all
REM List Windows service details, including path and run-as account.
wmic service get name,displayname,pathname,startname,startmode
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `sc.exe` | Command/tool | Queries or manages Windows services. |
| `wmic` | Command/tool | Queries Windows management information. It is deprecated on current Windows releases. |
| `state= all` | Argument/value | Tells sc.exe to display services in every state, including stopped services. |


PowerShell alternative:

~~~powershell
# Query Windows service or operating-system information.
Get-CimInstance Win32_Service | Select-Object Name, State, StartName, PathName
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `Get-CimInstance` | Command/tool | PowerShell cmdlet that queries Windows system information through CIM/WMI. |


For a candidate service:

~~~cmd
REM Show the configuration of the selected service.
sc.exe qc __SERVICE_NAME__
REM Show the security descriptor of the selected service.
sc.exe sdshow __SERVICE_NAME__
REM Display permissions on the selected file or directory.
icacls "__FILE_PATH__"
REM Display permissions on the selected file or directory.
icacls "__DIRECTORY_PATH__"
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `sc.exe` | Command/tool | Queries or manages Windows services. |
| `icacls` | Command/tool | Displays or changes permissions on files and directories. |
| `__SERVICE_NAME__` | Placeholder | Replace with the service name, not its display name. |
| `__FILE_PATH__` | Placeholder | Full path to the service executable or other file being checked. |
| `__DIRECTORY_PATH__` | Placeholder | Full path to the directory containing the executable or other file. |
| `qc` | sc.exe option | Displays service configuration, including the binary path and start account. |
| `sdshow` | sc.exe option | Displays the service security descriptor, which controls who can access or modify the service. |


Investigate:
- Can the current user change the service configuration?
- Can the user replace or modify the executable?
- Can the user write to a parent directory?
- Does the service run under SYSTEM or another privileged account?
- Is the service binary path quoted correctly?
- Does the service load DLLs from a writable search location?
- Is the service actually started or triggered under the conditions being assessed?

A service running as SYSTEM is not exploitable unless the current principal can influence a resource or configuration that the privileged service uses.

### Unquoted service paths

An unquoted executable path containing spaces may be parsed ambiguously by Windows when the service starts. Check the exact ImagePath, identify possible path candidates and inspect each relevant directory ACL. Do not assume a path is vulnerable just because it contains spaces: the executable location, existing files, write permissions and service restart/trigger conditions all matter.

## 4. Scheduled tasks and startup items

~~~cmd
REM Query scheduled-task details.
schtasks /query /fo LIST /v
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `schtasks` | Command/tool | Queries or manages scheduled tasks. |
| `/query` | Flag/option | Queries information rather than changing the target setting. |
| `/fo` | Flag/option | schtasks: sets the output format. |
| `/v` | Flag/option | For schtasks, displays detailed information about each scheduled task. |


PowerShell:

~~~powershell
# List scheduled tasks.
Get-ScheduledTask | Select-Object TaskName, TaskPath, State, Author
# Query Windows service or operating-system information.
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location, User
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `Get-ScheduledTask` | Command/tool | PowerShell cmdlet that lists scheduled tasks. |
| `Get-CimInstance` | Command/tool | PowerShell cmdlet that queries Windows system information through CIM/WMI. |


For an interesting task, determine:
- Run-as account and highest-privilege setting.
- Executable/script and arguments.
- Trigger and execution conditions.
- Permissions on the file and every parent directory.
- Whether the task can be modified or merely observed.

A task configured to run as SYSTEM is not automatically an escalation path.

## 5. File and directory permissions

~~~cmd
REM Display permissions on the selected file or directory.
icacls "__FILE_PATH__"
REM Display permissions on the selected directory.
icacls "__DIRECTORY_PATH__"
REM Check the selected object's effective access permissions.
accesschk.exe -uws "__DIRECTORY_PATH__"
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `icacls` | Command/tool | Displays or changes permissions on files and directories. |
| `__FILE_PATH__` | Placeholder | Full path to the file. |
| `__DIRECTORY_PATH__` | Placeholder | Full path to the directory. |
| `accesschk.exe` | Command/tool | Sysinternals tool that checks effective permissions on Windows objects. |
| `-u` | Flag | AccessChk: hides errors while it checks objects. |
| `-w` | Flag | AccessChk: shows only objects where write access is present. |
| `-s` | Flag | AccessChk: searches through subdirectories. |

The combined option `-uws` applies all three options.


AccessChk is a Sysinternals tool and may not be installed. Check the tool's official documentation and use only a trusted copy in an authorised lab.

Understand the difference between read, write, modify, execute, delete, ownership and permission-change rights. Inspect parent directories as well as the file itself.

## 6. Registry permissions and installer policy

Check AlwaysInstallElevated in both machine and current-user policy locations:

~~~cmd
REM Read the selected Windows registry key or value.
reg query HKLM\Software\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
REM Read the selected Windows registry key or value.
reg query HKCU\Software\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `reg` | Command/tool | Queries or changes the Windows registry. |
| `/v` | Flag/option | For reg query, specifies the registry value name to display. |


Both values must be enabled for the classic AlwaysInstallElevated condition to apply. A single enabled value is insufficient.

For service registry permissions, inspect the specific service key and its ACL rather than assuming that all HKLM registry keys are writable.

## 7. DLL search-order and application weaknesses

Investigate when there is evidence of a privileged application loading a library from a location writable by the current user.

Questions:
- Which DLL name is requested?
- What search order applies to this process?
- Which directories are searched?
- Can the current principal write to one of those directories?
- Is the process privileged and will it load the relevant library again?
- Are safe DLL search settings or explicit paths changing the behaviour?

Do not treat every missing DLL message as a hijacking opportunity.

## 8. Kernel and driver vulnerabilities

Kernel exploitation should generally follow basic permission and configuration checks, not replace them.

Before researching a kernel CVE, collect:
- Exact Windows build and architecture.
- Installed hotfixes and patch history.
- Vulnerable component and affected configuration.
- Required privileges and exploit prerequisites.
- Stability and impact of the proof of concept.

A CVE that affects a broad version range may already be patched or require a configuration absent from the target.

## 9. Automated enumeration

Tools such as WinPEAS and PrivescCheck can help identify leads. Use them after or alongside manual situational awareness.

Treat output as a hypothesis:
1. Reproduce the finding with built-in commands.
2. Inspect the exact object and ACL.
3. Confirm the current principal can exercise the relevant permission.
4. Verify the privileged execution context and trigger.
5. Research prerequisites before exploitation.

Automated output can be incomplete, noisy or misinterpreted.

## 10. Practical prioritisation

| Priority | Area | Why |
|---:|---|---|
| 1 | Current identity, groups and privileges | Defines what the account can already do |
| 2 | Credential and application-data discovery | Credentials may provide a simpler path |
| 3 | Services and service ACLs | Common misconfiguration class |
| 4 | Scheduled tasks and scripts | Privileged automation may use weakly protected files |
| 5 | Writable application directories, startup and DLL paths | Check whether privileged code consumes writable content |
| 6 | Registry and installer policy | Verify exact policy and ACL conditions |
| 7 | Kernel/driver vulnerabilities | Requires accurate version and patch matching |

This is a triage order, not a guarantee that a particular class will be present.

## 11. Finish with proof

After a successful escalation, verify the resulting identity:

~~~cmd
REM Display information about the current Windows identity.
whoami
REM Display information about the current Windows identity.
whoami /groups
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `whoami` | Command/tool | Displays the identity of the current Windows user. |
| `/groups` | Flag/option | whoami: displays the current user's group memberships. |


Record the exact misconfiguration, required conditions, evidence and remediation. Do not publish a machine's flags or credentials.

## References

- [HTB Academy - Windows Privilege Escalation](https://academy.hackthebox.com/course/preview/windows-privilege-escalation)
- [HackTricks - Windows Local Privilege Escalation](https://book.hacktricks.wiki/en/windows-hardening/windows-local-privilege-escalation/)
- [Microsoft - sc.exe query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-query)
- [Microsoft - Configuring a service using SC](https://learn.microsoft.com/en-us/windows/desktop/services/configuring-a-service-using-sc)
- [Microsoft - icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft - schtasks](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
- [Microsoft Sysinternals - AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
