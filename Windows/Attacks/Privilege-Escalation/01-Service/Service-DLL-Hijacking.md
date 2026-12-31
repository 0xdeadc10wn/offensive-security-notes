# Windows Service DLL Hijacking

## What this technique means

A Windows service may load DLL files while it starts or while it performs a task. If the service searches a directory the current user can write to, the user may be able to influence which DLL the service loads.

This is different from replacing the service EXE. The target here is a DLL loaded by a privileged service process.

A missing DLL message is only a lead. You must confirm the actual DLL name, search locations, service identity and load behaviour.

## Conditions to check

- The service runs as SYSTEM or another privileged account.
- The service requests a DLL by name or uses a search method that can reach a user-writable directory.
- The current user can create or replace the requested DLL in that directory.
- The DLL is compatible with the service process and expected exports/dependencies.
- The service loads the DLL again through a trigger the tester can reproduce.

## 1. Identify candidate services

**PowerShell**
~~~powershell
# List service names, run-as accounts and executable paths.
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartName, PathName

# List running processes with their IDs and executable paths.
Get-Process | Select-Object Id, ProcessName, Path
~~~

**CMD.exe**
~~~cmd
REM List service executable paths and run-as accounts.
wmic service get Name,State,StartName,PathName

REM List running processes and process IDs.
tasklist /v
~~~

WMIC may be unavailable. Use PowerShell CIM when necessary. tasklist /v may not show a full executable path; use PowerShell or a trusted process-inspection tool when needed.

## 2. Identify the application directory

Use the service PathName as the starting point. Separate the executable path from its arguments, then inspect the relevant installation directory.

**PowerShell**
~~~powershell
# List DLL files under the identified application directory.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -Filter '*.dll' -File -Recurse -Force -ErrorAction SilentlyContinue |
    Select-Object FullName, Length, LastWriteTime

# Inspect permissions on a directory that may be searched.
Get-Acl -LiteralPath '__SEARCH_DIRECTORY__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM List DLL files under the identified application directory.
dir /a /s /b "__APP_DIRECTORY__\*.dll"

REM Inspect permissions on a possible DLL search directory.
icacls "__SEARCH_DIRECTORY__"
~~~

Do not assume that every directory in the application folder is searched. Confirm the actual search behaviour.

## 3. Confirm which DLL the service tries to load

Use Microsoft Sysinternals Process Monitor in an authorised lab.

Suggested filters:

1. Process Name is the service executable.
2. Path ends with .dll.
3. Include file-system activity such as CreateFile and image-loading activity such as Load Image.
4. Look for a DLL request that first returns NAME NOT FOUND and is later loaded from a directory the current user can write to.

A missing-DLL event alone is not enough. The important evidence is that the service searches a user-writable location and then loads the DLL from there.

Process Monitor is an external Sysinternals tool. There is no built-in CMD or PowerShell command that gives the same live view of failed DLL searches.

## 4. Check the search directory permissions

**PowerShell**
~~~powershell
# Read permissions on the directory confirmed by Process Monitor.
Get-Acl -LiteralPath '__SEARCH_DIRECTORY__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Read permissions on the directory confirmed by Process Monitor.
icacls "__SEARCH_DIRECTORY__"
~~~

You need effective permission to create or replace a file in the directory. Check inherited entries, deny entries and group membership.

For an effective-access check, use AccessChk:

~~~cmd
accesschk.exe -uwd "__CURRENT_ACCOUNT__" "__SEARCH_DIRECTORY__"
~~~

AccessChk is a separate Sysinternals utility. Replace __CURRENT_ACCOUNT__ with the account shown by whoami.

## 5. Validate the conditions

Before testing, confirm:

- The service process runs as a privileged identity.
- The requested DLL name is known exactly.
- The user-writable directory is part of the actual search path.
- The service can load a DLL from that location.
- The DLL architecture matches the service process.
- Any required DLL exports and dependencies are understood.
- The service can be restarted or the relevant code path can be triggered.

A DLL with the right name but the wrong architecture or missing required exports may fail to load or cause the service to crash.

## 6. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_Service | Reads service configuration through CIM. |
| StartName | Account used by the service. |
| PathName | Service executable command line and arguments. |
| Get-Process | Lists running processes and their properties. |
| tasklist /v | Lists processes with verbose details. |
| Get-ChildItem -Filter '*.dll' -Recurse | Finds DLL files below the selected directory. |
| dir /a /s /b | Lists files recursively, including hidden entries, in bare format. |
| Get-Acl | Reads a directory security descriptor. |
| icacls | Displays file and directory permissions. |
| accesschk.exe -uwd | Checks effective write access to a directory. |
| __APP_DIRECTORY__ | Replace with the service application's installation directory. |
| __SEARCH_DIRECTORY__ | Replace with the directory confirmed to be in the DLL search path. |
| __CURRENT_ACCOUNT__ | Replace with the account shown by whoami. |

## 7. Common mistakes

- Treating any missing DLL as exploitable.
- Assuming every application uses the same DLL search order.
- Checking only the DLL file and not its parent directory.
- Checking a directory the process never searches.
- Ignoring whether the service runs as SYSTEM or another privileged account.
- Forgetting that a service may need a restart before it loads the DLL again.
- Ignoring process architecture and DLL dependencies.
- Confusing service executable replacement with DLL hijacking.

## Related guides

- [Service misconfiguration](./Service-Misconfiguration.md)
- [Service DACL abuse](./Service-DACL-Abuse.md)
- [General DLL hijacking](../05-DLL-Hijacking/DLL-Hijacking.md)

## References

- [Microsoft: Dynamic-link library search order](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)
- [Microsoft: LoadLibrary](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryw)
- [Microsoft Sysinternals: Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
