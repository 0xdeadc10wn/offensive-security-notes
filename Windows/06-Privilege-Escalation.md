# Windows Local Privilege Escalation

## Objective

Determine whether the current Windows principal can reach a more privileged local context through a verified weakness. The usual targets are membership in the local Administrators group or execution as NT AUTHORITY\SYSTEM, but another user context may be the required next step.

Privilege escalation is evidence-driven. A suspicious service, privilege or old OS build is a lead, not proof.

## 1. Establish the current context first

~~~cmd
whoami
whoami /all
hostname
systeminfo
~~~

PowerShell:

~~~powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber, OSArchitecture
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 20 HotFixID, InstalledOn
~~~

Record the current user, SID, groups, enabled privileges, integrity level, build, architecture and patch context.

## 2. Check user rights and built-in groups

~~~cmd
whoami /priv
whoami /groups
net localgroup administrators
~~~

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
sc.exe query state= all
wmic service get name,displayname,pathname,startname,startmode
~~~

PowerShell alternative:

~~~powershell
Get-CimInstance Win32_Service | Select-Object Name, State, StartName, PathName
~~~

For a candidate service:

~~~cmd
sc.exe qc SERVICE
sc.exe sdshow SERVICE
icacls "C:\Path\To\service.exe"
icacls "C:\Path\To"
~~~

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
schtasks /query /fo LIST /v
~~~

PowerShell:

~~~powershell
Get-ScheduledTask | Select-Object TaskName, TaskPath, State, Author
Get-CimInstance Win32_StartupCommand | Select-Object Name, Command, Location, User
~~~

For an interesting task, determine:
- Run-as account and highest-privilege setting.
- Executable/script and arguments.
- Trigger and execution conditions.
- Permissions on the file and every parent directory.
- Whether the task can be modified or merely observed.

A task configured to run as SYSTEM is not automatically an escalation path.

## 5. File and directory permissions

~~~cmd
icacls "C:\Path\To\InterestingFile"
icacls "C:\Path\To\ParentDirectory"
accesschk.exe -uws "C:\Path\To\InterestingDirectory"
~~~

AccessChk is a Sysinternals tool and may not be installed. Check the tool's official documentation and use only a trusted copy in an authorised lab.

Understand the difference between read, write, modify, execute, delete, ownership and permission-change rights. Inspect parent directories as well as the file itself.

## 6. Registry permissions and installer policy

Check AlwaysInstallElevated in both machine and current-user policy locations:

~~~cmd
reg query HKLM\Software\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
reg query HKCU\Software\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
~~~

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
whoami
whoami /groups
~~~

Record the exact misconfiguration, required conditions, evidence and remediation. Do not publish a machine's flags or credentials.

## References

- [HTB Academy - Windows Privilege Escalation](https://academy.hackthebox.com/course/preview/windows-privilege-escalation)
- [HackTricks - Windows Local Privilege Escalation](https://book.hacktricks.wiki/en/windows-hardening/windows-local-privilege-escalation/)
- [Microsoft - sc.exe query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-query)
- [Microsoft - Configuring a service using SC](https://learn.microsoft.com/en-us/windows/desktop/services/configuring-a-service-using-sc)
- [Microsoft - icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft - schtasks](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
- [Microsoft Sysinternals - AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
