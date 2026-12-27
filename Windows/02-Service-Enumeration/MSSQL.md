# Microsoft SQL Server (MSSQL) Enumeration

## Objective

Identify SQL Server instances, understand the authentication method, enumerate database access and determine what the authenticated principal is permitted to do. Database access and operating-system access are separate privilege boundaries.

## 1. Confirm SQL Server

The common default TCP port is 1433, but SQL Server can use dynamic or non-standard ports.

From Kali/Linux:

~~~bash
nmap -Pn -sV -p1433 --script ms-sql-info,ms-sql-ntlm-info TARGET
~~~

If other ports or named instances are suspected, investigate the discovered service and any in-scope SQL Browser exposure separately.

## 2. Authentication

Common authentication modes include:
- Windows Authentication: uses a Windows/domain security identity.
- SQL Server Authentication: uses a SQL login managed by SQL Server.
- Mixed Mode: permits both methods.

Do not assume that a Windows username is automatically a valid SQL login, or that a SQL login maps to a Windows account.

With Impacket, the command name may be impacket-mssqlclient or mssqlclient.py depending on installation:

~~~bash
impacket-mssqlclient 'DOMAIN/USER@TARGET' -windows-auth
~~~

For SQL authentication, omit the Windows-auth flag and provide the SQL login. Prefer an interactive password prompt where supported so secrets are not placed in shell history.

## 3. Initial SQL context

Once authenticated, use read-only queries to establish the current context:

~~~sql
SELECT @@VERSION;
SELECT SYSTEM_USER;
SELECT SUSER_SNAME();
SELECT IS_SRVROLEMEMBER('sysadmin');
SELECT name FROM sys.databases;
~~~

Inspect database and server permissions only to the extent allowed by the current login:

~~~sql
SELECT name FROM sys.server_principals;
SELECT name FROM sys.databases;
~~~

Use database-specific metadata queries after selecting a database and confirming that the login can access it.

## 4. Questions to answer

- Which SQL Server version/build is running?
- Is the login a SQL principal or Windows principal?
- Is it a member of sysadmin or another server role?
- Which databases can it access?
- Which database roles and object permissions apply?
- Are linked servers configured?
- Are credentials or connection strings exposed in application files?
- Is operating-system command execution configured and permitted?

Do not infer permissions from the username or from successful login alone.

## 5. xp_cmdshell

The xp_cmdshell feature can execute operating-system commands from SQL Server, but it is disabled by default on new installations and carries significant security risk.

Check its configured state:

~~~sql
SELECT name, value, value_in_use
FROM sys.configurations
WHERE name = 'xp_cmdshell';
~~~

Whether it can be used depends on server configuration and the caller's permissions or proxy configuration. If it is enabled, establish which Windows identity actually executes the child process; it may not be the SQL login name.

Do not enable it on real systems unless the engagement explicitly authorises configuration changes. In a lab, document the exact permissions and the security impact rather than treating command execution as automatic.

## 6. Follow-up decisions

| Finding | Next step |
|---|---|
| SQL authentication works | Enumerate roles, databases and object access |
| Windows authentication works | Record the domain/user context and compare with other in-scope services |
| Low-privileged database access | Inspect accessible data and application relationships |
| sysadmin role | Assess server-level capabilities and configuration |
| Linked servers | Identify trust/authentication context and permitted queries |
| xp_cmdshell enabled | Verify execution identity and allowed command execution |
| Application connection string found | Validate the database target and credential scope |

## Common mistakes

- Confusing SQL Server authentication with Windows authentication.
- Assuming port 1433 is the only possible SQL port.
- Assuming a SQL sysadmin login automatically identifies the Windows process identity.
- Treating xp_cmdshell as enabled just because a SQL login succeeds.
- Forgetting to inspect the current role and effective permissions.
- Putting passwords directly into shell history.

## References

- [Microsoft - xp_cmdshell server configuration](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/xp-cmdshell-server-configuration-option)
- [Microsoft - SQL Server security documentation](https://learn.microsoft.com/en-us/sql/relational-databases/security/)
- [Impacket](https://github.com/fortra/impacket)
