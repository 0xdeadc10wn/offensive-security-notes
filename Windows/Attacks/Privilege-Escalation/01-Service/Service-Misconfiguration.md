# Windows Service Misconfiguration

## What this technique means

A Windows service may run as LocalSystem or another privileged account. If a low-privileged user can change a file that the service executes, the service may run that changed file with its own privileges.

Common weak points include:

- The service executable itself is writable.
- A parent directory lets the user replace or create the executable.
- A script, configuration file or plugin used by the service is writable.
- The user can influence a file that the privileged service loads.

A service running as SYSTEM is only a lead. You must prove that the current user can control something the service actually uses.

## Conditions to check

1. The service runs as a higher-privileged account.
2. The current user has effective write/modify permission on the relevant file or directory.
3. The service consumes that object during execution.
4. The service can be triggered again.
5. The change can be made without breaking required service behaviour.

Service-object DACL weaknesses are a separate technique. See [Service DACL Abuse](./Service-DACL-Abuse.md).

## 1. Enumerate services

**PowerShell**
~~~powershell
# List service name, state, run-as account and executable path.
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartName, PathName

# Inspect one service in detail.
Get-CimInstance Win32_Service -Filter "Name='__SERVICE_NAME__'" |
    Format-List Name, DisplayName, State, StartName, PathName, StartMode
~~~

**CMD.exe**
~~~cmd
REM Show one service's configuration, including its run-as account and binary path.
sc.exe qc __SERVICE_NAME__

REM Show current service state.
sc.exe query __SERVICE_NAME__

REM Older alternative: list service names, accounts and paths if WMIC is installed.
wmic service get Name,DisplayName,State,StartName,PathName
~~~

WMIC may be missing on newer Windows installations. Use PowerShell Get-CimInstance or sc.exe qc instead.

## 2. Identify the exact executable path

The PathName property may contain both an executable path and arguments.

Example:

~~~text
"C:\Program Files\Vendor\agent.exe" --service
~~~

The executable is C:\Program Files\Vendor\agent.exe; --service is an argument. Do not check the entire command line as though it were a file path.

If the path is unquoted, inspect it separately using [Unquoted Service Paths](./Unquoted-Service-Paths.md).

## 3. Check file and directory permissions

**PowerShell**
~~~powershell
# Check permissions on the service executable.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List

# Check permissions on its parent directory.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Check permissions on the service executable.
icacls "__FILE_PATH__"

REM Check permissions on its parent directory.
icacls "__DIRECTORY_PATH__"
~~~

Replace the placeholders with the real paths. Check the parent directory as well as the file. If a parent directory is writable, the user may be able to replace or create a file even when the existing executable itself is not writable.

## 4. Interpret permissions

Look for effective permissions such as:

- **Write:** can write data or create files, depending on the object.
- **Modify:** usually allows reading, writing, deleting and changing files.
- **Full Control:** includes broad control over the object and its permissions.

Do not assume that Read, Read & Execute or List Folder Contents allows replacement. Check inherited entries, explicit deny entries and membership in all applicable groups.

For a clearer view, AccessChk can report effective file permissions:

~~~cmd
accesschk.exe -uwv "__CURRENT_ACCOUNT__" "__FILE_PATH__"
accesschk.exe -uwd "__CURRENT_ACCOUNT__" "__DIRECTORY_PATH__"
~~~

AccessChk is a separate Sysinternals tool, not a Windows built-in.

## 5. Identify the trigger

A writable service file is useful only if the service will execute it. Check:

- Is the service running?
- Is it set to Automatic, Manual or Disabled?
- Can the current user stop or start it?
- Will it restart after a reboot or another event?
- Does the service have dependencies?
- Will changing the file prevent the service from starting?

Use the [Service DACL Abuse](./Service-DACL-Abuse.md) guide to check service-object rights. Do not assume file write permission also grants service start/stop permission.

## 6. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_Service | Reads service properties through CIM. |
| Name | Internal service name. |
| StartName | Account used to run the service. |
| PathName | Configured executable path and arguments. |
| StartMode | Service start setting, such as Auto, Manual or Disabled. |
| sc.exe qc | Displays service configuration. |
| sc.exe query | Displays service state. |
| Get-Acl | Reads a file or directory's security descriptor. |
| icacls | Displays file and directory permissions. |
| __SERVICE_NAME__ | Replace with the service's internal name. |
| __FILE_PATH__ | Replace with the exact executable or script path. |
| __DIRECTORY_PATH__ | Replace with the parent directory path. |
| __CURRENT_ACCOUNT__ | Replace with the account shown by whoami. |

## 7. Common problems

- **Access denied:** The current account may not have the required file or directory rights.
- **Service runs as SYSTEM but no escalation:** The user may not control any file or setting the service consumes.
- **Writable file but no trigger:** The user may not be able to start the service or cause it to run again.
- **Service fails after a change:** Dependencies, arguments, architecture or service-specific requirements may have been broken. Restore the original lab state.
- **Only the service DACL is weak:** Follow the separate Service DACL guide.
- **Only a DLL location is writable:** Follow the Service DLL Hijacking guide.

## 8. Verify the result

After testing in a lab, verify the identity of the new process.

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

Do not assume elevation from a successful service start. Confirm the process identity.

## References

- [Microsoft: Win32_Service class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service)
- [Microsoft: sc.exe qc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-qc)
- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
