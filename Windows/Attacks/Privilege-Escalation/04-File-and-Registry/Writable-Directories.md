# Writable Directories

## Objective

Find directories where the current user can create, replace or modify files that a privileged process later executes or loads.

## Minimal theory

A directory is interesting when a more privileged process uses content from it. Examples include a service executable directory, a scheduled-task script directory, an application plugin directory or a startup folder.

A writable directory by itself does not provide elevation. Identify the privileged consumer and the trigger.

## 1. Inspect a known directory

**PowerShell**

~~~powershell
# Display permissions on the directory found during enumeration.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
# List files, including hidden items, to understand what the directory contains.
Get-ChildItem -LiteralPath '__DIRECTORY_PATH__' -Force
~~~

**CMD.exe**

~~~cmd
REM Display permissions on the directory found during enumeration.
icacls "__DIRECTORY_PATH__"
REM List files, including hidden and system entries.
dir /a "__DIRECTORY_PATH__"
~~~

## 2. Check a specific file and parent path

**PowerShell**

~~~powershell
# Inspect permissions on the executable or script.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List
# Inspect permissions on its parent directory.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM Inspect permissions on the executable or script.
icacls "__FILE_PATH__"
REM Inspect permissions on its parent directory.
icacls "__DIRECTORY_PATH__"
~~~

## 3. Interpret permissions

Look for effective rights that allow the current user or one of their groups to create, write, modify, replace or delete the relevant file.

Important distinctions:

- Read: view file contents.
- Read & Execute: read and execute a file.
- Write: write data or create items where permitted.
- Modify: includes write and delete capabilities.
- Full Control: includes permission changes and ownership-related control.

Check inherited ACEs, explicit deny entries, group memberships and parent directory permissions. The displayed ACL is evidence to interpret, not a complete substitute for effective access analysis.

## 4. Common high-value questions

- Is the directory used by a SYSTEM service?
- Does a scheduled task run a script from this directory?
- Does an elevated application load plugins or DLLs from it?
- Is this a per-user startup folder or the all-users startup folder?
- Does the privileged process execute the file automatically?
- Can the current user write to the exact directory or only read it?

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-Acl | Reads a file or directory security descriptor. |
| Get-ChildItem -Force | Lists files and includes hidden/system items where supported. |
| icacls | Displays or modifies file and directory ACLs. |
| dir /a | Lists files, including hidden and system entries. |
| __DIRECTORY_PATH__ | Replace with the directory path being assessed. |
| __FILE_PATH__ | Replace with the full path to the file being assessed. |

## 6. Troubleshooting

- **Access denied:** You may lack permission to view the ACL or directory contents.
- **Write permission shown but file cannot be replaced:** Check file locks, inherited deny entries, ownership and the exact operation being attempted.
- **Directory is writable but no escalation:** Identify what privileged process consumes its contents and when.
- **Only a user-level process uses the directory:** It may not create a privilege increase.

## Related guides

- [Service misconfiguration](../01-Service/Service-Misconfiguration.md)
- [Scheduled task abuse](../02-Scheduled-Tasks/Scheduled-Task-Abuse.md)
- [Startup and autorun abuse](./Startup-and-Autorun-Abuse.md)
- [DLL hijacking](../05-DLL-Hijacking/DLL-Hijacking.md)

## References

- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft: Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl)
