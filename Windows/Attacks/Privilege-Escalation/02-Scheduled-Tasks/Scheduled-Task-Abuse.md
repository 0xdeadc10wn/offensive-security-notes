# Windows Scheduled Task Abuse

## Objective

Find a scheduled task that runs with higher privileges and determine whether the current user can modify the task definition, action file or a relevant parent directory.

## Minimal theory

A scheduled task may run as SYSTEM or another privileged account. A weakly protected script, executable, working directory or task definition may allow a lower-privileged user to influence what runs.

A task running as SYSTEM is not automatically exploitable. You must verify the principal, action, trigger, access permissions and execution conditions.

## 1. Enumerate scheduled tasks

**PowerShell**

~~~powershell
# List task names, paths, states and run-as principals.
Get-ScheduledTask |
    Select-Object TaskName, TaskPath, State, Principal
~~~

**CMD.exe**

~~~cmd
REM List scheduled tasks in detailed list format.
schtasks /query /fo LIST /v
~~~

## 2. Inspect a candidate task

**PowerShell**

~~~powershell
# Replace task name and path with the values discovered during enumeration.
$task = Get-ScheduledTask -TaskName '__TASK_NAME__' -TaskPath '__TASK_PATH__'
# Display the task's run-as principal.
$task.Principal | Format-List *
# Display the executable, arguments and working directory.
$task.Actions | Format-List *
# Display the task triggers.
$task.Triggers | Format-List *
# Export the task XML for read-only inspection.
Export-ScheduledTask -TaskName '__TASK_NAME__' -TaskPath '__TASK_PATH__'
~~~

**CMD.exe**

~~~cmd
REM Query one task in detailed list format.
schtasks /query /tn "__FULL_TASK_PATH__" /fo LIST /v
REM Query the task definition in XML format.
schtasks /query /tn "__FULL_TASK_PATH__" /xml
~~~

For __FULL_TASK_PATH__, use the full path exactly as Task Scheduler displays it, for example \Folder\TaskName or \TaskName. Do not add an extra leading backslash. PowerShell's Export-ScheduledTask is the alternative when the ScheduledTasks module is available.

## 3. Check action-file permissions

**PowerShell**

~~~powershell
# Check permissions on the executable or script used by the task.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List
# Check permissions on its parent directory.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM Check permissions on the executable or script used by the task.
icacls "__FILE_PATH__"
REM Check permissions on its parent directory.
icacls "__DIRECTORY_PATH__"
~~~

## 4. Validate the path

A task is interesting when:

- Its principal is a privileged account.
- The task action or a file it relies on is writable by the current user.
- The user can modify the task definition or influence its execution.
- The relevant trigger can occur or the task can be run by the current user.
- The task's conditions do not prevent execution.

Inspect the executable, script, arguments, working directory, trigger and every parent directory's ACL.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-ScheduledTask | Lists scheduled tasks. |
| Principal | Task's configured run-as identity and logon settings. |
| Actions | Executables, scripts and arguments launched by the task. |
| Triggers | Events or times that cause the task to run. |
| Export-ScheduledTask | Exports task definition as XML. |
| schtasks /query | Queries task information. |
| /fo LIST | Requests list-style output. |
| /v | Requests verbose details. |
| /tn | Selects a task by its full task path. |
| /xml | Displays the task definition as XML. |
| icacls | Displays file and directory permissions. |
| __TASK_NAME__ | Replace with the discovered task name. |
| __TASK_PATH__ | Replace with the task folder path, for example \Folder\. |
| __FULL_TASK_PATH__ | Replace with the full task path, for example \Folder\TaskName. |
| __FILE_PATH__ | Replace with the task's executable or script path. |
| __DIRECTORY_PATH__ | Replace with the parent directory path. |

## 6. Troubleshooting

- **Task not found:** Check the task folder path and use the full path exactly as displayed.
- **Access denied:** Read permission and modify permission are different. A user may be able to list a task but not alter it.
- **Task never runs:** Inspect triggers, conditions, last/next run time, disabled state and account logon requirements.
- **Script is writable but no escalation:** The task may not execute again or may run as an unprivileged account.
- **PowerShell cmdlet unavailable:** Use schtasks from CMD or invoke schtasks.exe from PowerShell.

## 7. Verification

After a lab test, verify the current identity with whoami and inspect groups/privileges. Record the task principal and the exact writable object that enabled the escalation.

## References

- [Microsoft: schtasks](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
- [Microsoft: ScheduledTasks PowerShell module](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/)
- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
