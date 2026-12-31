# Unquoted Windows Service Paths

## Objective

Identify a service executable path that contains spaces but is not enclosed in quotes, then check whether Windows path parsing creates a writable executable location.

## Minimal theory

When a service ImagePath contains spaces and the executable path is not quoted, Windows may try more than one candidate path while resolving the executable. A user-writable candidate directory can create an escalation opportunity if the service runs with higher privileges and is started.

A path containing spaces is not enough. You must confirm the exact parsing candidates, existing files, directory permissions, service account and trigger conditions.

## 1. Find service paths

**PowerShell**

~~~powershell
# List service names, run-as accounts and configured executable paths.
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State, PathName
~~~

**CMD.exe**

~~~cmd
REM List service names, run-as accounts and configured executable paths.
wmic service get Name,StartName,State,PathName
REM Query a selected service's configuration.
sc.exe qc __SERVICE_NAME__
~~~

WMIC is deprecated and may be unavailable. Use the PowerShell CIM command when necessary.

## 2. Identify a candidate

A candidate may look like this:

~~~text
C:\Program Files\Vendor App\Service Folder\service.exe -option
~~~

If the executable portion is not quoted, Windows may evaluate candidate paths at spaces, depending on the exact command line. Do not simply copy the full command line into an ACL check. First identify the actual executable path and its possible candidates.

## 3. Check candidate directories

**PowerShell**

~~~powershell
# Check permissions on each candidate directory identified from the path.
Get-Acl -LiteralPath 'C:\Program Files\Vendor App' | Format-List
Get-Acl -LiteralPath 'C:\Program Files' | Format-List
~~~

**CMD.exe**

~~~cmd
REM Check permissions on each candidate directory identified from the path.
icacls "C:\Program Files\Vendor App"
icacls "C:\Program Files"
~~~

## 4. What must be true?

- The service path is actually unquoted.
- The command line has a space before the intended executable.
- A candidate executable path is valid for Windows path resolution.
- The current user can create or modify the relevant candidate file.
- The service runs under a more privileged identity.
- The service will start or restart under conditions the tester can influence.

If any required condition is missing, the path may not be exploitable.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_Service | Queries service configuration through CIM. |
| Select-Object | Displays selected service properties. |
| Name | Internal service name. |
| StartName | Service run-as account. |
| PathName | Configured executable path and arguments. |
| sc.exe qc | Shows one service's configuration. |
| Get-Acl | Reads file or directory permissions. |
| icacls | Displays file and directory ACLs. |
| __SERVICE_NAME__ | Replace with the exact internal service name. |

## 6. Troubleshooting

- **Path is quoted:** This specific unquoted-path condition does not apply.
- **No writable candidate directory:** Do not treat the service as vulnerable through this method.
- **Service runs as a low-privileged account:** It may not provide a privilege increase.
- **A candidate file already exists:** Confirm which executable Windows resolves and whether it is actually loaded.
- **Service cannot be restarted:** Identify the real trigger and permissions; do not assume a restart is possible.

## References

- [Microsoft: CreateServiceW](https://learn.microsoft.com/en-us/windows/win32/api/winsvc/nf-winsvc-createservicew)
- [Microsoft: sc.exe qc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-qc)
- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
