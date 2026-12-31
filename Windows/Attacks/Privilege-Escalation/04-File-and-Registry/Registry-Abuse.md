# Windows Registry Abuse

## What this technique means

The Windows Registry stores settings used by Windows, services and applications. Some registry keys control privileged behaviour, such as service configuration, startup programs and application settings.

A registry key is interesting when:

1. A privileged process reads the key or value.
2. The current user can change the relevant key or value.
3. The changed data can influence what the privileged process does.

Read access alone is not a privilege-escalation path.

## 1. Read a relevant registry key

Start with a key discovered during service, application or startup enumeration. Do not inspect random registry keys without a reason.

**PowerShell**
~~~powershell
# Read values from a machine-wide registry key.
Get-ItemProperty -LiteralPath 'HKLM:\__REGISTRY_KEY__'

# Read the key's permissions.
Get-Acl -LiteralPath 'Registry::HKEY_LOCAL_MACHINE\__REGISTRY_KEY__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Read values from a machine-wide registry key.
reg query "HKLM\__REGISTRY_KEY__"

REM Check registry-key permissions with Microsoft Sysinternals AccessChk.
accesschk.exe -kv "HKLM\__REGISTRY_KEY__"
~~~

The reg query command reads values. It does not show the key's security descriptor. AccessChk is a separate Sysinternals utility, not a Windows built-in.

## 2. Read one specific value

**PowerShell**
~~~powershell
# Read one value from a known registry key.
Get-ItemPropertyValue -LiteralPath 'HKLM:\__REGISTRY_KEY__' -Name '__VALUE_NAME__' -ErrorAction SilentlyContinue
~~~

**CMD.exe**
~~~cmd
REM Read one value from a known registry key.
reg query "HKLM\__REGISTRY_KEY__" /v __VALUE_NAME__
~~~

For a current-user key, use HKCU instead of HKLM. On 64-bit Windows, also check the WOW6432Node path when investigating a 32-bit application.

## 3. Check whether the current user can change it

PowerShell Get-Acl can read registry-key permissions.

**PowerShell**
~~~powershell
# Read permissions on the selected registry key.
Get-Acl -LiteralPath 'Registry::HKEY_LOCAL_MACHINE\__REGISTRY_KEY__' | Format-List
~~~

**CMD.exe**
~~~cmd
REM Check effective write access to the selected registry key.
REM Replace __CURRENT_ACCOUNT__ with the account shown by whoami.
accesschk.exe -kwv "__CURRENT_ACCOUNT__" "HKLM\__REGISTRY_KEY__"
~~~

AccessChk is external to Windows. Its -k option selects a registry key, -w filters for write access and -v shows specific rights.

Do not assume that read permission means the user can change the value. Check the exact account, its group membership and any deny entries.

## 4. What to investigate

Common areas include:

- Service configuration keys under HKLM\SYSTEM\CurrentControlSet\Services.
- Application settings read by a privileged service.
- Run and RunOnce startup values.
- Windows Installer policy values such as AlwaysInstallElevated.
- Registry values referenced by scheduled tasks or logon scripts.
- Application plugin or DLL paths stored in the registry.

For every candidate, record:

| Question | What to find |
|---|---|
| What is the key/value? | Exact registry path and value name. |
| Who reads it? | Service, scheduled task, application or user process. |
| When is it read? | At startup, service start, logon or each application run. |
| Can the current user change it? | Effective permissions on the key and value. |
| What is the impact? | Whether the privileged process can be influenced. |

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-ItemProperty | Reads values from a registry key. |
| Get-ItemPropertyValue | Reads one named registry value. |
| Get-Acl | Reads the security descriptor of a registry key. |
| Registry:: | PowerShell provider prefix for a full registry path. |
| reg query | Reads registry keys and values. |
| /v | Selects a specific registry value. |
| accesschk.exe | Microsoft Sysinternals tool for checking effective permissions. |
| -k | Treats the target as a registry key. |
| -w | Shows objects where write access is present. |
| -v | Displays specific access rights. |
| __REGISTRY_KEY__ | Replace with the key path below HKLM or HKCU. |
| __VALUE_NAME__ | Replace with the exact registry value name. |
| __CURRENT_ACCOUNT__ | Replace with the account shown by whoami. |

## 6. Common mistakes

- Assuming all registry keys are writable by standard users.
- Confusing read access with permission to change a key or value.
- Ignoring the process that consumes the value.
- Treating a current-user Run key as SYSTEM execution.
- Assuming a value change takes effect immediately. Some settings are read only at service start or logon.
- Forgetting WOW6432Node when investigating 32-bit applications on 64-bit Windows.

## Related guides

- [AlwaysInstallElevated](./AlwaysInstallElevated.md)
- [Startup and autorun abuse](./Startup-and-Autorun-Abuse.md)
- [Writable directories](./Writable-Directories.md)
- [Privileged service abuse](../01-Service/Privileged-Service-Abuse.md)

## References

- [Microsoft: Registry functions](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-functions)
- [Microsoft: reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
