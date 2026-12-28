# Windows Credential Discovery

## Objective

Locate credentials that are exposed through application configuration, deployment artefacts, scripts, backups, logs or user-specific stores. Use context to guide the search; do not recursively search the entire filesystem as a first step.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, comments and command breakdowns.

## 1. Start with context

Before searching, identify:
- Installed applications and their purpose.
- Services and the accounts they run as.
- Web server and database software.
- User profiles and accessible home directories.
- Shared directories, backups and deployment folders.
- Scripts run by administrators or scheduled tasks.

Application-specific data is often more useful than generic filesystem searching.

## 2. High-value locations

| Location | Why it may matter |
|---|---|
| C:\ProgramData | Shared application settings, databases, logs and backups |
| C:\Program Files and C:\Program Files (x86) | Application configuration, scripts and bundled tools |
| C:\Users\__USERNAME__\AppData\Roaming | User-specific application settings and PowerShell history |
| C:\Users\__USERNAME__\AppData\Local | Local application data, caches and some databases |
| C:\inetpub and application web roots | IIS content, web.config and deployment artefacts |
| C:\Windows\Panther | Unattended installation files and setup logs |
| C:\Windows\System32\Sysprep | Sysprep/unattended configuration artefacts |
| C:\Windows\Temp and user temp folders | Temporary scripts and installer output |
| Backup and shared directories | Old configuration versions, archives and exported databases |

ProgramData is normally hidden in Explorer. Use dir /a or Get-ChildItem -Force to see hidden items.

## 3. File types and names worth investigating

Commonly relevant extensions:
- .config, .xml, .ini, .json, .env
- .ps1, .bat, .cmd, .vbs
- .bak, .old, .backup
- .txt, .log, .sql
- .zip, .7z and other archives

These extensions do not imply that a file contains a secret. Prioritise files belonging to software already identified on the host.

## 4. PowerShell history

The standard PSReadLine history path is under the current user's roaming profile:

~~~powershell
# Build the path to the current user's PowerShell history and read it if the file exists
$history = Join-Path $env:APPDATA 'Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt'
if (Test-Path $history) { Get-Content $history }
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `Join-Path` | PowerShell cmdlet | Combines path parts using the correct path separator. |
| `$env:APPDATA` | Environment variable | Path to the current user's roaming AppData folder. |
| `$history` | Variable | Stores the full path created by Join-Path. |
| `Test-Path` | PowerShell cmdlet | Checks whether the history file exists. |
| `Get-Content` | PowerShell cmdlet | Reads the contents of the history file. |

Also inspect scripts referenced by history. A command may reveal a path or account while the actual secret is stored in a separate file or variable.

## 5. Saved credential metadata

~~~cmd
REM List saved credential targets and usernames.
cmdkey /list
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `cmdkey` | Command/tool | Lists or manages saved Windows credentials. |


This lists saved credential targets and usernames, not necessarily plaintext passwords. Treat it as an inventory lead. The usefulness of a saved credential depends on the current user context and the target.

Other context-dependent areas include Windows Credential Manager, DPAPI-protected application data, saved RDP targets and browser profiles. Do not assume encrypted material can be decrypted from an unrelated account or machine.

## 6. Registry locations

Inspect only relevant keys and values. One common configuration area worth checking in an authorised lab is Winlogon:

~~~cmd
REM Read the selected Windows registry key or value.
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `reg` | Command/tool | Queries or changes the Windows registry. |


Look for configuration values such as DefaultUserName and DefaultPassword, but do not assume either exists or is populated.

Other application-specific registry keys may store connection strings, credentials or service configuration. Understand the product and key before interpreting a value as a credential.

## 7. Unattended installation files

Common places to inspect when present:

~~~text
C:\Windows\Panther\Unattend.xml
C:\Windows\Panther\Unattend\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.xml
C:\Windows\System32\Sysprep\Panther\Unattend.xml
~~~

Search the actual host because paths vary by Windows version and deployment method.

## 8. IIS and application configuration

