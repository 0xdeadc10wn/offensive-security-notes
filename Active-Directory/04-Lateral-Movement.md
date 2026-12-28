# Active Directory Lateral Movement

## Objective

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, command comments and breakdown labels.


Understand whether an identity or credential obtained on one system grants authorised access to another system. Lateral movement is not simply trying the same password everywhere; it requires a reason to believe the identity has access to the destination and service.

## 1. Build a movement hypothesis

Before connecting to another host, establish:
- Which account and credential type are available.
- Whether the account is local or domain-based.
- Which computers are in scope and reachable.
- Whether the account is a local administrator on the destination.
- Which remote-management services are exposed.
- Whether the account is allowed to log on remotely.

Use domain enumeration and relationship data to identify likely destinations. BloodHound can help identify local-admin and session relationships, but the underlying permissions should be verified.

## 2. Common remote services

| Service | Common port | What access may provide |
|---|---:|---|
| SMB | 445 | Shares and, with sufficient rights, remote administration methods |
| WinRM | 5985 / 5986 | Remote PowerShell session |
| RDP | 3389 | Interactive desktop session |
| WMI/DCOM | 135 plus dynamic RPC | Remote management/command execution where permitted |
| MSSQL | 1433 | Database access and potentially other configured capabilities |

A reachable port does not establish authorisation. Authentication, group membership, local rights, firewall rules and service configuration all matter.

## 3. SMB and local-administrator checks

With known authorised credentials:

~~~bash
# Check SMB information or access on the target.
nxc smb __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'
# Check SMB information or access on the target.
nxc smb __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__' --shares
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nxc` | Command/tool | NetExec. Runs the selected network protocol module against a target. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__PASSWORD__` | Placeholder | Password for that account. Do not put real passwords in public notes or shell history. |
| `-u` | Flag/option | For NetExec, supplies the username. |
| `-p` | Flag/option | For NetExec, supplies the account password. |
| `--shares` | Flag/option | For NetExec, requests SMB share enumeration. |


Review whether the tool reports administrative access and what evidence supports that conclusion. Do not assume ordinary share access means local administrator.

## 4. WinRM

~~~bash
# Check whether the supplied account can authenticate to WinRM.
nxc winrm __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'
# Request a remote PowerShell session over WinRM.
evil-winrm -i __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nxc` | Command/tool | NetExec. Runs the selected network protocol module against a target. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__PASSWORD__` | Placeholder | Password for that account. Do not put real passwords in public notes or shell history. |
| `-u` | Flag/option | For NetExec, supplies the username. |
| `-p` | Flag/option | For NetExec, supplies the account password. |
| `evil-winrm` | Command/tool | Connects to a Windows host over WinRM and opens a remote PowerShell session. |
| `-i` | Flag/option | For Evil-WinRM, sets the target IP address or hostname. |


A valid password may still be denied remote PowerShell access if the account lacks the required rights or the service is not configured for it.

## 5. RDP

~~~bash
# Start an RDP connection to the target.
xfreerdp /v:__TARGET_IP__ /u:__USERNAME__ /cert:ignore
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `xfreerdp` | Command/tool | FreeRDP client used to connect to a Windows host over RDP. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `/v:` | Flag/option | For FreeRDP, sets the RDP destination host. |
| `/u:` | Flag/option | For FreeRDP, sets the username. |


Supply the password interactively where possible. Verify that the account has the required remote interactive logon rights and is not blocked by policy.

## 6. WMI and service-based remote execution

Tools such as Impacket's wmiexec and psexec can use Windows remote-management mechanisms when credentials and privileges permit. They can create processes, services or other artefacts and may be logged or blocked by endpoint controls.

Before using them:
- Confirm the technique is allowed by scope.
- Understand the privileges required.
- Identify which service or protocol is used.
- Know what files, services or event-log artefacts may be created.
- Prefer the least disruptive method that meets the assessment objective.

## 7. Re-enumerate at every new host

After obtaining a session on another computer, repeat the local post-compromise checklist:
- whoami /all
- hostname and systeminfo
- local groups and administrators
- network interfaces and routes
- services, scheduled tasks and installed software
- local credential stores and application configuration
- domain membership and sessions, where accessible

Privileges and local configuration differ from host to host.

## 8. Common mistakes

- Assuming domain membership means local admin everywhere.
- Confusing local accounts with domain accounts that share the same username.
- Treating SMB share access as remote code execution.
- Ignoring WinRM/RDP logon restrictions.
- Running high-impact remote execution methods without understanding their artefacts.
- Reusing credentials outside the authorised scope.
- Failing to record which host accepted which identity.

## References

- [HTB Academy - Active Directory BloodHound](https://academy.hackthebox.com/course/preview/active-directory-bloodhound)
- [HTB Academy - Windows Privilege Escalation](https://academy.hackthebox.com/course/preview/windows-privilege-escalation)
- [Impacket](https://github.com/fortra/impacket)
- [NetExec documentation](https://www.netexec.wiki/)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
