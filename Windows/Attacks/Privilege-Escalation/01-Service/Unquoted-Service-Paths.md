# Windows Unquoted Service Paths

## What this technique means

A service stores its executable command line in the ImagePath configuration. If the executable path contains spaces and is not enclosed in quotes, Windows may interpret the command line in an unexpected way while finding the executable.

Example of a risky-looking path:

~~~text
C:\Program Files\Vendor App\Agent Service\agent.exe -service
~~~

The intended executable is C:\Program Files\Vendor App\Agent Service\agent.exe. Without quotes around the executable path, spaces can create earlier candidate paths during executable resolution.

This is **not automatically exploitable**. A candidate location must be valid, writable by the current user, and used by a service that runs with higher privileges.

## Conditions to check

- The service executable path contains spaces.
- The executable path is not correctly quoted.
- Windows can resolve an earlier candidate executable path.
- The current user can create or modify the candidate executable.
- The service runs under a more privileged account.
- The service can be started again by the user or another reliable trigger.

## 1. Enumerate service paths

**PowerShell**
~~~powershell
# List service names, run-as accounts and executable command lines.
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, StartName, State, StartMode, PathName
~~~

**CMD.exe**
~~~cmd
REM Show one service's executable command line and run-as account.
sc.exe qc __SERVICE_NAME__

REM Older alternative: list paths and accounts for all services if WMIC is available.
wmic service get Name,StartName,State,PathName
~~~

WMIC may not be installed on newer Windows versions. PowerShell CIM is the preferred enumeration method.

## 2. Identify the unquoted executable path

Inspect the PathName value. Separate the executable from its arguments.

Example:

~~~text
C:\Program Files\Vendor App\Agent Service\agent.exe -service
~~~

Here, -service is an argument. The intended executable path is the part ending in agent.exe.

A correctly quoted form would look like:

~~~text
"C:\Program Files\Vendor App\Agent Service\agent.exe" -service
~~~

Do not call a path vulnerable just because it contains spaces. It must be unquoted in the stored command line.

## 3. Understand candidate paths

For an unquoted command line with spaces, Windows executable resolution can check candidate executable names at spaces before reaching the intended full path.

For the example above, candidates may include paths such as:

~~~text
C:\Program.exe
C:\Program Files\Vendor.exe
C:\Program Files\Vendor App\Agent.exe
C:\Program Files\Vendor App\Agent Service\agent.exe
~~~

The exact candidates depend on the command line and Windows executable-resolution behaviour. Confirm which candidate is actually checked and whether it can be used. Do not assume every example candidate is valid on every target.

## 4. Check permissions on candidate directories

**PowerShell**
~~~powershell
# Check each candidate directory identified from the real service path.
Get-Acl -LiteralPath 'C:\' | Format-List
Get-Acl -LiteralPath 'C:\Program Files' | Format-List
Get-Acl -LiteralPath 'C:\Program Files\Vendor App' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Check each candidate directory identified from the real service path.
icacls "C:\"
icacls "C:\Program Files"
icacls "C:\Program Files\Vendor App"
~~~

Only check the candidate locations that follow from the actual path. A writable directory is not enough by itself. Confirm that a candidate executable there would be selected by the service's command line.

## 5. Check service identity and trigger

**PowerShell**
~~~powershell
# Read the service run-as account and start mode.
Get-CimInstance Win32_Service -Filter "Name='__SERVICE_NAME__'" |
    Select-Object Name, StartName, State, StartMode, PathName
~~~

**CMD.exe**
~~~cmd
REM Read the service run-as account and binary path.
sc.exe qc __SERVICE_NAME__

REM Check the current service state.
sc.exe query __SERVICE_NAME__
~~~

Confirm that the service runs with higher privileges and can be started again. A standard user may have permission to create a candidate file but no way to trigger the service.

## 6. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_Service | Reads service configuration through CIM. |
| PathName | Stores the service executable command line, including arguments. |
| StartName | Account used by the service. |
| StartMode | Service start setting. |
| sc.exe qc | Displays configuration for one service. |
| sc.exe query | Displays the service state. |
| Get-Acl | Reads a file or directory's permissions. |
| icacls | Displays file and directory permissions. |
| __SERVICE_NAME__ | Replace with the service's internal name. |

## 7. Common mistakes

- Treating any path with spaces as vulnerable.
- Forgetting to check whether the executable portion is quoted.
- Checking the full command line as though it were a file path.
- Checking the wrong candidate directory.
- Ignoring the service's run-as account.
- Assuming a writable directory guarantees the candidate will be executed.
- Ignoring whether the service can be triggered again.

## 8. Related guides

- [Service misconfiguration](./Service-Misconfiguration.md)
- [Service DACL abuse](./Service-DACL-Abuse.md)
- [Service DLL hijacking](./Service-DLL-Hijacking.md)

## References

- [Microsoft: CreateProcess](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw)
- [Microsoft: Win32_Service](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service)
- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
