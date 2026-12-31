# Windows Scheduled Task Abuse

## What this technique means

A scheduled task runs an action at a set time or after a chosen event. The task has a **principal**, which is the account used to run the action.

A task may provide a privilege-escalation path when it runs as SYSTEM or another privileged account and the current user can change something it uses. This could be the task definition, executable, script, arguments or working directory.

A task running as SYSTEM is not automatically vulnerable.

## Conditions to check

- The task runs as a more privileged account.
- The current user can modify the task definition or a file/directory used by its action.
- The task will run again, or the current user is allowed to trigger it.
- The action actually executes the user-controlled file or setting.

## 1. Enumerate scheduled tasks

**PowerShell**
~~~powershell
# List task names, folder paths and states.
Get-ScheduledTask |
    Select-Object TaskName, TaskPath, State

# List task principals. Inspect candidates in the next step for full details.
Get-ScheduledTask |
    Select-Object TaskName, TaskPath, @{Name='RunAs';Expression={$_.Principal.UserId}}
~~~

**CMD.exe**
~~~cmd
REM List all scheduled tasks with detailed information.
schtasks /query /fo LIST /v
~~~

The CMD output can be large. Search it for task names, run-as accounts and actions that look unusual.

## 2. Inspect one task

**PowerShell**
~~~powershell
# Replace both placeholders with the task name and folder path.
$task = Get-ScheduledTask -TaskName '__TASK_NAME__' -TaskPath '__TASK_PATH__'

# Show the account and logon settings used by the task.
$task.Principal | Format-List *

# Show the program, arguments and working directory.
$task.Actions | Format-List *

# Show when the task can run.
$task.Triggers | Format-List *

# Export the task definition as XML for read-only inspection.
Export-ScheduledTask -TaskName '__TASK_NAME__' -TaskPath '__TASK_PATH__'
~~~

**CMD.exe**
~~~cmd
REM Query one task in detailed list format.
schtasks /query /tn "__FULL_TASK_PATH__" /fo LIST /v

REM Display the task definition as XML.
schtasks /query /tn "__FULL_TASK_PATH__" /xml
~~~

Use the full task path exactly as Task Scheduler displays it, for example \Folder\TaskName or \TaskName. The PowerShell TaskPath value normally includes the trailing backslash, such as \Folder\.

## 3. Check the action file and its directory

First identify the executable or script in the task action. Then inspect that file and its parent directory.

**PowerShell**
~~~powershell
# Check permissions on the executable or script used by the task.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List

# Check permissions on the parent directory.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Check permissions on the task executable or script.
icacls "__FILE_PATH__"

REM Check permissions on its parent directory.
icacls "__DIRECTORY_PATH__"
~~~

If you need to inspect the saved task file itself, the common location is C:\Windows\System32\Tasks. The file path follows the task folder structure. Check its ACL, but do not assume that being able to read or export a task means you can edit it.

## 4. Check whether you can trigger the task

Only use these commands when you are authorised to run the task in the lab.

**PowerShell**
~~~powershell
# Run the selected task if the current account is allowed to do so.
Start-ScheduledTask -TaskName '__TASK_NAME__' -TaskPath '__TASK_PATH__'
~~~

**CMD.exe**
~~~cmd
REM Run the selected task if the current account is allowed to do so.
schtasks /run /tn "__FULL_TASK_PATH__"
~~~

A permission error means the current account cannot use that trigger. The task may still run later through its normal trigger, but you must confirm that the trigger can occur.

## 5. What makes a task interesting?

Check all parts of the task:

| Task part | What to verify |
|---|---|
| Principal | Is it SYSTEM, Administrator or another privileged account? |
| Action | What executable or script is launched? |
| Arguments | Do the arguments point to another file or configuration? |
| Working directory | Can the current user create or change files there? |
| Trigger | When will the action execute again? |
| Conditions | Is the task waiting for idle time, network, power or another condition? |
| Permissions | Can the current user change the task or a file it uses? |

## 6. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-ScheduledTask | Lists registered scheduled tasks. |
| Principal | Shows the task's run-as account and logon settings. |
| Actions | Shows the executable, arguments and working directory. |
| Triggers | Shows the event or schedule that starts the task. |
| Export-ScheduledTask | Exports the task definition as XML. |
| schtasks /query | Queries task information. |
| /fo LIST | Requests list-style output. |
| /v | Requests verbose details. |
| /tn | Selects a task by its full task path. |
| /xml | Displays the task definition in XML format. |
| schtasks /run | Requests that the selected task run now. |
| Start-ScheduledTask | PowerShell cmdlet that requests a task run. |
| Get-Acl / icacls | Reads file and directory permissions. |
| __TASK_NAME__ | Replace with the task's name. |
| __TASK_PATH__ | Replace with the task folder path. |
| __FULL_TASK_PATH__ | Replace with the full task path, such as \Folder\TaskName. |
| __FILE_PATH__ | Replace with the task's executable or script path. |
| __DIRECTORY_PATH__ | Replace with the parent directory path. |

## 7. Common problems

- **Task not found:** Check the folder path and use the full task path.
- **Access denied:** Being able to list a task does not mean you can edit or run it.
- **Task never runs:** Check its triggers, conditions, disabled state and next run time.
- **Script is writable but no escalation occurs:** The task may not run again, may run under a different account or may not use that script.
- **PowerShell cmdlet unavailable:** Use schtasks.exe from CMD or call it from PowerShell.
- **Task action is a built-in command:** Follow the full command and arguments to identify the actual file or setting being used.

## 8. Verify the result

After a lab test, check the identity of the process created by the task.

**PowerShell**
~~~powershell
[Security.Principal.WindowsIdentity]::GetCurrent().Name
whoami.exe /all
~~~

**CMD.exe**
~~~cmd
whoami
whoami /all
~~~

Record the task principal, exact writable object, trigger and verified result.

## References

- [Microsoft: schtasks](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
- [Microsoft: ScheduledTasks PowerShell module](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/)
- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
