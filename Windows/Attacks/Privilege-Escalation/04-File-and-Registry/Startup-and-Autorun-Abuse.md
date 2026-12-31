# Windows Startup and Autorun Abuse

## Objective

Identify startup or autorun entries that execute programs or scripts with a privileged user's context, then determine whether the current user can modify the entry or its target.

## Minimal theory

Windows can launch programs during user logon or system startup through registry Run/RunOnce keys, Startup folders, scheduled tasks, services and other mechanisms.

The execution identity matters. A per-user Run key normally runs when that user logs on; it does not automatically execute as SYSTEM. The all-users Startup folder is also not automatically a SYSTEM execution path.

## 1. Inspect common Run and RunOnce keys

**PowerShell**

~~~powershell
# Read machine-wide Run and RunOnce values.
Get-ItemProperty -Path 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty -Path 'HKLM:\Software\Microsoft\Windows\CurrentVersion\RunOnce' -ErrorAction SilentlyContinue
# Read current-user Run and RunOnce values.
Get-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Run' -ErrorAction SilentlyContinue
Get-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\RunOnce' -ErrorAction SilentlyContinue
~~~

**CMD.exe**

~~~cmd
REM Read machine-wide Run values.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Run"
REM Read machine-wide RunOnce values.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce"
REM Read current-user Run values.
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Run"
REM Read current-user RunOnce values.
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce"
~~~

## 2. Inspect Startup folders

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

## 3. Inspect the target's permissions

For each startup entry, identify the executable, script or shortcut target. Then check permissions on the target and its parent directory.

**PowerShell**

~~~powershell
# Check permissions on a startup target.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM Check permissions on a startup target.
icacls "__FILE_PATH__"
~~~

## 4. What to confirm

- Which user or system context processes the autorun entry?
- Is the entry machine-wide or specific to one user's profile?
- Can the current user modify the registry value, shortcut, script or executable?
- Does a privileged account actually log on or does the system restart?
- Is the path quoted correctly?
- Does the entry point to another script or executable whose permissions must also be checked?

Use Task Scheduler and service enumeration for their respective mechanisms; they have separate guides.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-ItemProperty | Reads registry values. |
| HKLM | Machine-wide registry hive. |
| HKCU | Current user's registry hive. |
| Run | Registry location commonly used for logon startup applications. |
| RunOnce | Registry location commonly used for one-time logon execution. |
| Get-ChildItem -Force | Lists directory contents, including hidden items. |
| $env:APPDATA | Current user's roaming AppData path in PowerShell. |
| $env:ProgramData | Shared application-data path in PowerShell. |
| reg query | Reads registry values from CMD. |
| dir /a | Lists hidden and system entries as well as normal files. |
| %APPDATA% | CMD environment variable for current user's roaming AppData. |
| %ProgramData% | CMD environment variable for shared application data. |
| Get-Acl / icacls | Inspect file and directory permissions. |
| __FILE_PATH__ | Replace with the full path to the startup target. |

## 6. Common mistakes

- Assuming a current-user Run key executes as SYSTEM.
- Assuming the all-users Startup folder is automatically privileged.
- Ignoring the account that logs on and triggers the entry.
- Checking the shortcut but not its actual target.
- Forgetting to inspect parent directory permissions.
- Confusing a startup entry with a scheduled task or service.

## References

- [Microsoft: Run and RunOnce Registry Keys](https://learn.microsoft.com/en-us/windows/win32/setupapi/run-and-runonce-registry-keys)
- [Microsoft: Get-ItemProperty](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-itemproperty)
- [Microsoft: reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)
