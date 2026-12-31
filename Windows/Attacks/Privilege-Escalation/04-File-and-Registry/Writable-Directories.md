# Windows Writable Directories

## What this technique means

A directory is interesting when the current user can create or change files there and a more privileged process later executes or loads those files.

Examples include:

- A service executable or plugin directory.
- A scheduled task's script or working directory.
- An elevated application's plugin or DLL directory.
- A startup folder processed by a privileged account.

A writable directory by itself does not provide elevation. You must identify the privileged process that uses it and the event that makes it use the file.

## Conditions to check

- The current user has effective write or modify rights on the exact directory.
- A higher-privileged process uses a file from that directory.
- The user-controlled file is actually loaded or executed.
- A trigger exists, such as service start, task execution or logon.

## 1. Inspect a directory

**PowerShell**
~~~powershell
# Read the directory's permissions.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List

# List its files, including hidden items.
Get-ChildItem -LiteralPath '__DIRECTORY_PATH__' -Force
~~~

**CMD.exe**
~~~cmd
REM Read the directory's permissions.
icacls "__DIRECTORY_PATH__"

REM List its files, including hidden and system items.
dir /a "__DIRECTORY_PATH__"
~~~

## 2. Inspect the file and parent directories

Check the file used by the privileged process and every parent directory that could affect replacement or creation.

**PowerShell**
~~~powershell
# Inspect permissions on the file.
Get-Acl -LiteralPath '__FILE_PATH__' | Format-List

# Inspect permissions on its parent directory.
Get-Acl -LiteralPath '__DIRECTORY_PATH__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Inspect permissions on the file.
icacls "__FILE_PATH__"

REM Inspect permissions on its parent directory.
icacls "__DIRECTORY_PATH__"
~~~

## 3. Check effective write access

The ACL output must be interpreted with the current user's group memberships and any deny entries.

AccessChk is a separate Microsoft Sysinternals utility. It can help show effective permissions for a specific account.

~~~cmd
REM Check whether the current account has write access to a directory.
REM Replace __CURRENT_ACCOUNT__ with the account shown by whoami.
accesschk.exe -uwd "__CURRENT_ACCOUNT__" "__DIRECTORY_PATH__"

REM Check whether the current account has write access to a specific file.
accesschk.exe -uwv "__CURRENT_ACCOUNT__" "__FILE_PATH__"
~~~

The -d option restricts the check to directories. The -w option filters for write access, -u suppresses errors and -v shows specific rights.

## 4. Understand the permission differences

| Permission | Meaning |
|---|---|
| Read | Can view file contents. |
| Read & Execute | Can read and execute a file. |
| Write | Can write file data or create items where the directory permissions allow it. |
| Modify | Usually includes reading, writing and deleting. |
| Full Control | Includes broad control, such as changing permissions. |

The exact effective rights depend on the object's ACL, inherited entries, deny entries and group memberships. A visible Allow entry is not enough on its own.

## 5. Identify the privileged process

Ask these questions:

- Is a SYSTEM service using this directory?
- Does a scheduled task run a script from this directory?
- Does an elevated application load plugins or DLLs from it?
- Which user processes the Startup folder?
- Does the privileged process execute the file automatically?
- Is the file path controlled by a registry value or configuration file?

If the directory is only used by the current user's own process, it may not provide a privilege increase.

## 6. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-Acl | Reads a file or directory security descriptor. |
| Get-ChildItem -Force | Lists directory contents, including hidden items. |
| icacls | Displays or modifies file and directory ACLs. |
| dir /a | Lists normal, hidden and system entries. |
| accesschk.exe | Sysinternals utility for checking effective permissions. |
| -u | Suppresses errors. |
| -w | Shows objects where write access is present. |
| -d | Checks directories. |
| -v | Displays specific access rights. |
| __DIRECTORY_PATH__ | Replace with the directory being assessed. |
| __FILE_PATH__ | Replace with the file being assessed. |
| __CURRENT_ACCOUNT__ | Replace with the account shown by whoami. |

## 7. Common problems

- **Access denied:** You may not have permission to view the ACL or list the directory.
- **Write permission shown but file cannot be replaced:** Check file locks, inherited deny entries, ownership and the exact operation.
- **Directory is writable but no escalation occurs:** Identify the privileged process that uses its contents and when it runs.
- **Only a user-level process uses the directory:** It may not create a privilege increase.
- **File is writable but parent directory is not:** The user may be able to modify the file but may not be able to replace or delete it.

## Related guides

- [Service misconfiguration](../01-Service/Service-Misconfiguration.md)
- [Scheduled task abuse](../02-Scheduled-Tasks/Scheduled-Task-Abuse.md)
- [Startup and autorun abuse](./Startup-and-Autorun-Abuse.md)
- [DLL hijacking](../05-DLL-Hijacking/DLL-Hijacking.md)

## References

- [Microsoft: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft: Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
