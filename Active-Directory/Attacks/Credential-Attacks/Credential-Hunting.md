# Credential Hunting in Windows and Active Directory

## Objective
Locate exposed credentials in files, scripts, configuration, registry entries, command history and accessible shares after obtaining an initial foothold.

## Minimal theory
Applications and administrators sometimes leave passwords, API keys, connection strings or saved credentials in places readable by other users. Finding a secret does not prove it is current or privileged.

## Enumeration

**PowerShell**
```powershell
# Search common user and application locations for likely credential terms.
Get-ChildItem C:\Users,C:\ProgramData -File -Recurse -ErrorAction SilentlyContinue |
  Select-String -Pattern 'password|passwd|pwd|credential|apikey' -List -ErrorAction SilentlyContinue
# Inspect PowerShell history for previously entered commands.
Get-Content (Get-PSReadLineOption).HistorySavePath -ErrorAction SilentlyContinue
# List saved Windows credentials for the current user.
cmdkey.exe /list
```

**CMD.exe**
```cmd
REM Search selected text files for common credential keywords.
findstr /S /I /N /P "password passwd pwd credential apikey" C:\Users\*.txt C:\ProgramData\*.ini C:\ProgramData\*.config
REM List saved Windows credentials for the current user.
cmdkey /list
REM Show current user's profile path.
echo %USERPROFILE%
```

## Additional commands

**PowerShell**
```powershell
# Find files with common configuration and script extensions.
Get-ChildItem C:\ -Include *.config,*.ini,*.xml,*.ps1,*.bat,*.txt -File -Recurse -ErrorAction SilentlyContinue
# Inspect a specific configuration file.
Get-Content '__FILE_PATH__'
# Search registry hives for application-related configuration keys.
Get-ChildItem HKLM:\Software -ErrorAction SilentlyContinue
```

**CMD.exe**
```cmd
REM Recursively list common configuration and script files.
where /R C:\ *.config
where /R C:\ *.ini
where /R C:\ *.ps1
REM Display a selected file.
type "__FILE_PATH__"
REM Query a specific registry key.
reg query "HKLM\Software\__VENDOR__" /s
```

## Command breakdown
- `Get-ChildItem -Recurse`: recursively enumerates files/directories.
- `Select-String`: searches file content for matching patterns.
- `-ErrorAction SilentlyContinue`: suppresses non-fatal access errors; it does not mean the search was complete.
- `Get-PSReadLineOption`: returns the configured PSReadLine history path.
- `cmdkey /list`: lists credentials saved for the current logon context.
- `findstr /S /I /N /P`: recurse, case-insensitive, show line numbers and skip binary files.
- `where /R`: recursively searches for filenames.
- `reg query /s`: queries a registry key and its subkeys.
- `__FILE_PATH__`, `__VENDOR__`: replace with the actual file path or registry vendor key.

## Verification and handling
Inspect context, owner, timestamps and application references. Validate a discovered credential against the intended in-scope service. Do not dump or publish secrets in notes.

## Troubleshooting
- Access-denied messages are expected; note the directories that were not searchable.
- Recursive whole-disk searches can be slow. Narrow to user profiles, application directories and writable locations.
- A credential in a file may be obsolete or scoped to a different service.

## OSCP notes
Prioritise configuration files, scripts, unattended install files, deployment folders, user histories, scheduled-task scripts and application directories. Keep a concise record of where the credential was found, without copying the secret into public documentation.

## References
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey
- https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/select-string
