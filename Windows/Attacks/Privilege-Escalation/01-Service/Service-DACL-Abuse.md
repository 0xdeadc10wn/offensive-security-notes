# Windows Service DACL Abuse

## Objective

Determine whether the current user has excessive rights over a Windows service object, such as the ability to change its configuration or control its state.

## Minimal theory

A service DACL controls which principals can perform actions on the service object. This is separate from the filesystem ACL on the service executable.

Important service rights include:

- SERVICE_CHANGE_CONFIG: change service configuration.
- SERVICE_START: start the service.
- SERVICE_STOP: stop the service.
- SERVICE_QUERY_CONFIG: read service configuration.
- SERVICE_QUERY_STATUS: read service status.

Rights must be interpreted together with the service's run-as account and the operations the current user can actually perform.

## 1. Inspect service configuration and descriptor

**PowerShell**

~~~powershell
# Show the selected service's account, state and executable path.
Get-CimInstance Win32_Service -Filter "Name='__SERVICE_NAME__'" |
    Format-List Name, StartName, State, PathName
# Ask the Windows service controller to display the service security descriptor.
sc.exe sdshow __SERVICE_NAME__
~~~

**CMD.exe**

~~~cmd
REM Show the selected service's configuration.
sc.exe qc __SERVICE_NAME__
REM Display the service's security descriptor in SDDL form.
sc.exe sdshow __SERVICE_NAME__
REM Display the service's current state.
sc.exe query __SERVICE_NAME__
~~~

There is no direct native PowerShell cmdlet that replaces sc.exe sdshow. PowerShell can run sc.exe as shown above.

## 2. Check effective permissions with AccessChk

AccessChk is a separate Sysinternals utility. It may not be installed on the target.

**PowerShell**

~~~powershell
# Run the Sysinternals AccessChk utility from PowerShell.
.\accesschk.exe -uwcqv "$env:USERNAME" __SERVICE_NAME__
~~~

**CMD.exe**

~~~cmd
REM Check service-object permissions for the current user.
accesschk.exe -uwcqv "%USERNAME%" __SERVICE_NAME__
~~~

## 3. Interpret the result

1. Identify the ACE that applies to the current user or one of their groups.
2. Determine which service rights that ACE grants.
3. Confirm the service's run-as account with Win32_Service or sc.exe qc.
4. Determine whether the allowed operation can influence a privileged execution path.
5. Check whether the service is running, can be stopped or started, and whether dependencies affect the result.

Do not infer full control from a partial SDDL string. Decode the ACE and SID before drawing a conclusion.

## 4. Important distinctions

- Service-object DACL: controls operations on the service itself.
- Executable file ACL: controls access to the service binary.
- Parent-directory ACL: may control whether the binary can be replaced or another file created.
- Registry ACL: may control access to service configuration stored in the registry.

These are different permission layers and should be checked separately.

## 5. Command breakdown

| Command or part | Meaning |
|---|---|
| sc.exe qc | Shows service configuration. |
| sc.exe sdshow | Shows the service security descriptor as SDDL. |
| sc.exe query | Shows the service state. |
| accesschk.exe | Sysinternals tool for checking effective access to Windows objects. |
| -u | AccessChk: suppresses errors while checking objects. |
| -w | AccessChk: shows objects where write access is present. |
| -c | AccessChk: checks a service object. |
| -q | AccessChk: quiet output. |
| -v | AccessChk: verbose output with specific rights. |
| __SERVICE_NAME__ | Replace with the exact internal service name. |
| %USERNAME% | CMD environment variable containing the current username. |
| $env:USERNAME | PowerShell environment variable containing the current username. |

Check the AccessChk version's help if its output or supported options differ.

## 6. Troubleshooting

- **AccessChk not found:** Use a trusted Sysinternals copy or inspect the SDDL manually.
- **Access denied:** The account may not have rights to query the object.
- **Descriptor is confusing:** Resolve the SID and decode the ACE; do not guess from the letters.
- **Change is allowed but no escalation follows:** The service may run as a low-privileged account, may not be restartable, or the right may not affect its executable/configuration.

## References

- [Microsoft: Service Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/services/service-security-and-access-rights)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
- [Microsoft: sc.exe sdshow](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-sdshow)
