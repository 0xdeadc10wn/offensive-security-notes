# Windows Privileged Service Abuse

## What this technique means

Some Windows services run as SYSTEM or another privileged account and expose a separate management feature.

That feature may be a local web page, REST API, plugin system, script runner or control panel. If a lower-privileged user can use the feature to change or run a script, the service may perform that action with its own privileges.

This is different from replacing the service executable or changing the service DACL.

A login page or successful API response does not prove privilege escalation. You must identify the Windows account that performs the action.

## Conditions to check

- The application is linked to a Windows service or privileged process.
- The service runs as a higher-privileged account.
- The current user can access the management interface.
- The account can modify or trigger a feature that runs scripts, plugins or commands.
- The requested action is executed by the privileged service, not by the logged-in user.
- You can verify the resulting Windows identity.

## 1. Identify unusual network services

From Kali/Linux, scan discovered ports and fingerprint the application. Do not stop at common web ports such as 80 and 443.

**Kali/Linux**
~~~bash
# Identify the service and version on one discovered TCP port.
nmap -Pn -sV -sC -p __PORT__ __TARGET_IP__

# Request the HTTPS page and include response headers.
curl -k -i https://__TARGET_IP__:__PORT__/
~~~

| Command or part | Meaning |
|---|---|
| nmap | Scans the target and identifies open ports and possible service versions. |
| -Pn | Skips host discovery and treats the target as online. |
| -sV | Attempts to identify the service and version. |
| -sC | Runs Nmap's default discovery scripts. |
| -p __PORT__ | Scans the selected port. Replace __PORT__ with the discovered port number. |
| __TARGET_IP__ | Replace with the target IP address. |
| curl | Sends an HTTP or HTTPS request. |
| -k | Allows a TLS connection when the certificate is not trusted locally. |
| -i | Includes the HTTP response headers. |

A non-standard port is a clue, not proof of a vulnerability. Identify the application and version before choosing what to test.

## 2. Map the application to a Windows service

After obtaining a Windows shell, identify the service, run-as account, executable path and listening ports.

**PowerShell**
~~~powershell
# List services with their run-as accounts and executable paths.
Get-CimInstance Win32_Service |
    Select-Object Name, DisplayName, State, StartName, PathName

# List TCP listeners and their owning process IDs.
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess

# Map process IDs to process names and executable paths.
Get-Process | Select-Object Id, ProcessName, Path
~~~

**CMD.exe**
~~~cmd
REM List service names, states, run-as accounts and executable paths when WMIC is available.
wmic service get Name,DisplayName,State,StartName,PathName

REM List listening ports and owning process IDs.
netstat -ano

REM Map processes to services.
tasklist /svc
~~~

WMIC may be unavailable on newer Windows versions. Use PowerShell CIM when it is missing. CMD has no direct built-in command with the same structured output as Get-NetTCPConnection; netstat -ano is the practical alternative.

If you find a local-only listener, note its address. A service bound to 127.0.0.1 may not be reachable directly from Kali, but it can sometimes be reached through an authorised local port forward.

## 3. Identify the installed application

Use the service executable path and installed-software metadata to locate the application. Do not search the entire Windows disk before identifying the product.

**PowerShell**
~~~powershell
# Read installed application names, versions and installation locations.
$uninstall = @(
  'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*',
  'HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
  'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*'
)

Get-ItemProperty -Path $uninstall -ErrorAction SilentlyContinue |
    Select-Object DisplayName, DisplayVersion, Publisher, InstallLocation

# List files in the identified application directory.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -Force
~~~

**CMD.exe**
~~~cmd
REM Query the common 64-bit installed-software registry location.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Uninstall" /s

REM Query the 32-bit application registry location on 64-bit Windows.
reg query "HKLM\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall" /s

REM List the identified application directory.
dir /a "__APP_DIRECTORY__"
~~~

The registry output can be large. Narrow it to the product or key you identified.

## 4. Inspect configuration files

Look in the application's installation directory and its relevant ProgramData folder. Focus on configuration files, scripts, logs and local databases.

**PowerShell**
~~~powershell
# Find common configuration and script files under the application directory.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -File -Recurse -Force -ErrorAction SilentlyContinue |
    Where-Object { $_.Extension -in '.ini','.config','.xml','.json','.yaml','.yml','.ps1','.bat','.cmd' } |
    Select-Object -ExpandProperty FullName

# Search one known configuration file for common setting names.
Select-String -Path '__CONFIG_FILE__' -Pattern '(?i)password|token|api.?key|allowed.?host|bind|listen'
~~~

**CMD.exe**
~~~cmd
REM Find common configuration files. Run one pattern at a time.
dir /a /s /b "__APP_DIRECTORY__\*.ini"
dir /a /s /b "__APP_DIRECTORY__\*.config"
dir /a /s /b "__APP_DIRECTORY__\*.xml"
dir /a /s /b "__APP_DIRECTORY__\*.json"
dir /a /s /b "__APP_DIRECTORY__\*.ps1"
dir /a /s /b "__APP_DIRECTORY__\*.bat"

