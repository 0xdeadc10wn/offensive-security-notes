# WinRM and WinRS Lateral Movement

## Objective
Use valid credentials to obtain a remote PowerShell session or execute a command on a Windows host when WinRM is enabled and the account has remote-management rights.

## Minimal theory
WinRM commonly listens on TCP 5985 (HTTP) or 5986 (HTTPS). A listening port is not enough: authentication and the account's remote logon/endpoint permissions must also allow access.

## Enumeration

**Kali / Linux**
```bash
# Check WinRM reachability and service identification.
nmap -Pn -sV -p 5985,5986 __TARGET_IP__
# Validate credentials against WinRM.
nxc winrm __TARGET_IP__ -d '__DOMAIN_FQDN__' -u '__USERNAME__' -p '__PASSWORD__'
```

## Execution

**Kali / Linux**
```bash
# Open an interactive PowerShell session over WinRM.
evil-winrm -i __TARGET_IP__ -u '__USERNAME__' -p '__PASSWORD__'
```

**Windows PowerShell**
```powershell
# Open a remote PowerShell session to the target.
Enter-PSSession -ComputerName __TARGET_HOST__ -Credential (Get-Credential)
# Execute one command remotely and return the result.
Invoke-Command -ComputerName __TARGET_HOST__ -Credential (Get-Credential) -ScriptBlock { whoami }
```

**CMD.exe**
```cmd
REM Run a one-off remote command using WinRS.
winrs.exe -r:__TARGET_HOST__ -u:__DOMAIN_FQDN__\__USERNAME__ -p:__PASSWORD__ whoami
```

## Command breakdown
- `nmap -p 5985,5986`: checks common WinRM ports.
- `nxc winrm`: tests WinRM authentication.
- `evil-winrm -i`: selects the remote host and opens a PowerShell-based session.
- `Enter-PSSession`: creates an interactive PowerShell remoting session.
- `Invoke-Command`: executes a script block remotely.
- `Get-Credential`: prompts for credentials rather than embedding them in the command.
- `winrs.exe -r:`: selects the remote host for Windows Remote Shell.
- `-u:` / `-p:`: supply username and password for WinRS. Prefer prompt-based credentials where possible.

## Verification
Run `whoami`, `hostname` and `whoami /all` in the remote session. Record the host and identity. Test local administrative capability separately.

## Troubleshooting
- **Connection refused**: WinRM may be disabled or blocked.
- **Access denied**: credentials may be valid but lack remote-management rights.
- **Kerberos name error**: use the target FQDN and verify DNS.
- **HTTPS certificate error**: verify the certificate and use the lab's intended transport; do not disable validation outside a lab.

## OSCP notes
WinRM access often provides a useful shell, but it is not synonymous with local administrator. Re-enumerate the host after connecting.

## References
- https://learn.microsoft.com/en-us/windows/win32/winrm/portal
- https://github.com/Hackplayers/evil-winrm
