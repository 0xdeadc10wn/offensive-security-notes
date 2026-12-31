# Windows DLL Hijacking

## Objective

Identify a Windows application or process that may load a DLL from a location the current user can influence, then determine whether the process runs with higher privileges.

## Minimal theory

Applications load DLLs using Windows loader behaviour. When an application requests a DLL by name rather than an explicit safe path, Windows may search one or more directories. A weakly protected directory in the actual search path can create a DLL hijacking opportunity.

Search order depends on the application, Windows version, safe DLL search settings, APIs used and process configuration. Do not assume one fixed search order for every application.

## 1. Identify candidate applications and processes

**PowerShell**

~~~powershell
# List running processes and executable paths.
Get-Process | Select-Object Id, ProcessName, Path
# List services and their executable paths and run-as accounts.
Get-CimInstance Win32_Service | Select-Object Name, StartName, State, PathName
~~~

**CMD.exe**

~~~cmd
REM List running processes and process IDs.
tasklist /v
REM List services and their executable paths.
wmic service get Name,StartName,State,PathName
~~~

WMIC is deprecated and may not be installed. PowerShell CIM is the preferred alternative.

## 2. Inspect the application directory

**PowerShell**

~~~powershell
# List DLL files below the application directory.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -Filter '*.dll' -File -Recurse -Force -ErrorAction SilentlyContinue |
    Select-Object FullName, Length, LastWriteTime
# Check the permissions on a candidate search directory.
Get-Acl -LiteralPath '__SEARCH_DIRECTORY__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM List DLL files below the application directory.
dir /a /s /b "__APP_DIRECTORY__\*.dll"
REM Check permissions on a candidate search directory.
icacls "__SEARCH_DIRECTORY__"
~~~

## 3. Confirm actual DLL search behaviour

Use a trusted process-monitoring tool in an authorised lab to observe DLL load attempts and the paths searched by the target process.

Look for evidence such as:
- A process requests a DLL by name.
- A searched path does not contain the legitimate DLL.
- The process searches a directory writable by the current user.
- The process runs as SYSTEM or another privileged account.
- The DLL is loaded again during a trigger the tester can reproduce.

A missing DLL event is only a lead. Confirm the full path and process behaviour.

## 4. Service DLL hijacking versus application DLL hijacking

- **Service DLL hijacking:** The vulnerable loader behaviour occurs in a privileged Windows service. See [Service DLL Hijacking](../01-Service/Service-DLL-Hijacking.md).
- **Application DLL hijacking:** The vulnerable loader behaviour occurs in another privileged application or process.

Both require proof that the process loads the user-influenced DLL path under a higher-privileged identity.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-Process | Lists current processes. |
| Get-CimInstance Win32_Service | Lists service properties. |
| tasklist /v | Lists processes with verbose details. |
| Get-ChildItem -Filter '*.dll' -Recurse | Finds DLL files below the selected directory. |
| dir /a /s /b | Recursively lists files, including hidden items, in bare format. |
| Get-Acl | Reads the security descriptor of a directory. |
| icacls | Displays file and directory ACLs. |
| __APP_DIRECTORY__ | Replace with the application's installation directory. |
| __SEARCH_DIRECTORY__ | Replace with a directory confirmed to be in the process's DLL search path. |

## 6. Common mistakes

- Treating any missing DLL as exploitable.
- Assuming every application uses the same DLL search order.
- Checking a directory that the process never searches.
- Ignoring the process run-as identity.
- Forgetting that the DLL may only be loaded at startup or on a specific feature.
- Assuming a DLL found in the application's directory is necessarily the DLL that will be loaded.

## References

- [Microsoft: Dynamic-link library search order](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)
- [Microsoft: LoadLibrary](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryw)
