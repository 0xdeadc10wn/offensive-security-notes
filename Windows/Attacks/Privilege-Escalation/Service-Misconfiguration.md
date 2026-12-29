# Windows Service Misconfiguration

## Objective
Identify a Windows service whose executable path, binary permissions or configuration can be modified by the current user and determine whether that creates a privilege-escalation path.

## Minimal theory
A service may run as SYSTEM or another privileged account. If a low-privileged user can replace its executable or alter a writable service configuration, starting/restarting the service may execute attacker-controlled code in the service account's context.

## Enumeration

**PowerShell**
```powershell
# List services and their executable paths.
Get-CimInstance Win32_Service | Select-Object Name,StartName,State,PathName
# Inspect one service configuration.
sc.exe qc __SERVICE_NAME__
# Inspect the binary file's ACL.
Get-Acl '__FILE_PATH__' | Format-List
```

**CMD.exe**
```cmd
REM List service configuration.
sc.exe query state= all
REM Inspect the selected service configuration.
sc.exe qc __SERVICE_NAME__
REM Inspect file permissions on the service binary.
icacls "__FILE_PATH__"
```

## Execution decision
Only proceed when evidence confirms that the service binary or configuration is writable by the current user and the service runs with a more privileged identity. Identify service dependencies and operational impact before restarting anything. In a lab, use a harmless proof appropriate to the exercise and restore the original binary/configuration.

## Command breakdown
- `Get-CimInstance Win32_Service`: enumerates service properties.
- `StartName`: account used to run the service.
- `PathName`: configured executable and arguments.
- `sc.exe qc`: queries service configuration.
- `icacls`: displays or modifies file ACLs.
- `Get-Acl`: reads the file security descriptor.
- `__SERVICE_NAME__` / `__FILE_PATH__`: replace with discovered values.

## Verification
Confirm the service's run-as account, binary path, effective write permission and whether the service can be restarted. A writable directory in the path may be as important as a writable executable.

## Troubleshooting
- **Access denied**: the service or file ACL does not grant the needed right.
- **Service cannot start**: check dependencies, binary architecture and service arguments.
- **Unquoted path**: inspect path parsing only when a writable directory exists in a vulnerable path segment.
- **No restart rights**: a writable binary alone may not be immediately exploitable.

## OSCP notes
Prioritise service enumeration, binary ACLs, unquoted service paths and modifiable service configuration. Never assume every service running as SYSTEM is exploitable.

## References
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-query
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls
