# AlwaysInstallElevated

## Objective

Check whether Windows Installer policy allows installation packages to run with elevated privileges for both the computer and the current user.

## Minimal theory

AlwaysInstallElevated is controlled by two registry values. The classic escalation condition requires the machine policy and the current-user policy to both be enabled with DWORD value 1.

One enabled value by itself is not enough. Also confirm that Windows Installer is available and that policy is effective in the current environment.

## 1. Check both registry values

**PowerShell**

~~~powershell
# Read the machine-wide AlwaysInstallElevated policy.
Get-ItemProperty -Path 'HKLM:\Software\Policies\Microsoft\Windows\Installer' -Name AlwaysInstallElevated -ErrorAction SilentlyContinue
# Read the current-user AlwaysInstallElevated policy.
Get-ItemProperty -Path 'HKCU:\Software\Policies\Microsoft\Windows\Installer' -Name AlwaysInstallElevated -ErrorAction SilentlyContinue
~~~

**CMD.exe**

~~~cmd
REM Read the machine-wide AlwaysInstallElevated value.
reg query "HKLM\Software\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
REM Read the current-user AlwaysInstallElevated value.
reg query "HKCU\Software\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
~~~

A missing key/value is not the same as an enabled value. Record both results.

## 2. Interpret the result

| Machine value | User value | Meaning |
|---|---|---|
| 1 | 1 | The classic policy condition is present. Validate Windows Installer behaviour and context. |
| 1 | Missing/0 | The classic condition is not met. |
| Missing/0 | 1 | The classic condition is not met. |
| Missing/0 | Missing/0 | The classic condition is not met. |

## 3. Check installer service status

**PowerShell**

~~~powershell
# Check the Windows Installer service state and start mode.
Get-CimInstance Win32_Service -Filter "Name='msiserver'" |
    Select-Object Name, State, StartMode, StartName
~~~

**CMD.exe**

~~~cmd
REM Query the Windows Installer service state.
sc.exe query msiserver
REM Display the Windows Installer service configuration.
sc.exe qc msiserver
~~~

The service may be demand-started, so a stopped state alone does not prove Windows Installer is unavailable.

## 4. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-ItemProperty | Reads registry values from the specified registry provider path. |
| -Path | PowerShell parameter that selects the registry key. |
| -Name | PowerShell parameter that selects the value to display. |
| -ErrorAction SilentlyContinue | Suppresses non-terminating error messages, such as a missing key. Do not mistake no output for value 1. |
| reg query | Reads a registry key or value. |
| /v | Selects a specific registry value name. |
| sc.exe query | Displays service state. |
| sc.exe qc | Displays service configuration. |
| AlwaysInstallElevated | Registry value being checked. |
| HKLM | HKEY_LOCAL_MACHINE, machine-wide configuration. |
| HKCU | HKEY_CURRENT_USER, current user's configuration. |

## 5. Common mistakes

- Checking only HKLM or only HKCU.
- Treating a missing registry value as enabled.
- Assuming an MSI file automatically runs as SYSTEM.
- Forgetting to verify the resulting identity in an authorised lab.
- Using a broad installer test without understanding its effects.

## 6. Verification

If a lab demonstration is performed, verify the resulting identity with whoami. Do not infer elevation solely from a successful installer exit code.

**PowerShell**

~~~powershell
# Display the current Windows identity.
[Security.Principal.WindowsIdentity]::GetCurrent().Name
~~~

**CMD.exe**

~~~cmd
REM Display the current Windows identity.
whoami
~~~

## References

- [Microsoft: AlwaysInstallElevated policy](https://learn.microsoft.com/en-us/windows/win32/msi/alwaysinstallelevated)
- [Microsoft: reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)