IIS configuration commonly lives at:

~~~text
%WINDIR%\System32\inetsrv\config\applicationHost.config
C:\inetpub\wwwroot\web.config
~~~

The actual web root may be elsewhere. Identify site bindings and physical paths first.

Inspect:
- Connection strings.
- Service or application identities.
- API keys and secret references.
- Database names and authentication modes.
- Backup and deployment files.
- Custom scripts and logs.

A connection string using integrated security may not contain a password. Follow the identity and permissions instead.

## 9. Search a known, relevant directory

PowerShell example for listing likely configuration/script files under one application directory:

~~~powershell
# List files and folders under the selected path.
Get-ChildItem '__APP_DIRECTORY__' -File -Recurse -Force -ErrorAction SilentlyContinue |
  # Run this command for the check described in this section.
  Where-Object { $_.Extension -in '.config','.xml','.ini','.json','.ps1','.bat','.cmd','.txt','.bak','.old' } |
  # Run this command for the check described in this section.
  Select-Object -ExpandProperty FullName
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `Get-ChildItem` | Command/tool | PowerShell cmdlet that lists files, directories or registry items. |
| `__APP_DIRECTORY__` | Placeholder | Replace with the path to the application directory you want to inspect. |
| `Where-Object` | PowerShell cmdlet | Keeps only items that match the condition inside the braces. |
| `$_.Extension` | PowerShell expression | Reads the file extension of the current item in the pipeline. |
| `-in` | PowerShell operator | Checks whether the value on the left appears in the list on the right. |
| `Select-Object` | PowerShell cmdlet | Selects the properties to display. |
| `-ExpandProperty FullName` | Parameter + value | Outputs only the full path of each matching file. |
| `-File` | Flag/option | PowerShell: returns files rather than directories. |
| `-Recurse` | Flag/option | PowerShell: includes items inside subdirectories. |
| `-Force` | Flag/option | PowerShell: includes hidden or system items where supported. |
| `-ErrorAction` | Flag/option | PowerShell: controls what happens when a command encounters an error. |


Search a small set of known text files:

~~~powershell
# Search the selected file for matching text.
Select-String -Path '__FILE_PATH__' -Pattern '(?i)password|passwd|pwd|secret|token|apikey|connectionString'
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `Select-String` | Command/tool | PowerShell cmdlet that searches text for a pattern. |
| `__FILE_PATH__` | Placeholder | Full path to the file. |
| `-Path` | Flag/option | PowerShell: specifies the path to query. |
| `-Pattern` | Flag/option | PowerShell: specifies the text or regular expression to search for. |


Avoid broad recursive searches at the start: they are noisy, slow and often expose irrelevant data.

## 10. Backup-difference reasoning

When an application exposes current and older configuration backups:
1. Identify which application owns the files.
2. Compare timestamps, version metadata and backup naming.
3. Search relevant credential fields first.
4. Determine whether the credential is encrypted, encoded or plaintext.
5. Compare only the relevant sections when files are large.
6. Consider whether a credential was changed after the backup was created.
7. Validate the hypothesis against the application in scope.

Do not assume that a date suffix, username or backup filename reveals a valid password. Treat it as a hypothesis to test.

## 11. Credential handling

- Do not put real passwords in command history or public notes.
- Do not upload recovered credentials, hashes, tokens, private keys or VPN files to GitHub.
- Use placeholders such as `__USERNAME__` and `__TARGET_IP__` in public examples.
- Record where a credential was found and which account/service accepted it, without publishing the secret.
- Do not test credentials outside the authorised scope.

## References

- [HTB Academy - Windows Privilege Escalation](https://academy.hackthebox.com/course/preview/windows-privilege-escalation)
- [HackTricks - Windows Local Privilege Escalation Checklist](https://book.hacktricks.wiki/en/windows-hardening/windows-local-privilege-escalation/)
- [Microsoft - IIS configuration reference](https://learn.microsoft.com/en-us/iis/configuration/)
- [Microsoft - cmdkey](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey)
