# Windows Host Methodology

A workflow for approaching an unfamiliar standalone Windows host during an authorised penetration test or OSCP-style lab.

This is the starting page. Use the linked service guides and technique notes for detailed commands. Command examples use the shared [Command and Placeholder Style Guide](../COMMAND-STYLE.md), which explains placeholders, comments and command breakdowns. Active Directory domain attacks are documented separately in [Active Directory](../Active-Directory/README.md).

## The workflow

1. **External enumeration:** Discover ports, services, versions and exposed applications.
2. **Service-specific investigation:** Enumerate each service based on its protocol and behaviour.
3. **Initial access:** Research exposed functionality, vulnerabilities and discovered credentials.
4. **Post-compromise situational awareness:** Identify the host, current identity, privileges, users, services, tasks and network position.
5. **Credential discovery:** Inspect relevant application data, scripts, configuration files, backups and credential stores.
6. **Local privilege escalation:** Test evidence-backed privilege, service, task, file-permission and application weaknesses.
7. **Re-enumerate:** New credentials or a higher-privileged context may expose additional paths.

Do not assume every host requires every phase. Let evidence determine the next action.

## Start here: external enumeration

From Kali/Linux:

~~~bash
nmap -Pn -p- -T4 --min-rate 1000 TARGET -oN tcp-all-ports.txt
nmap -Pn -sC -sV -p PORTS TARGET -oN tcp-services.txt
~~~

Use a more conservative timing profile if the target or VPN is unstable. Run UDP enumeration separately when the engagement scope and time budget justify it.

Prioritise the services actually discovered:

| Port | Service | Guide |
|---:|---|---|
| 21 | FTP | [FTP enumeration](./02-Service-Enumeration/FTP.md) |
| 80 / 443 | HTTP / HTTPS, often IIS | [IIS and web enumeration](./02-Service-Enumeration/IIS-Web.md) |
| 135 / 139 / 445 | RPC / NetBIOS / SMB | [SMB and RPC](./02-Service-Enumeration/SMB-RPC.md) |
| 1433 | Microsoft SQL Server | [MSSQL](./02-Service-Enumeration/MSSQL.md) |
| 3389 | RDP | [WinRM and RDP](./02-Service-Enumeration/WinRM-RDP.md) |
| 5985 / 5986 | WinRM | [WinRM and RDP](./02-Service-Enumeration/WinRM-RDP.md) |
| 88 / 389 / 636 / 3268 | Kerberos / LDAP / Global Catalog | [Active Directory methodology](../Active-Directory/README.md) |

The presence of a port is a clue, not proof that a service is vulnerable or even correctly identified.

## Start here: after obtaining a shell

Run a small situational-awareness set before hunting for exploits:

~~~cmd
whoami
whoami /all
hostname
systeminfo
ipconfig /all
route print
arp -a
netstat -ano
tasklist /svc
sc.exe query state= all
schtasks /query /fo LIST /v
~~~

PowerShell equivalents and interpretation are in [Post-compromise enumeration](./04-Post-Exploitation.md).

Record:
- Current user, groups and enabled privileges.
- Hostname, OS version, build, architecture and patch context.
- Local users and administrators.
- Running processes, services and scheduled tasks.
- Interfaces, routes, neighbours and local-only listeners.
- Installed applications and likely data directories.
- Whether the host is domain-joined.

## Decision points

| Observation | Next investigation |
|---|---|
| SMB is exposed | Anonymous/guest access, shares, permissions, files and RPC |
| IIS or another web server is exposed | Technology fingerprinting, virtual hosts, content discovery, authentication and application configuration |
| MSSQL is exposed | Authentication mode, accessible databases, server role and database permissions |
| Credentials are discovered | Validate only against relevant in-scope services; avoid uncontrolled password spraying |
| A shell is obtained | Run post-compromise situational awareness |
| Current account has unusual privileges | Check the exact privilege semantics and whether it is enabled |
| A service runs as SYSTEM or another privileged account | Inspect service configuration, binary path, ACLs and writable parent directories |
| A task runs as a privileged account | Inspect its action, script, trigger and file permissions |
| Domain membership is confirmed | Switch to the Active Directory methodology |

## Detailed guides

### Enumeration and services
- [01 - Windows enumeration](./01-Windows-Enumeration.md)
- [Service enumeration index](./02-Service-Enumeration/README.md)
- [SMB and RPC](./02-Service-Enumeration/SMB-RPC.md)
- [FTP](./02-Service-Enumeration/FTP.md)
- [IIS and web applications](./02-Service-Enumeration/IIS-Web.md)
- [MSSQL](./02-Service-Enumeration/MSSQL.md)
- [WinRM and RDP](./02-Service-Enumeration/WinRM-RDP.md)

### Access and local assessment
- [03 - Initial access methodology](./03-Initial-Access.md)
- [04 - Post-compromise enumeration](./04-Post-Exploitation.md)
- [05 - Credential discovery](./05-Credential-Discovery.md)
- [06 - Local privilege escalation](./06-Privilege-Escalation.md)
- [07 - File transfer and shells](./07-File-Transfer-and-Shells.md)

## Working principles

- Enumerate before exploiting; research before running a public proof of concept.
- Check exploit prerequisites, affected versions and execution context.
- A successful login, file upload or command execution is not automatically SYSTEM access.
- A service running as SYSTEM is not automatically exploitable; prove that the current principal can modify a relevant resource or control its configuration.
- Prefer built-in Windows tools first, then use trusted enumeration tools to broaden coverage.
- Re-run targeted enumeration after every meaningful privilege or credential change.
- Keep notes of evidence, not just commands and conclusions.
