# Scheduled Task Abuse

## Objective
Identify scheduled tasks that run with elevated privileges and determine whether a task's action, script or working directory is writable by the current user.

## Minimal theory
A scheduled task may execute as SYSTEM or another privileged account. A weakly protected script/binary or modifiable task definition can allow a lower-privileged user to influence what runs at the next trigger.

## Enumeration

**PowerShell**
```powershell
# List scheduled tasks with their run-as principal and state.
Get-ScheduledTask | Select-Object TaskName,TaskPath,State,Principal
# Inspect task actions and triggers.
(Get-ScheduledTask -TaskName '__TASK_NAME__' -TaskPath '__TASK_PATH__').Actions
# Inspect the action target's file permissions.
Get-Acl '__FILE_PATH__' | Format-List
```

**CMD.exe**
```cmd
REM List scheduled tasks verbosely.
schtasks /query /fo LIST /v
REM Query one task in detail.
schtasks /query /tn "\__TASK_PATH__\__TASK_NAME__" /fo LIST /v
REM Inspect permissions on the task's script or executable.
icacls "__FILE_PATH__"
```

## Additional enumeration
```powershell
# Export a task definition for inspection.
Export-ScheduledTask -TaskName '__TASK_NAME__' -TaskPath '__TASK_PATH__'
```

## Command breakdown
- `Get-ScheduledTask`: enumerates scheduled tasks.
- `Principal`: run-as identity and logon configuration.
- `Actions`: executable/script and arguments.
- `schtasks /query`: queries scheduled task definitions.
- `/fo LIST`: list-style output.
- `/v`: verbose task details.
- `icacls`: inspects file/directory permissions.
- `Export-ScheduledTask`: exports task XML.
- Replace task name, path and file path with discovered values.

## Execution decision
A task is interesting only when the run-as account is privileged and the current user can modify the action target, task definition or relevant parent directory, or can trigger the task under conditions that matter. Do not create or alter tasks on a real host without explicit authorisation.

## Verification
Confirm task principal, action, trigger, last/next run and file ACL. Check whether the current user can modify the exact action file or task object.

## Troubleshooting
- **Task not found**: include the correct task path.
- **Access denied**: task visibility and modification rights differ.
- **Task never runs**: inspect triggers, conditions, battery/network settings and disabled state.
- **Script writable but task not triggered**: determine the next scheduled trigger or permitted manual run rights.

## OSCP notes
Look for privileged scheduled tasks that call scripts in user-writable locations. Check both the script and every parent directory's ACL.

## References
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks
- https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/
