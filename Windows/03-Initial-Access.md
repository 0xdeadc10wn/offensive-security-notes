# Windows Initial Access Methodology

## Objective

Turn a verified finding into a controlled foothold. Initial access may come from a vulnerable application, exposed functionality, weak authentication, accessible files or a valid remote-management account. Do not assume every Windows target requires a memory-corruption exploit.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../../COMMAND-STYLE.md) for placeholder names, comments and command breakdowns.

## 1. Start from evidence

Before selecting a technique, collect the exact service/application, version evidence, endpoint or exposed resource, authentication requirement, account context, OS/architecture where relevant, configuration prerequisites and network reachability. Keep confirmed observations separate from assumptions.

## 2. Common initial-access paths

| Path | Evidence to establish | Follow-up |
|---|---|---|
| Web application vulnerability | Affected input/feature, version and vulnerable code path | Reproduce safely and inspect server-side impact |
| File upload | Validation, storage path, retrieval and server processing | Determine whether upload is storage-only or interpreted |
| Weak/default credentials | Valid account and authentication mechanism | Test only relevant in-scope services |
| Exposed SMB/FTP files | Actual permissions and file contents | Inspect scripts, configuration and backups |
| MSSQL access | SQL login and effective server/database privileges | Check whether database rights expose host interaction |
| WinRM/RDP | Credentials and remote logon permissions | Obtain the permitted session and identify its context |
| Known software vulnerability | Exact affected version and prerequisites | Research advisory, patch status and reliable proof of concept |

## 3. Research a public exploit

1. Identify the product and version from reliable evidence.
2. Search the vendor advisory, CVE record and trusted technical research.
3. Read the proof of concept rather than trusting its filename or README.
4. Confirm authentication requirements, configuration assumptions, architecture and affected versions.
5. Understand the expected impact: information disclosure, file write, code execution, user-level access or elevated access.
6. Reproduce the relevant behaviour in the authorised lab.
7. Verify the resulting identity and access level.

A public proof of concept is code written by someone else. Inspect its network requests, file operations and prerequisites before running it.

## 4. Credential-driven access

When credentials are discovered:
- Identify whether they are local, domain, application or database credentials.
- Use the correct account format for the protocol.
- Validate against the service that exposed the credential first.
- Test other services only when reasonable and in scope.
- Record which service accepted the credential and the resulting access level.
- Avoid uncontrolled password spraying and understand lockout policy first.

A valid web login does not automatically imply SMB, RDP or WinRM access.

## 5. Web foothold assessment

For a Windows web application:
- Map authentication and role boundaries.
- Identify user-controlled inputs and uploads.
- Capture requests and responses in Burp Suite.
- Determine whether input reaches a database, command interpreter, template engine or file path.
- Check server-side validation and output encoding.
- Distinguish reflected data, file storage and actual code execution.

Do not claim command execution merely because a file was accepted or a marker appeared in a response.

## 6. Verify the foothold

After a command or shell is obtained, establish:

~~~cmd
REM Display information about the current Windows identity.
whoami
REM Display the computer's hostname.
hostname
REM Display information about the current Windows identity.
whoami /groups
REM Display information about the current Windows identity.
whoami /priv
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `whoami` | Command/tool | Displays the identity of the current Windows user. |
| `hostname` | Command/tool | Displays the computer's hostname. |
| `/groups` | Flag/option | whoami: displays the current user's group memberships. |
| `/priv` | Flag/option | whoami: displays the privileges in the current access token. |


Record the actual Windows identity, whether the session is local or domain-based, group membership, enabled privileges, whether the session is interactive, and which commands/filesystem paths are available.

Continue with [post-compromise enumeration](./04-Post-Exploitation.md).

## 7. Common mistakes

- Running an exploit before confirming prerequisites.
- Treating an application login as operating-system access.
- Confusing a SQL login with the Windows process identity.
- Assuming a file upload can execute.
- Testing credentials across services without considering account lockout.
- Failing to check whether the shell runs as a service account.
- Moving to privilege escalation without documenting the initial context.

## References

- [NIST National Vulnerability Database](https://nvd.nist.gov/)
- [CVE Program](https://www.cve.org/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [HTB Academy - Windows Privilege Escalation](https://academy.hackthebox.com/course/preview/windows-privilege-escalation)
