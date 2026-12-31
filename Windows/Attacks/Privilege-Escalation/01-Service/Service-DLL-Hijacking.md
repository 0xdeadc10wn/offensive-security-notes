# Windows Service DLL Hijacking

## Objective

Identify a privileged Windows service that may load a DLL from a location the current user can influence.

## Minimal theory

A service executable may load DLLs by name rather than using a fully qualified path. Windows DLL search behaviour can cause a DLL to be loaded from a directory searched by the process. If a privileged service searches a user-writable location before the legitimate DLL is found, a lower-privileged user may be able to influence the library that loads.

This is a service-focused form of DLL hijacking. It is different from replacing the service executable.

A missing-DLL event alone does not prove hijacking. Confirm the actual search path, process identity, directory ACL and load behaviour.

## 1. Identify candidate services

**PowerShell**

~~~powershell
# List services with their executable paths and run-as accounts.
Get-CimInstance Win32_Service |
    Select-Object Name, State, StartName, PathName
# List running processes with executable paths.
Get-Process | Select-Object Id, ProcessName, Path
~~~

**CMD.exe**

~~~cmd
REM List service executable paths and run-as accounts.
wmic service get Name,State,StartName,PathName
REM List running processes with process IDs and executable paths.
tasklist /v
~~~

WMIC may be unavailable. Use PowerShell CIM if it is not installed. tasklist /v does not always show full executable paths; use PowerShell or a trusted process-inspection tool when needed.

## 2. Inspect application directories and DLLs

**PowerShell**

~~~powershell
# List DLL files in the identified application directory.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -Filter '*.dll' -File -Recurse -Force -ErrorAction SilentlyContinue |
    Select-Object FullName, Length, LastWriteTime
# Check permissions on a directory that the process may search.
Get-Acl -LiteralPath '__SEARCH_DIRECTORY__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM List DLL files in the identified application directory.
dir /a /s /b "__APP_DIRECTORY__\*.dll"
REM Check permissions on a possible DLL search directory.
icacls "__SEARCH_DIRECTORY__"
~~~

## 3. Confirm the load behaviour

Use a trusted process-monitoring tool in an authorised lab to observe DLL load attempts and the paths searched by the service. Look for a DLL name that is requested and a search location that is writable by the current user.

Record:

- Service process and run-as account.
- DLL name requested.
- Actual search order and searched directories.
- Whether the legitimate DLL is found.
- Whether a searched directory is writable.
- Whether the service will load the DLL again under the privileged identity.

Do not infer the search order from a generic example. It depends on the application, Windows configuration and API used.

## 4. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_Service | Lists service configuration through CIM. |
| Get-Process | Lists processes and their properties. |
| tasklist /v | Lists processes with verbose details. |
| Get-ChildItem -Filter '*.dll' -Recurse | Finds DLL files under the selected directory. |
| Get-Acl | Reads a directory security descriptor. |
| dir /a /s /b | Lists files recursively, including hidden entries, in bare format. |
| icacls | Displays file and directory ACLs. |
| __APP_DIRECTORY__ | Replace with the service application's installation directory. |
| __SEARCH_DIRECTORY__ | Replace with the directory confirmed to be in the DLL search path. |

## 5. Common mistakes

- Treating any missing DLL as exploitable.
- Assuming every application uses the same DLL search order.
- Checking only the DLL file and not its parent directory.
- Ignoring whether the process runs as SYSTEM or another privileged account.
- Forgetting that a service may not reload the DLL until restart or another trigger.
- Confusing service binary replacement with DLL hijacking.

## References

- [Microsoft: Dynamic-link library search order](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)
- [Microsoft: LoadLibrary](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryw)
