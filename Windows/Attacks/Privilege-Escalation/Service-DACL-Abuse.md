# Windows Service DACL Abuse

## Objective
Find a service whose security descriptor grants the current user rights such as SERVICE_CHANGE_CONFIG, SERVICE_START or SERVICE_STOP, then determine whether those rights can be combined into a privilege-escalation path.

## Minimal theory
The service DACL controls who can query, start, stop or change a service. SERVICE_CHANGE_CONFIG is particularly sensitive when the service runs as a privileged account, but it is not sufficient by itself if the service cannot be restarted or the change cannot be made safely.

## Enumeration

**PowerShell**
```powershell
# Inspect service configuration and run-as identity.
Get-CimInstance Win32_Service -Filter "Name='__SERVICE_NAME__'" | Format-List Name,StartName,State,PathName
# Inspect service security descriptor with sc.exe.
sc.exe sdshow __SERVICE_NAME__
```

**CMD.exe**
```cmd
REM Query service configuration.
sc.exe qc __SERVICE_NAME__
REM Display the service security descriptor.
sc.exe sdshow __SERVICE_NAME__
REM Query service status.
sc.exe query __SERVICE_NAME__
```

For deeper ACL analysis, use an approved service-permission auditing tool such as AccessChk:
```cmd
REM Check effective service permissions for the current user.
accesschk.exe -uwcqv "%USERNAME%" __SERVICE_NAME__
```

## Command breakdown
- `sc.exe sdshow`: displays the service security descriptor in SDDL form.
- `sc.exe qc`: displays service configuration.
- `sc.exe query`: displays service state.
- `accesschk -uwcqv`: checks writable service objects and verbose permissions for the supplied account.
- `__SERVICE_NAME__`: exact service name, not its display name.

## Execution
Do not change a service until you have mapped the SDDL/AccessChk rights to the current principal and confirmed the service's run-as identity. In a lab, demonstrate only the specific permitted operation and restore the original configuration. Avoid changing production service binaries or command lines.

## Verification
Record the exact ACE/right, service account, current state and whether start/stop/change-config rights are effective. Re-query the descriptor after any lab change.

## Troubleshooting
- **AccessChk not found**: use the approved Sysinternals binary or inspect SDDL manually.
- **SDDL unclear**: decode the ACE and SID; do not infer rights from a partial string.
- **Change succeeds but no escalation**: service may run as a low-privileged account or may not be restartable.

## OSCP notes
Know the difference between file ACL abuse and service-object DACL abuse. The service's executable ACL and service object's DACL are separate permission layers.

## References
- https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights
- https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk
