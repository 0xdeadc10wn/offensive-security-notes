# Windows Cached Credential Discovery

## Objective
Identify cached domain logon material and saved credentials that may help explain offline logon behaviour or reveal a separate credential reuse opportunity.

## Minimal theory
Windows can cache domain logon verifiers so users can sign in when a Domain Controller is unavailable. These cached values are not plaintext passwords. Windows may also store credentials for network resources in the Credential Manager.

## Enumeration

**PowerShell**
```powershell
# List saved credentials for the current user.
cmdkey.exe /list
# Inspect Credential Manager entries for the current logon context.
Get-ChildItem "$env:APPDATA\Microsoft\Credentials" -Force -ErrorAction SilentlyContinue
# Query the Winlogon configuration for AutoAdminLogon-related settings.
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'
```

**CMD.exe**
```cmd
REM List saved credentials.
cmdkey /list
REM Query cached logon count configuration.
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v CachedLogonsCount
REM List current user's Credential Manager files.
dir /a "%APPDATA%\Microsoft\Credentials"
```

## Additional registry checks

**PowerShell**
```powershell
# Query the cached logon count setting.
Get-ItemPropertyValue 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' -Name CachedLogonsCount -ErrorAction SilentlyContinue
```

**CMD.exe**
```cmd
REM Query the cached logon count setting.
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v CachedLogonsCount
```

## Command breakdown
- `cmdkey /list`: lists credentials saved for the current user.
- `Get-ChildItem`: lists files in the Credential Manager directory; the files are protected and are not automatically plaintext.
- `Get-ItemProperty` / `reg query`: reads registry configuration.
- `CachedLogonsCount`: number of cached domain logons configured by policy/registry.
- `%APPDATA%`: current user's roaming application-data directory.

## Verification and limitations
Finding a cached logon configuration does not mean you have extracted a crackable hash. Cached domain logon verifiers are stored in protected system locations and require appropriate access and offline handling. Credential Manager files are also protected. Treat them as sensitive.

## Troubleshooting
- **Path missing**: no saved credentials may exist for the current profile.
- **Access denied**: current user cannot read the protected location.
- **No cached logons**: policy may disable or limit caching.
- **Credential file found**: presence alone does not establish that it can be decrypted or reused.

## OSCP notes
For an initial foothold, prioritise `cmdkey /list`, configuration files, PowerShell history, unattended files and accessible application data. Learn cached domain logons conceptually; do not confuse them with reusable NTLM hashes.

## References
- https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview
- https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey
