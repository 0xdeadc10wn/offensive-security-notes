# Windows Service DACL Abuse

## What this technique means

A Windows service has a **security descriptor**. Its Discretionary Access Control List (DACL) decides which users and groups can perform actions on the service object.

A weak DACL may let a low-privileged user change a service configuration or control its state. This is separate from permission to modify the service executable on disk.

## Conditions to check

- The service runs as a more privileged account, such as LocalSystem.
- The current user or one of their groups has a relevant service right.
- The right allows an action that can influence privileged execution.
- The service can be started or restarted, or another usable trigger exists.

Rights such as query status or query configuration are usually for reading information. They do not, by themselves, allow configuration changes.

## 1. Identify a candidate service

**PowerShell**
~~~powershell
# List service names, run-as accounts, state and configured executable paths.
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, StartName, State, PathName

# Inspect one service. Replace the placeholder with its internal service name.
Get-CimInstance Win32_Service -Filter "Name='__SERVICE_NAME__'" |
    Format-List Name, StartName, State, PathName, StartMode
~~~

**CMD.exe**
~~~cmd
REM Show all service states.
sc.exe query state= all

REM Show the selected service configuration and run-as account.
sc.exe qc __SERVICE_NAME__

REM Show the selected service's current state.
sc.exe query __SERVICE_NAME__
~~~

Use the **internal service name**, not the display name, for sc.exe.

## 2. Read the service security descriptor

**PowerShell**
~~~powershell
# Display the service security descriptor in SDDL format.
sc.exe sdshow __SERVICE_NAME__
~~~

**CMD.exe**
~~~cmd
REM Display the service security descriptor in SDDL format.
sc.exe sdshow __SERVICE_NAME__
~~~

There is no built-in PowerShell cmdlet that directly replaces sc.exe sdshow. PowerShell can run the same Windows executable.

SDDL is a compact format for describing security settings. Do not guess what an ACE means from a few letters. Resolve the SID and decode the granted rights before deciding that the service is writable.

## 3. Check effective service permissions with AccessChk

AccessChk is a separate Microsoft Sysinternals utility. It is not built into Windows. Use a trusted copy in the lab.

**PowerShell**
~~~powershell
# Check write access to this service for the current account.
# Replace __CURRENT_ACCOUNT__ with the DOMAIN\User or COMPUTER\User shown by whoami.
.\accesschk.exe -uwcv "__CURRENT_ACCOUNT__" __SERVICE_NAME__
~~~

**CMD.exe**
~~~cmd
REM Check write access to this service for the current account.
REM Replace __CURRENT_ACCOUNT__ with the DOMAIN\User or COMPUTER\User shown by whoami.
accesschk.exe -uwcv "__CURRENT_ACCOUNT__" __SERVICE_NAME__
~~~

You can also check the built-in Users group as a quick lead:

~~~cmd
accesschk.exe -uwcv "Users" __SERVICE_NAME__
~~~

Do not assume that a group name represents every effective permission. Check the actual account and its group membership.

## 4. Understand the AccessChk options

| Part | Meaning |
|---|---|
| accesschk.exe | Microsoft Sysinternals tool that reports effective permissions. |
| -u | Suppresses errors. |
| -w | Shows objects where write access is present. |
| -c | Treats the target as a Windows service. |
| -v | Shows the specific access rights in more detail. |
| __CURRENT_ACCOUNT__ | Replace with the account shown by whoami, such as DOMAIN\User. |
| __SERVICE_NAME__ | Replace with the internal service name. |

The command intentionally does not use -q. The official AccessChk option list documents -u, -w, -c and -v for this check.

## 5. Rights that matter

| Service right | Meaning | Security impact |
|---|---|---|
| SERVICE_CHANGE_CONFIG | Change the service configuration. | Important if the service runs with higher privileges. |
| SERVICE_START | Start the service. | May provide a trigger after a permitted configuration change. |
| SERVICE_STOP | Stop the service. | May help control the trigger, but is not code execution by itself. |
| SERVICE_QUERY_CONFIG | Read service configuration. | Information only. |
| SERVICE_QUERY_STATUS | Read service state. | Information only. |

A generic write result is a lead. Use the verbose output to identify the exact rights. Some rights are powerful only when combined with other conditions.

## 6. Keep the permission layers separate

| Permission layer | What it controls | How to inspect |
|---|---|---|
| Service-object DACL | Actions on the service object, such as configuration or state changes | sc.exe sdshow, AccessChk -c |
| Executable file ACL | Read/write/execute access to the service binary | PowerShell Get-Acl, CMD icacls |
| Parent-directory ACL | Ability to create, delete or replace files in the directory | PowerShell Get-Acl, CMD icacls |
| Service registry-key ACL | Access to the service's registry configuration | PowerShell Get-Acl, AccessChk -k |

## 7. Common mistakes

- Treating the ability to query a service as the ability to change it.
- Confusing the service DACL with the executable's NTFS permissions.
- Assuming every service write right permits arbitrary command execution.
- Ignoring the service's run-as account.
- Forgetting that a configuration change may require a service restart.
- Assuming a service can be stopped or started just because its configuration can be read.

## 8. Verification

After a lab test, confirm the identity of the process that performed the action.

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

A successful sc.exe command only confirms that the service operation succeeded. It does not prove that the resulting process is SYSTEM.

## References

- [Microsoft: Service Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
- [Microsoft: sc.exe sdshow](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-sdshow)
