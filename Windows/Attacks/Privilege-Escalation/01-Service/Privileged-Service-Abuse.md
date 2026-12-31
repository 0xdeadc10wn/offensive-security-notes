# Privileged Service Abuse

## Objective

Recognise when a privileged Windows application or service exposes a management feature that a lower-privileged user can use to influence privileged execution.

This guide covers management interfaces, local APIs, plugins, script runners and application-specific control panels. It is broader than service binary replacement or service DACL abuse.

## Minimal theory

Some services run as SYSTEM or another privileged account and expose a separate management interface. If a lower-privileged user can authenticate to that interface and register, modify or trigger scripts/commands, the service may execute the requested action using its own account.

Examples of management surfaces include:

- A local-only HTTPS administration page.
- A REST API exposed on loopback or a non-standard port.
- A monitoring or backup agent's plugin system.
- A service feature that runs configured checks or scripts.
- A management application with stored credentials in its configuration.

A web login or API response does not itself prove command execution. Confirm the service identity and the exact action the authenticated account is allowed to perform.

## 1. Correlate external and local enumeration

From Kali/Linux, note unusual ports and fingerprint the application. Non-standard ports matter too: do not stop at common ports such as 80 and 443.

**Kali/Linux**

~~~bash
# Identify the service and version on one discovered TCP port.
nmap -Pn -sV -sC -p __PORT__ __TARGET_IP__
# Request a web page and display response headers.
curl -k -i https://__TARGET_IP__:__PORT__/
~~~

| Command or part | Meaning |
|---|---|
| nmap | Network scanner used to identify open ports and service versions. |
| -Pn | Skips host discovery and scans the target as online. |
| -sV | Attempts to identify service names and versions. |
| -sC | Runs Nmap's default discovery scripts. |
| -p __PORT__ | Scans only the selected port; replace __PORT__ with the discovered port number. |
| __TARGET_IP__ | Replace with the target IP address. |
| curl | Sends an HTTP/HTTPS request. |
| -k | Allows a TLS connection when the certificate is not trusted by the local system. |
| -i | Includes HTTP response headers in the output. |

After obtaining a Windows shell, inventory services and listening ports.

**PowerShell**

~~~powershell
# List running services and their execution accounts.
Get-CimInstance Win32_Service |
    Where-Object { $_.State -eq 'Running' } |
    Select-Object Name, DisplayName, StartName, PathName
# List local TCP listeners and the owning process ID.
Get-NetTCPConnection -State Listen |
    Select-Object LocalAddress, LocalPort, OwningProcess
# Map process IDs to process names.
Get-Process | Select-Object Id, ProcessName, Path
~~~

**CMD.exe**

~~~cmd
REM List all services and their execution accounts.
wmic service get Name,DisplayName,State,StartName,PathName
REM List listening ports and owning process IDs.
netstat -ano
REM Map process IDs to services and processes.
tasklist /svc
~~~

WMIC may be unavailable on newer Windows versions. In that case use the PowerShell CIM command. CMD has no direct built-in equivalent to Get-NetTCPConnection's structured output; netstat -ano is the practical alternative.

## 2. Identify the application and its installation path

Use the service's PathName and installed-software inventory as starting points. Do not search the entire disk before identifying the product.

**PowerShell**

~~~powershell
# Show installed application names, versions and installation locations from both registry views.
$uninstall = @(
  'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*',
  'HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
)
Get-ItemProperty -Path $uninstall -ErrorAction SilentlyContinue |
    Select-Object DisplayName, DisplayVersion, Publisher, InstallLocation
# List files in the application directory, including hidden entries.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -Force
~~~

**CMD.exe**

~~~cmd
REM Query the 64-bit installed-software registry location.
reg query "HKLM\Software\Microsoft\Windows\CurrentVersion\Uninstall" /s
REM Query the 32-bit installed-software registry location on 64-bit Windows.
reg query "HKLM\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall" /s
REM List the application directory, including hidden and system entries.
dir /a "__APP_DIRECTORY__"
~~~

The registry query output can be large. Narrow it to a known product or key when possible.

## 3. Locate and inspect configuration

Look for product-specific configuration files, logs, scripts and local databases in the installation directory and relevant ProgramData directory.

**PowerShell**

