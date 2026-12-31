# Windows DLL Hijacking

## What this technique means

A Windows application can load DLL files to use code stored in separate libraries. When an application requests a DLL by name, Windows may search a set of directories to find it.

DLL hijacking may be possible when:

- A privileged application requests a DLL by name.
- The application searches a directory the current user can write to.
- The real DLL is not found before that directory.
- The application loads a DLL from the user-writable location.

Search order depends on the application, Windows configuration and API used. Do not assume one fixed search order for every process.

## Conditions to check

- Identify the exact process and its run-as account.
- Identify the DLL name requested by the process.
- Confirm the actual search locations.
- Confirm that a searched directory is writable by the current user.
- Confirm that the process loads the DLL from that location.
- Check the required architecture, exports and dependencies.

## 1. Identify candidate processes

**PowerShell**
~~~powershell
# List running processes and executable paths.
Get-Process | Select-Object Id, ProcessName, Path

# List services and their run-as accounts and executable paths.
Get-CimInstance Win32_Service |
    Select-Object Name, StartName, State, PathName
~~~

**CMD.exe**
~~~cmd
REM List running processes and process IDs.
tasklist /v

REM List service executable paths and run-as accounts.
wmic service get Name,StartName,State,PathName
~~~

WMIC may be missing on newer Windows versions. Use PowerShell CIM if it is unavailable. tasklist /v may not show the full executable path for every process.

## 2. Inspect the application directory

First identify the application's real installation directory. Then list its DLL files and inspect likely search directories.

**PowerShell**
~~~powershell
# List DLL files under the application directory.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -Filter '*.dll' -File -Recurse -Force -ErrorAction SilentlyContinue |
    Select-Object FullName, Length, LastWriteTime

# Read permissions on a possible search directory.
Get-Acl -LiteralPath '__SEARCH_DIRECTORY__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM List DLL files under the application directory.
dir /a /s /b "__APP_DIRECTORY__\*.dll"

REM Read permissions on a possible search directory.
icacls "__SEARCH_DIRECTORY__"
~~~

A DLL being absent from the application directory does not prove that Windows will load a DLL from another directory. Confirm the real search behaviour.

## 3. Confirm DLL search behaviour

Use Microsoft Sysinternals Process Monitor in an authorised lab.

Suggested checks:

1. Filter on the target process name.
2. Filter paths ending in .dll.
3. Review file-system requests and image-load events.
4. Identify DLL requests that fail in earlier locations.
5. Confirm whether the process later loads the same DLL from a user-writable directory.

A missing-DLL event is only a lead. The useful evidence is a successful load from a path the current user can influence.

Process Monitor is an external tool. There is no built-in CMD or PowerShell command that provides the same live record of failed DLL search attempts.

## 4. Check directory permissions

**PowerShell**
~~~powershell
# Check the directory confirmed by Process Monitor.
Get-Acl -LiteralPath '__SEARCH_DIRECTORY__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Check the directory confirmed by Process Monitor.
icacls "__SEARCH_DIRECTORY__"
~~~

For an effective-access check, use Microsoft Sysinternals AccessChk:

~~~cmd
REM Check whether the current account has write access to the directory.
REM Replace __CURRENT_ACCOUNT__ with the account shown by whoami.
accesschk.exe -uwd "__CURRENT_ACCOUNT__" "__SEARCH_DIRECTORY__"
~~~

AccessChk is a separate utility, not a Windows built-in. Check group membership and deny entries when interpreting permissions.

## 5. Validate the process and DLL

Before lab testing, confirm:

- The process runs as SYSTEM, Administrator or another identity more privileged than the current user.
- The DLL is requested by the process.
- The exact user-writable directory is part of the search path.
- The process loads the DLL from that directory.
- The DLL architecture matches the process architecture.
- Required exports and dependencies are understood.
- The process can be restarted or the relevant feature can be triggered.

A process running as the current user does not provide a local privilege increase through this method.

## 6. Service DLL hijacking versus application DLL hijacking

- **Service DLL hijacking:** the vulnerable DLL load happens inside a privileged Windows service. See [Service DLL Hijacking](../01-Service/Service-DLL-Hijacking.md).
- **Application DLL hijacking:** the vulnerable DLL load happens inside another privileged application or process.

Both require proof that the privileged process loads the user-influenced DLL.

## 7. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-Process | Lists current processes. |
| Get-CimInstance Win32_Service | Lists service properties. |
| tasklist /v | Lists processes with verbose details. |
| Get-ChildItem -Filter '*.dll' -Recurse | Finds DLL files below the selected directory. |
| dir /a /s /b | Recursively lists files, including hidden items, in bare format. |
| Get-Acl | Reads the security descriptor of a directory. |
| icacls | Displays file and directory ACLs. |
| accesschk.exe -uwd | Checks effective write access to a directory. |
| __APP_DIRECTORY__ | Replace with the application's installation directory. |
| __SEARCH_DIRECTORY__ | Replace with a directory confirmed to be in the process's DLL search path. |
| __CURRENT_ACCOUNT__ | Replace with the account shown by whoami. |

## 8. Common mistakes

- Treating any missing DLL as exploitable.
- Assuming every application uses the same DLL search order.
- Checking a directory that the process never searches.
- Ignoring the process run-as identity.
- Forgetting that the DLL may only load during startup or a specific feature.
- Assuming a DLL found in the application directory is necessarily the DLL that Windows loads.
- Ignoring architecture, required exports or dependencies.

## References

- [Microsoft: Dynamic-link library search order](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)
- [Microsoft: LoadLibrary](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryw)
- [Microsoft Sysinternals: Process Monitor](https://learn.microsoft.com/en-us/sysinternals/downloads/procmon)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
