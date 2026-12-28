# WinRM and RDP Enumeration

## Objective

Determine whether discovered or supplied credentials can be used for remote Windows management or interactive desktop access. These services are often useful after credentials are found elsewhere.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../../COMMAND-STYLE.md) for placeholder names, comments and command breakdowns.

## 1. WinRM

Common ports:
- TCP/5985: WinRM over HTTP.
- TCP/5986: WinRM over HTTPS.

Confirm the ports and service behaviour:

~~~bash
# Identify the service, version or protocol details on the selected target ports.
nmap -Pn -sV -p5985,5986 __TARGET_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans a target and reports open ports and detected services. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |
| `-Pn` | Flag/option | Nmap: skips host discovery and scans the target as if it is online. |
| `-sV` | Flag/option | Nmap: attempts to identify the service and its version. |


Check reachability from Kali:

~~~bash
# Run this command for the check described in this section.
nc -vz __TARGET_IP__ 5985
# Run this command for the check described in this section.
nc -vz __TARGET_IP__ 5986
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nc` | Command/tool | Netcat. Opens network connections or listens for incoming connections. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |


A reachable port does not prove that a particular account is authorised to create a remote session.

With NetExec:

~~~bash
# Check whether the supplied account can authenticate to the selected service.
nxc winrm __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nxc` | Command/tool | NetExec. Runs the selected network protocol module against a target. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__PASSWORD__` | Placeholder | Password for that account. Do not put real passwords in public notes or shell history. |
| `-u` | Flag/option | NetExec: supplies the username. |
| `-p` | Flag/option | NetExec: supplies the password. |


With Evil-WinRM, when the account is authorised for remote management:

~~~bash
# Request a remote PowerShell session over WinRM.
evil-winrm -i __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `evil-winrm` | Command/tool | Connects to a Windows host over WinRM and opens a remote PowerShell session. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__PASSWORD__` | Placeholder | Password for that account. Do not put real passwords in public notes or shell history. |
| `-i` | Flag/option | Evil-WinRM: sets the target IP address or hostname. |
| `-u` | Flag/option | NetExec: supplies the username. |
| `-p` | Flag/option | NetExec: supplies the password. |


Quote passwords containing shell metacharacters. Avoid placing real credentials in shell history. Use the tool's supported prompt or secret-handling option when available.

## 2. RDP

The common port is TCP/3389.

~~~bash
# Identify the service, version or protocol details on the selected target ports.
nmap -Pn -sV -p3389 --script rdp-enum-encryption,rdp-ntlm-info __TARGET_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans a target and reports open ports and detected services. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |
| `-Pn` | Flag/option | Nmap: skips host discovery and scans the target as if it is online. |
| `-sV` | Flag/option | Nmap: attempts to identify the service and its version. |
| `--script` | Flag/option | Nmap: selects the NSE scripts to run. |


If authorised credentials are available, a Linux client such as FreeRDP can be used:

~~~bash
# Connect to the target over Remote Desktop.
xfreerdp /v:__TARGET_IP__ /u:__USERNAME__ /cert:ignore
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `xfreerdp` | Command/tool | FreeRDP client used to connect to a Windows host over RDP. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `/v:` | Flag/option | FreeRDP: sets the destination computer. |
| `/u:` | Flag/option | FreeRDP: sets the username. |


Supply the password interactively when prompted. The exact FreeRDP options can vary by version; check xfreerdp /help.

## 3. Credential validation

When valid credentials are discovered:
1. Identify whether they are local or domain credentials.
2. Confirm the correct username format, such as USER, HOST/USER or DOMAIN/USER.
3. Test only relevant, in-scope services.
4. Record whether authentication succeeded and what level of access was obtained.
5. Do not assume that success on SMB means the account is permitted to use RDP or WinRM.

Avoid uncontrolled password spraying. Understand account lockout policy and engagement scope before any multi-account authentication testing.

## 4. Interpret the result

| Result | Meaning / next step |
|---|---|
| TCP port closed | Service is not listening on that path or port |
| TCP port open | Continue with protocol negotiation and authentication checks |
| Authentication succeeds but shell denied | Account may lack WinRM remote-management rights |
| RDP credentials rejected | Check domain/local username format, NLA and account logon rights |
| WinRM session obtained | Begin post-compromise enumeration; identify the effective Windows identity |
| RDP session obtained | Enumerate the interactive environment and current user context |

## References

- [Microsoft WinRM installation and configuration](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management)
- [Microsoft Remote Desktop Services](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-overview)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [FreeRDP](https://www.freerdp.com/)
