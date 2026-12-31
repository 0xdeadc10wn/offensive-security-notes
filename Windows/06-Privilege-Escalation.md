# Windows Local Privilege Escalation

This file is the **workflow and starting point**. It is not meant to contain every attack technique. Each vector has its own guide in the [Privilege Escalation index](./Attacks/Privilege-Escalation/README.md).

## Goal

Move from the current Windows account to a more privileged local account, commonly local Administrator or NT AUTHORITY\\SYSTEM. Do not assume a finding is exploitable until you prove that the current user can influence something a privileged process uses.

## 1. Establish your current context

**PowerShell**
~~~powershell
# Show the current user, groups and privileges.
whoami.exe /all

# Show Windows version, build and architecture.
Get-CimInstance Win32_OperatingSystem |
    Select-Object Caption, Version, BuildNumber, OSArchitecture

# Show the computer name.
$env:COMPUTERNAME
~~~

**CMD.exe**
~~~cmd
REM Show the current user, groups and privileges.
whoami /all

REM Show Windows version, build and architecture.
systeminfo

REM Show the computer name.
hostname
~~~

If systeminfo is denied or unavailable, use the PowerShell CIM command. If PowerShell CIM is unavailable, record what ver and systeminfo can provide and continue with the information available.

## 2. Run the first enumeration pass

| Area | What to look for | Guide |
|---|---|---|
| Services | Run-as account, executable path, service permissions, writable files, DLL loading and management interfaces | [Service guides](./Attacks/Privilege-Escalation/README.md#service-guides) |
| Scheduled tasks | Task principal, action, trigger and writable script/executable | [Scheduled task abuse](./Attacks/Privilege-Escalation/02-Scheduled-Tasks/Scheduled-Task-Abuse.md) |
| Token privileges | Assigned and enabled privileges in the current token | [Token privileges](./Attacks/Privilege-Escalation/03-Token-Privileges/Token-Privileges.md) |
| Local groups | Membership and the actual rights provided on this host | [Privileged groups](./Attacks/Privilege-Escalation/06-Privileged-Groups/Privileged-Groups.md) |
| Files and directories | Whether a privileged process uses a file or directory the current user can change | [Writable directories](./Attacks/Privilege-Escalation/04-File-and-Registry/Writable-Directories.md) |
| Registry | Whether a privileged process reads a key/value the current user can modify | [Registry abuse](./Attacks/Privilege-Escalation/04-File-and-Registry/Registry-Abuse.md) |
| Startup items | Which account triggers the item and whether its target is writable | [Startup and autorun abuse](./Attacks/Privilege-Escalation/04-File-and-Registry/Startup-and-Autorun-Abuse.md) |
| Installed software | Exact product version, process identity and known local vulnerabilities | [Local application exploitation](./Attacks/Privilege-Escalation/09-Local-Software-Exploitation/Local-Application-Exploitation.md) |
| OS and drivers | Exact build, patches, architecture and loaded drivers | [Kernel and driver exploitation](./Attacks/Privilege-Escalation/08-Kernel/Kernel-Exploitation.md) |
| Credentials | Passwords, tokens or secrets that may provide another account | [Credential discovery](./05-Credential-Discovery.md) |

## 3. Follow the evidence

For every interesting result, answer these questions:

1. **What can I control?** A service object, file, directory, registry value, task, DLL search location or token privilege?
2. **Who uses it?** Which service account, scheduled-task principal or privileged process reads or executes it?
3. **What can I change?** Read permission is not write permission. Confirm the effective rights of the current user and their groups.
4. **What triggers it?** Service start, task trigger, logon, application action or system restart?
5. **What is the impact?** Does the action actually run under a higher-privileged identity?

A service running as SYSTEM, a writable directory, an unusual privilege or an old Windows build is only a lead. It is not proof of a vulnerability.

## 4. Use the matching vector guide

Open the [Windows Privilege Escalation index](./Attacks/Privilege-Escalation/README.md). Each guide explains one technique, its conditions, enumeration commands, checks, lab validation, common mistakes and references.

Commands are labelled as **PowerShell**, **CMD.exe** or **Kali/Linux**. A CMD equivalent is included only when one genuinely exists. Replace every value written as __PLACEHOLDER__ with the information found on the target.

## 5. Verify the result

**PowerShell**
~~~powershell
# Show the identity of the current process.
[Security.Principal.WindowsIdentity]::GetCurrent().Name

# Show groups and privileges in the current token.
whoami.exe /all
~~~

**CMD.exe**
~~~cmd
REM Show the identity of the current process.
whoami

REM Show groups and privileges in the current token.
whoami /all
~~~

Do not call an escalation successful because a command returned exit code 0. Verify the new identity and token.

## Important reminders

- Service-object permissions, service executable permissions and registry permissions are different.
- A task or service running as SYSTEM is not automatically exploitable.
- A UAC bypass generally targets a filtered local-administrator token. It is not a normal standard-user-to-administrator technique.
- A listed token privilege is not automatically enabled or exploitable.
- Match kernel or application vulnerabilities to the exact installed version and prerequisites.
- Use automated tools as a source of leads. Confirm important results manually.

## Next

Start with the [Privilege Escalation index](./Attacks/Privilege-Escalation/README.md). Keep detailed technique notes in their dedicated files so this workflow stays easy to scan.
