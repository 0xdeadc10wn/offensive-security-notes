# Microsoft SQL Server (MSSQL) Enumeration

## Objective

Identify SQL Server instances, understand the authentication method, enumerate database access and determine what the authenticated principal is permitted to do. Database access and operating-system access are separate privilege boundaries.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../../COMMAND-STYLE.md) for placeholder names, comments and command breakdowns.

## 1. Confirm SQL Server

The common default TCP port is 1433, but SQL Server can use dynamic or non-standard ports.

From Kali/Linux:

~~~bash
# Identify the service, version or protocol details on the selected target ports.
nmap -Pn -sV -p1433 --script ms-sql-info,ms-sql-ntlm-info __TARGET_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans a target and reports open ports and detected services. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |
| `-Pn` | Flag/option | Nmap: skips host discovery and scans the target as if it is online. |
| `-sV` | Flag/option | Nmap: attempts to identify the service and its version. |
| `--script` | Flag/option | Nmap: selects the NSE scripts to run. |


If other ports or named instances are suspected, investigate the discovered service and any in-scope SQL Browser exposure separately.

## 2. Authentication

Common authentication modes include:
- Windows Authentication: uses a Windows/domain security identity.
- SQL Server Authentication: uses a SQL login managed by SQL Server.
- Mixed Mode: permits both methods.

Do not assume that a Windows username is automatically a valid SQL login, or that a SQL login maps to a Windows account.

With Impacket, the command name may be impacket-mssqlclient or mssqlclient.py depending on installation:

~~~bash
# Connect to the SQL Server using the supplied account.
impacket-mssqlclient '__DOMAIN_FQDN__/__USERNAME__@__TARGET_IP__' -windows-auth
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `impacket-mssqlclient` | Command/tool | Impacket client for connecting to Microsoft SQL Server. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__TARGET_IP__` | Placeholder | IP address of the target computer. |
| `-windows-auth` | Flag/option | Impacket MSSQL client: uses Windows authentication instead of SQL Server authentication. |


For SQL authentication, omit the Windows-auth flag and provide the SQL login. Prefer an interactive password prompt where supported so secrets are not placed in shell history.

## 3. Initial SQL context

Once authenticated, use read-only queries to establish the current context:

~~~sql
-- Run a read-only query to inspect SQL Server information.
SELECT @@VERSION;
-- Run a read-only query to inspect SQL Server information.
SELECT SYSTEM_USER;
-- Run a read-only query to inspect SQL Server information.
SELECT SUSER_SNAME();
-- Run a read-only query to inspect SQL Server information.
SELECT IS_SRVROLEMEMBER('sysadmin');
-- Run a read-only query to inspect SQL Server information.
SELECT name FROM sys.databases;
~~~

**Query breakdown**

| Part | Meaning |
|---|---|
| `SELECT` | Requests the values or rows named after it. |
| `@@VERSION` | Returns SQL Server product version and build information. |
| `SYSTEM_USER` | Returns the login identity used for the current SQL session. |
| `SUSER_SNAME()` | Returns the current SQL Server security context name. |
| `IS_SRVROLEMEMBER('sysadmin')` | Returns 1 if the current login is a member of sysadmin, 0 if not, or NULL if the role cannot be checked. |
| `sys.databases` | System view listing databases visible to the current login. |


Inspect database and server permissions only to the extent allowed by the current login:

~~~sql
-- Run a read-only query to inspect SQL Server information.
SELECT name FROM sys.server_principals;
-- Run a read-only query to inspect SQL Server information.
SELECT name FROM sys.databases;
~~~

**Query breakdown**

| Part | Meaning |
|---|---|
| `SELECT` | Requests the values or rows named after it. |
| `sys.databases` | System view listing databases visible to the current login. |
| `sys.server_principals` | System view listing server-level logins and principals. |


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
-- Run a read-only query to inspect SQL Server information.
SELECT name, value, value_in_use
FROM sys.configurations
WHERE name = 'xp_cmdshell';
~~~

**Query breakdown**

| Part | Meaning |
|---|---|
| `SELECT` | Requests the values or rows named after it. |
| `sys.configurations` | System view listing SQL Server configuration options. |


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