REM Search a known text configuration file for common setting names.
findstr /spin /i "password token api-key allowed-host bind listen" "__CONFIG_FILE__"
~~~

PowerShell Select-String supports more flexible text and regular-expression searches. CMD findstr is a simpler alternative. Some configuration files may be binary or stored in a database, so text search will not find everything.

## 5. Investigate the management interface

Answer these questions:

1. Which process and service own the listening port?
2. Is the interface bound to 127.0.0.1, a specific network interface or all interfaces?
3. Does it require authentication?
4. Can the current account access it with credentials found during the assessment?
5. What can the account do: read status, edit settings, add plugins, register scripts or trigger commands?
6. Which Windows account runs the service?
7. Does the action run inside the service process or under another account?
8. Are there version restrictions, allowlists or additional checks?

A local-only management interface may be reachable through an authorised SSH local port forward.

**Kali/Linux: SSH local port forwarding**
~~~bash
# Forward a local Kali port to a service listening on the Windows target's loopback interface.
ssh -N -L 127.0.0.1:__LOCAL_PORT__:127.0.0.1:__REMOTE_PORT__ __USERNAME__@__TARGET_IP__
~~~

| Part | Meaning |
|---|---|
| -N | Opens no remote shell; SSH is used only for forwarding. |
| -L | Creates local port forwarding. |
| 127.0.0.1:__LOCAL_PORT__ | Local Kali address and port where the forwarded service is available. |
| 127.0.0.1:__REMOTE_PORT__ | Address and port SSH connects to from the Windows target. |
| __USERNAME__ | SSH username accepted by the target. |
| __TARGET_IP__ | Target SSH server IP address. |

The local and remote ports do not need to match. Run this SSH command on Kali/Linux, not in Windows CMD or PowerShell.

## 6. Prove the privilege boundary

Before calling this a privilege escalation, confirm:

- The service runs as a more privileged Windows account.
- The current user can access the management interface.
- The account can change or trigger a script, plugin or command feature.
- The action is executed by the privileged service.
- The new process or action has a higher Windows identity than the original shell.

An application's admin role is not the same thing as Windows Administrator or SYSTEM. Some applications launch child processes using a different account, so verify the actual process identity.

## 7. Common mistakes

- Searching the whole Windows filesystem before identifying the application.
- Assuming a non-standard port is automatically vulnerable.
- Assuming a local-only interface cannot be reached from Kali.
- Confusing an application's admin role with Windows Administrator or SYSTEM.
- Assuming every action runs as the service account.
- Treating a discovered password as valid without confirming which application accepts it.
- Ignoring version, configuration and access-control restrictions.

## 8. Command breakdown

| Command or part | Meaning |
|---|---|
| Get-CimInstance Win32_Service | Reads service configuration through CIM. |
| Where-Object | Filters PowerShell objects. |
| Get-NetTCPConnection -State Listen | Lists TCP ports in the listening state. |
| OwningProcess | Process ID that owns the listening socket. |
| Get-Process | Lists process names, IDs and paths. |
| wmic service get | Lists service details through WMIC when installed. |
| netstat -ano | Lists network connections, numeric addresses and owning process IDs. |
| tasklist /svc | Lists processes and their hosted services. |
| Get-ItemProperty | Reads installed-application registry metadata. |
| reg query /s | Reads registry keys recursively. |
| Get-ChildItem -Recurse | Searches below the selected application directory. |
| dir /a /s /b | Lists matching files recursively, including hidden entries. |
| Select-String | Searches text using PowerShell patterns. |
| findstr /spin /i | Searches files recursively, includes line numbers, ignores case and searches text in files. |
| __APP_DIRECTORY__ | Replace with the application's installation directory. |
| __CONFIG_FILE__ | Replace with the full path to a known configuration file. |

## 9. Record the finding

~~~text
Application:
Service name:
Service executable:
Service run-as account:
Listening address and port:
Management interface or API:
Authentication requirement:
Credential source (do not record the secret):
Actions allowed to the authenticated user:
Script/plugin/command feature:
Identity that executes the action:
Evidence of privilege increase:
~~~

## Related guides

- [Service misconfiguration](./Service-Misconfiguration.md)
- [Service DACL abuse](./Service-DACL-Abuse.md)
- [Service DLL hijacking](./Service-DLL-Hijacking.md)
- [Credential discovery](../../../05-Credential-Discovery.md)

## References

- [Microsoft: Win32_Service](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service)
- [Microsoft: Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection)
- [Microsoft: sc.exe](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc)
- [Microsoft Sysinternals: AccessChk](https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk)
