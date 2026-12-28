# Windows Service Enumeration

Use this index after the external scan identifies a service. Each protocol has different authentication behaviour and different useful enumeration methods. Command examples use the shared [Command and Placeholder Style Guide](../../COMMAND-STYLE.md): replace every `__PLACEHOLDER__` and read the breakdown below each command.

## Service decision table

| Service | Common ports | First questions | Guide |
|---|---:|---|---|
| FTP | 21 | Anonymous login? Readable files? Upload permission? | [FTP](./FTP.md) |
| IIS / HTTP / HTTPS | 80, 443, other | Server technology? Virtual hosts? Content? Authentication? | [IIS and web](./IIS-Web.md) |
| MS-RPC / SMB | 135, 139, 445 | Anonymous/guest access? Shares? Permissions? RPC data? | [SMB and RPC](./SMB-RPC.md) |
| MSSQL | 1433 | SQL version? Authentication mode? Database permissions? | [MSSQL](./MSSQL.md) |
| WinRM | 5985, 5986 | Is remote management enabled? Do discovered credentials work? | [WinRM and RDP](./WinRM-RDP.md) |
| RDP | 3389 | Is interactive logon reachable? Which credentials and NLA requirements apply? | [WinRM and RDP](./WinRM-RDP.md) |

## Recommended order

1. Confirm the service with version detection and a protocol-specific connection.
2. Identify whether authentication is required and what methods are supported.
3. Test anonymous or guest access where appropriate and in scope.
4. Enumerate exposed metadata, users, shares, files and application functions.
5. Validate any discovered credentials carefully.
6. Research the exact software version and configuration before selecting an exploit.
7. Save output and record what is confirmed versus inferred.

## Evidence quality

A banner alone does not establish a vulnerability. A share listing does not establish read access to every share. A successful authentication does not establish administrative privileges. A web page title does not establish the exact backend version.

Follow each service guide for commands, interpretation and next steps.
