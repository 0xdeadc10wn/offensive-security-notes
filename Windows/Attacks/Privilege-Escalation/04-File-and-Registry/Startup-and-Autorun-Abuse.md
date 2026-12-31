# Windows Startup and Autorun Abuse

## What this technique means

Windows can automatically run programs or scripts when a user logs on or when the system starts. These entries are called startup or autorun entries.

A privilege-escalation path may exist when a privileged account processes an entry and the current user can change the entry or the file it starts.

**The execution account is important.** A current-user Run key normally runs when that user logs on. It does not automatically run as SYSTEM. The all-users Startup folder also does not automatically mean SYSTEM execution.

## Conditions to check

- Identify which account processes the startup entry.
- Confirm that the current user can change the entry or its target.
- Confirm that the privileged account will log on or the system will start.
- Follow shortcuts and scripts to the real executable or file.
- Confirm that the changed file is actually executed.

## 1. Enumerate startup commands

**PowerShell**
~~~powershell
# List startup commands and their configured locations and users.
Get-CimInstance Win32_StartupCommand |
    Select-Object Name, Command, Location, User
~~~

**CMD.exe**
~~~cmd
REM Older alternative: list startup commands if WMIC is installed.
wmic startup get Name,Command,Location,User
~~~

WMIC may be unavailable on newer Windows versions. The PowerShell CIM query is the preferred method.

## 2. Inspect Run and RunOnce registry keys

**PowerShell**
~~~powershell
# Read machine-wide Run and RunOnce entries.
Get-ItemProperty -Path 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty -Path 'HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnce' -ErrorAction SilentlyContinue

# Read current-user Run and RunOnce entries.
Get-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce' -ErrorAction SilentlyContinue
~~~

**CMD.exe**
~~~cmd
REM Read machine-wide Run and RunOnce entries.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce"

REM Read current-user Run and RunOnce entries.
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce"
~~~

## 3. Inspect Startup folders

**PowerShell**
~~~powershell
# List the current user's Startup folder.
Get-ChildItem -LiteralPath "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup" -Force -ErrorAction SilentlyContinue

# List the all-users Startup folder.
Get-ChildItem -LiteralPath "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\Startup" -Force -ErrorAction SilentlyContinue
~~~

**CMD.exe**
~~~cmd
REM List the current user's Startup folder.
dir /a "%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup"

REM List the all-users Startup folder.
dir /a "%ProgramData%\Microsoft\Windows\Start Menu\Programs\Startup"
~~~

## 4. Check the entry and its target

For each entry:

1. Record the registry value or shortcut name.
2. Read the full command line.
3. Identify the executable, script and arguments.
4. If it is a shortcut, inspect its target and arguments.
5. Check the target file and parent directory permissions.
6. Check which account triggers the startup entry.

**PowerShell**
~~~powershell
# Check permissions on the target file.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List

# Check permissions on the directory containing the target.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Check permissions on the target file.
icacls "__FILE_PATH__"

REM Check permissions on the directory containing the target.
icacls "__DIRECTORY_PATH__"
~~~

For registry permissions, see [Registry Abuse](./Registry-Abuse.md). For task-based or service-based execution, use their separate guides.

## 5. What to confirm

| Question | Why it matters |
|---|---|
| Is the entry under HKLM or HKCU? | Shows whether it is machine-wide or current-user configuration. |
| Which user processes it? | Determines the execution identity. |
| Is the target file writable? | The current user may be able to change what runs. |
| Is the parent directory writable? | The user may be able to replace or create files. |
| Does the path point to another script or program? | The first target may launch another file that also needs inspection. |
| Will the privileged account log on or the system restart? | The entry needs a trigger. |

## 6. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_StartupCommand | Lists startup commands known to Windows. |
| Get-ItemProperty | Reads registry values. |
| HKLM | HKEY_LOCAL_MACHINE, machine-wide registry hive. |
| HKCU | HKEY_CURRENT_USER, current-user registry hive. |
| Run | Registry location commonly used for logon startup programs. |
| RunOnce | Registry location commonly used for one-time logon execution. |
| Get-ChildItem -Force | Lists directory contents, including hidden entries. |
| $env:APPDATA | Current user's roaming AppData path in PowerShell. |
| $env:ProgramData | Shared application-data path in PowerShell. |
| reg query | Reads registry keys and values from CMD. |
| dir /a | Lists hidden and system entries as well as normal files. |
| %APPDATA% | CMD environment variable for current user's roaming AppData. |
| %ProgramData% | CMD environment variable for shared application data. |
| Get-Acl / icacls | Read file and directory permissions. |
| __FILE_PATH__ | Replace with the full path to the startup target. |
| __DIRECTORY_PATH__ | Replace with the target's parent directory. |

## 7. Common mistakes

- Assuming a current-user Run key executes as SYSTEM.
- Assuming the all-users Startup folder is automatically privileged.
- Ignoring the account that logs on and triggers the entry.
- Checking a shortcut but not its actual target.
- Forgetting to inspect parent directory permissions.
- Confusing a startup entry with a scheduled task or service.
- Assuming a registry value can be changed just because it can be read.

## Related guides

- [Registry abuse](./Registry-Abuse.md)
- [Writable directories](./Writable-Directories.md)
- [Scheduled task abuse](../02-Scheduled-Tasks/Scheduled-Task-Abuse.md)
- [Service misconfiguration](../01-Service/Service-Misconfiguration.md)

## References

- [Microsoft: Run and RunOnce Registry Keys](https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys)
- [Microsoft: Get-ItemProperty](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-itemproperty)
- [Microsoft: reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)
- [Microsoft: Win32_StartupCommand](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-startupcommand)