~~~powershell
# Find common configuration and script files under the identified application directory.
Get-ChildItem -LiteralPath '__APP_DIRECTORY__' -File -Recurse -Force -ErrorAction SilentlyContinue |
    Where-Object { $_.Extension -in '.ini','.config','.xml','.json','.yaml','.yml','.ps1','.bat','.cmd' } |
    Select-Object -ExpandProperty FullName
# Search a known configuration file for likely credential or API setting names.
Select-String -Path '__CONFIG_FILE__' -Pattern '(?i)password|token|api.?key|allowed.?host|bind|listen'
~~~

**CMD.exe**

~~~cmd
REM Find common configuration and script files under the identified application directory.
dir /a /s /b "__APP_DIRECTORY__\*.ini"
dir /a /s /b "__APP_DIRECTORY__\*.config"
dir /a /s /b "__APP_DIRECTORY__\*.xml"
dir /a /s /b "__APP_DIRECTORY__\*.json"
dir /a /s /b "__APP_DIRECTORY__\*.ps1"
dir /a /s /b "__APP_DIRECTORY__\*.bat"
REM Search a known configuration file for likely setting names.
findstr /spin /i "password token api-key allowed-host bind listen" "__CONFIG_FILE__"
~~~

PowerShell Select-String is more flexible for text and regular-expression searches. CMD dir is shown one pattern at a time to avoid wildcard ambiguity.

## 4. Investigate the management interface

Ask these questions:

1. Which process and service own the listening port?
2. Is the interface bound to 127.0.0.1, a specific interface or all interfaces?
3. Does the interface require authentication?
4. Can the current account access it using credentials discovered in scope?
5. What can the authenticated account do: read status, edit configuration, add plugins, register scripts or trigger commands?
6. Which Windows account runs the service?
7. Does the action execute inside the service process or under a different account?
8. Are there version-specific restrictions or allowlists?

A loopback-only management interface may still be reachable through an authorised SSH local port forward.

**Kali/Linux: SSH local port forwarding**

~~~bash
# Forward a local Kali port to a service listening on the Windows target's loopback interface.
ssh -N -L 127.0.0.1:__LOCAL_PORT__:127.0.0.1:__REMOTE_PORT__ __USERNAME__@__TARGET_IP__
~~~

| Part | Meaning |
|---|---|
| -N | Opens no remote shell; SSH is used only for forwarding. |
| -L | Creates local port forwarding. |
| 127.0.0.1:__LOCAL_PORT__ | Local Kali address and port where the forwarded service becomes available. |
| 127.0.0.1:__REMOTE_PORT__ | Address and port SSH connects to from the remote Windows host. |
| __USERNAME__ | SSH username accepted by the target. |
| __TARGET_IP__ | Target SSH server IP address. |

The local and remote port numbers do not have to be the same. The SSH command runs on Kali/Linux, not in Windows CMD or PowerShell.

## 5. Validate the privilege boundary

Before calling this a privilege escalation, establish:

- The application service runs as a higher-privileged identity.
- The current user can authenticate to the management surface.
- The permitted management action can influence code, scripts or commands.
- The action is executed by the privileged service, not merely by the logged-in user.
- The observed identity after execution is actually higher.

Do not assume every authenticated admin account is equivalent to Windows Administrator. Application roles and Windows token privileges are separate.

## 6. Common mistakes

- Searching the whole Windows filesystem before identifying the application.
- Assuming a non-standard port is automatically vulnerable.
- Assuming a local-only interface is inaccessible from the attacker machine.
- Confusing an application's admin role with Windows Administrator or SYSTEM.
- Assuming the service account executes every action; some applications launch child processes as another identity.
- Treating a discovered password as valid without confirming which application/account accepts it.
- Ignoring version, configuration and access-control restrictions.

## 7. Record the finding

~~~text
Application:
Service name:
Service executable:
Service run-as account:
Listening address and port:
Management interface / API:
Authentication requirement:
Credential source (do not record the secret):
Actions allowed to the authenticated user:
Script/plugin/command execution feature:
Identity that executes the action:
Evidence of privilege increase:
~~~

## Related guides

- [Service misconfiguration](./Service-Misconfiguration.md)
- [Service DACL abuse](./Service-DACL-Abuse.md)
- [Service DLL hijacking](./Service-DLL-Hijacking.md)
- [Credential discovery](../../../05-Credential-Discovery.md)
