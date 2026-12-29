# WMI Remote Execution

## Objective
Execute commands remotely through Windows Management Instrumentation when the account and host permit remote WMI/DCOM management.

## Minimal theory
WMI exposes management interfaces over DCOM/RPC. Remote execution usually requires appropriate local administrative privileges, firewall access and RPC connectivity.

## Enumeration

```bash
# Check common RPC and SMB ports.
nmap -Pn -sV -p 135,139,445 __TARGET_IP__
# Check SMB credentials and administrative access indicators.
nxc smb __TARGET_IP__ -d '__DOMAIN_FQDN__' -u '__USERNAME__' -p '__PASSWORD__'
```

## Execution

**Kali / Linux**
```bash
# Open a semi-interactive command shell over WMI.
impacket-wmiexec '__DOMAIN_FQDN__/__USERNAME__:__PASSWORD__'@__TARGET_IP__
# Execute a single command.
impacket-wmiexec '__DOMAIN_FQDN__/__USERNAME__:__PASSWORD__'@__TARGET_IP__ 'whoami'
```

**PowerShell**
```powershell
# Query a remote computer's operating system using CIM over DCOM.
Get-CimInstance -ClassName Win32_OperatingSystem -ComputerName __TARGET_HOST__ -Credential (Get-Credential) -SessionOption (New-CimSessionOption -Protocol Dcom)
```

**CMD.exe**
```cmd
REM Query remote operating-system information using WMIC where the utility is installed.
wmic /node:"__TARGET_HOST__" /user:"__DOMAIN_FQDN__\__USERNAME__" os get Caption,Version
```

## Command breakdown
- `impacket-wmiexec`: Impacket WMI remote execution tool.
- `Get-CimInstance`: queries CIM/WMI classes.
- `-Protocol Dcom`: selects DCOM transport for the CIM session.
- `New-CimSessionOption`: creates protocol-specific session options.
- `wmic /node`: selects a remote computer; WMIC is deprecated/removed on some newer Windows builds.
- RPC commonly requires TCP 135 plus dynamic RPC ports.

## Verification
Confirm the remote hostname and identity. A successful WMI query does not necessarily prove arbitrary process-creation rights.

## Troubleshooting
- **RPC server unavailable**: check firewall, TCP 135 and dynamic RPC reachability.
- **Access denied**: verify local admin/WMI namespace permissions.
- **WMIC not recognised**: use PowerShell CIM or an external tool.
- **Name resolution failure**: use a resolvable hostname and verify domain DNS.

## OSCP notes
WMI is an alternative to SMB service execution. Understand the transport and permissions rather than treating every remote command tool as interchangeable.

## References
- https://learn.microsoft.com/en-us/windows/win32/wmisdk/wmi-start-page
- https://github.com/fortra/impacket
