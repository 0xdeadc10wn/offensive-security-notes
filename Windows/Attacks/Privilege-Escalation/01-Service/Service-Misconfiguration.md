# Windows Service Misconfiguration

## Objective

Find a Windows service whose executable, configuration or relevant parent directory can be modified by the current user, then determine whether the service runs with higher privileges.

## Minimal theory

A service may run as LocalSystem, a built-in service account or a dedicated user. A weak file permission can allow a lower-privileged user to influence a file that the service executes. The service account, writable object and ability to trigger execution must all be confirmed.

A service running as SYSTEM is a lead, not proof of vulnerability.

## 1. Enumerate services

**PowerShell**

~~~powershell
# List services with their state, run-as account and executable path.
Get-CimInstance Win32_Service | Select-Object Name, DisplayName, State, StartName, PathName
~~~

**CMD.exe**

~~~cmd
REM List service name, display name, state, run-as account and executable path.
wmic service get Name,DisplayName,State,StartName,PathName
REM List service states; use the exact service name for the next query.
sc.exe query state= all
~~~

WMIC is deprecated and may be absent on newer Windows versions. Use the PowerShell CIM command when WMIC is unavailable.

## 2. Inspect one service

**PowerShell**

~~~powershell
# Replace the service name with the exact Name value found during enumeration.
Get-CimInstance Win32_Service -Filter "Name='__SERVICE_NAME__'" |
    Format-List Name, DisplayName, State, StartName, PathName, StartMode
~~~

**CMD.exe**

~~~cmd
REM Replace the service name with the exact service name found during enumeration.
sc.exe qc __SERVICE_NAME__
REM Show the current state of the selected service.
sc.exe query __SERVICE_NAME__
~~~

## 3. Check the executable and parent-directory permissions

**PowerShell**

~~~powershell
# Replace the path with the executable path discovered in the service configuration.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List
# Check permissions on the directory containing the executable.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM Display the ACL on the service executable.
icacls "__FILE_PATH__"
REM Display the ACL on the executable's parent directory.
icacls "__DIRECTORY_PATH__"
~~~

If the path contains arguments, separate the executable path from its arguments before checking its ACL. Inspect every relevant parent directory, not only the file.

## 4. Interpret the evidence

Look for permissions that let the current user or one of their groups modify the service executable or the directory containing it. Examples include Modify, Write, or Full Control.

Do not treat Read, Read & Execute or List Folder Contents as permission to replace a file. Also check whether inherited permissions, deny entries or group membership change effective access.

Confirm all of the following:

- The service runs as a more privileged account.
- The current user can modify the exact executable or a relevant parent directory.
- The service can be restarted or will otherwise execute the modified file.
- The service binary and dependencies are understood.
- The change is safe and authorised in the lab.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_Service | Queries Windows service properties through CIM. |
| Select-Object | Displays only the selected properties. |
| Name | Service's internal name; use this with sc.exe. |
| StartName | Account used by the service. |
| PathName | Configured executable path and arguments. |
| sc.exe qc | Shows service configuration. |
| sc.exe query | Shows service state. |
| icacls | Displays or changes file and directory ACLs. |
| Get-Acl | Reads the security descriptor for a file or directory. |
| __SERVICE_NAME__ | Replace with the internal service name, not the display name. |
| __FILE_PATH__ | Replace with the full path to the service executable. |
| __DIRECTORY_PATH__ | Replace with the executable's parent directory. |

## 6. Common failure cases

- **Access denied:** The current account may not have the required file or directory permission.
- **Service is SYSTEM but no escalation:** The current user may not control any file or setting that the service uses.
- **File is writable but service cannot restart:** A trigger or restart permission may be missing.
- **Service fails after a change:** Dependencies, arguments, architecture or service-specific requirements may be wrong. Restore the original state in the lab.
- **Path contains spaces:** Check [Unquoted Service Paths](./Unquoted-Service-Paths.md) separately. Spaces alone do not prove a weakness.

## 7. Verification

After a lab escalation, verify the actual identity:

**PowerShell**

~~~powershell
# Display the identity of the current process.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
# Display token groups and privileges.
whoami.exe /all
~~~

**CMD.exe**

~~~cmd
REM Display the identity of the current process.
whoami
REM Display token groups and privileges.
whoami /all
~~~

## References

- [Microsoft: Win32_Service class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service)
- [Microsoft: sc.exe qc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-qc)
- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
