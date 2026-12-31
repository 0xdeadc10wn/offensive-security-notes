# Windows Registry Abuse

## Objective

Identify registry values or keys that affect privileged execution and determine whether the current user can modify them.

## Minimal theory

The registry stores Windows and application configuration. Some keys influence services, logon/startup behaviour, installed applications and security settings.

A registry value is useful only when a privileged process or user reads it in a way the current user can influence. Read access alone is not a privilege-escalation path.

## 1. Inspect a relevant registry key

Use a key discovered from a service, application, startup entry or other evidence. Do not assume every registry key is worth inspecting.

**PowerShell**

~~~powershell
# Read values from the selected registry key.
Get-ItemProperty -LiteralPath 'Registry::HKEY_LOCAL_MACHINE\__REGISTRY_KEY__'
# Read the access-control list on the selected registry key.
Get-Acl -LiteralPath 'Registry::HKEY_LOCAL_MACHINE\__REGISTRY_KEY__' | Format-List
~~~

**CMD.exe**

~~~cmd
REM Read values from the selected registry key.
reg query "HKLM\__REGISTRY_KEY__"
REM Check registry-key permissions with the Sysinternals AccessChk tool.
accesschk.exe -k -v "HKLM\__REGISTRY_KEY__"
~~~

CMD's reg query reads values but does not display the key's security descriptor. AccessChk is a separate Sysinternals utility, not a CMD built-in. PowerShell Get-Acl can inspect registry-provider paths.

## 2. Check a specific value

**PowerShell**

~~~powershell
# Read one named value from a known registry key.
Get-ItemPropertyValue -LiteralPath 'HKLM:\__REGISTRY_KEY__' -Name '__VALUE_NAME__' -ErrorAction SilentlyContinue
~~~

**CMD.exe**

~~~cmd
REM Read one named value from a known registry key.
reg query "HKLM\__REGISTRY_KEY__" /v __VALUE_NAME__
~~~

## 3. What to investigate

Examples of areas that may be relevant when evidence points to them:

- Service configuration keys.
- Application-specific settings used by privileged services.
- Run and RunOnce startup values.
- Installer policy values such as AlwaysInstallElevated.
- Registry values referenced by scheduled tasks or logon scripts.

For each candidate, identify:
- Which process or account reads the key.
- When the value is read.
- Whether the current user can modify the value or key.
- Whether the changed value can influence privileged execution.
- Whether the process reloads the value or requires a restart/logon.

## 4. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-ItemProperty | Reads properties from a registry key. |
| Get-ItemPropertyValue | Reads one named registry value. |
| Get-Acl | Reads the security descriptor of a registry key. |
| Registry:: | PowerShell registry provider prefix for a full registry path. |
| reg query | Reads registry keys and values. |
| /v | Selects a specific registry value. |
| accesschk.exe -k | Tells AccessChk to inspect registry keys. |
| -v | AccessChk: verbose output showing specific rights. |
| __REGISTRY_KEY__ | Replace with the key path under HKLM, without the HKLM prefix. |
| __VALUE_NAME__ | Replace with the exact registry value name. |

## 5. Common mistakes

- Assuming all registry keys are writable by standard users.
- Confusing the ability to read a value with the ability to change it.
- Ignoring the process that consumes the value.
- Treating a Run key as SYSTEM execution without confirming which user's logon reads it.
- Assuming a value change takes effect immediately; some settings are read only at service start or logon.
- Forgetting WOW6432Node on 64-bit Windows when investigating 32-bit application configuration.

## 6. Related guides

- [AlwaysInstallElevated](./AlwaysInstallElevated.md)
- [Startup and autorun abuse](./Startup-and-Autorun-Abuse.md)
- [Writable directories](./Writable-Directories.md)
- [Privileged service abuse](../01-Service/Privileged-Service-Abuse.md)

## References

- [Microsoft: Registry functions](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-functions)
- [Microsoft: reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
