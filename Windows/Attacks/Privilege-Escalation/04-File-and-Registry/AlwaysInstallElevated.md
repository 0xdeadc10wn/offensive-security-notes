# Windows AlwaysInstallElevated

## What this technique means

Windows Installer has a policy called AlwaysInstallElevated. If the policy is enabled for **both the computer and the current user**, Windows Installer can run installation actions with elevated privileges.

The two registry values must both be DWORD 1:

- Machine policy: HKLM
- Current-user policy: HKCU

One value set to 1 is not enough. A missing value is not the same as 1.

## 1. Check both policy values

**PowerShell**
~~~powershell
# Check the machine-wide policy.
Get-ItemProperty -Path 'HKLM:\Software\Policies\Microsoft\Windows\Installer' -Name AlwaysInstallElevated -ErrorAction SilentlyContinue

# Check the current-user policy.
Get-ItemProperty -Path 'HKCU:\Software\Policies\Microsoft\Windows\Installer' -Name AlwaysInstallElevated -ErrorAction SilentlyContinue
~~~

**CMD.exe**
~~~cmd
REM Check the machine-wide policy.
reg query "HKLM\Software\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated

REM Check the current-user policy.
reg query "HKCU\Software\Policies\Microsoft\Windows\Installer" /v AlwaysInstallElevated
~~~

If a key or value is missing, record it as missing. Do not assume it is enabled.

## 2. Interpret the result

| HKLM value | HKCU value | Meaning |
|---|---|---|
| DWORD 1 | DWORD 1 | The required policy condition is present. Continue validating the installer context. |
| DWORD 1 | Missing or 0 | The required condition is not met. |
| Missing or 0 | DWORD 1 | The required condition is not met. |
| Missing or 0 | Missing or 0 | The required condition is not met. |

Check the value type as well as the value data. The documented policy uses DWORD values.

## 3. Check Windows Installer

**PowerShell**
~~~powershell
# Check the Windows Installer service configuration.
Get-CimInstance Win32_Service -Filter "Name='msiserver'" |
    Select-Object Name, State, StartMode, StartName
~~~

**CMD.exe**
~~~cmd
REM Check the Windows Installer service state.
sc.exe query msiserver

REM Check its configuration.
sc.exe qc msiserver
~~~

Windows Installer is commonly demand-started. A stopped service does not prove that installation is unavailable.

## 4. What the policy does and does not prove

When both policy values are enabled, Windows Installer can install packages with elevated privileges. The MSI must still contain an action that performs the operation being tested.

This does not mean that any ordinary EXE launched by a user automatically becomes elevated. The elevated behaviour is tied to Windows Installer processing the package.

In an authorised lab, use a controlled MSI test and verify the identity of the process or action it starts. Do not install an unknown package on a real system.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-ItemProperty | Reads registry values in PowerShell. |
| -Path | Selects the registry key. |
| -Name | Selects the value to display. |
| -ErrorAction SilentlyContinue | Hides non-terminating errors, such as a missing value. No output does not mean value 1. |
| reg query | Reads registry keys and values from CMD. |
| /v | Selects one registry value by name. |
| HKLM | HKEY_LOCAL_MACHINE, machine-wide configuration. |
| HKCU | HKEY_CURRENT_USER, current-user configuration. |
| AlwaysInstallElevated | The Windows Installer policy value being checked. |
| sc.exe query | Displays service state. |
| sc.exe qc | Displays service configuration. |

## 6. Common mistakes

- Checking only HKLM or only HKCU.
- Treating a missing value as enabled.
- Ignoring the registry value type.
- Assuming an MSI automatically runs arbitrary code as SYSTEM.
- Assuming every EXE started by the logged-in user becomes elevated.
- Treating a stopped Windows Installer service as proof that it is disabled.

## 7. Verify in a lab

If you test a package, verify the identity of the process started by its installer action.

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

A successful installer exit code does not, by itself, prove that the action ran with elevated privileges.

## References

- [Microsoft: AlwaysInstallElevated policy](https://learn.microsoft.com/en-us/windows/win32/msi/alwaysinstallelevated)
- [Microsoft: reg query](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-query)
- [Microsoft: Win32_Service](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service)
