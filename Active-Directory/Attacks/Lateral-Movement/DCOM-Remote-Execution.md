# DCOM Remote Execution

## Objective
Understand and test remote execution through DCOM when the target exposes the required RPC services and the account has sufficient permissions.

## Minimal theory
Distributed Component Object Model (DCOM) uses RPC to activate and communicate with COM objects remotely. Remote execution depends on the target's DCOM configuration, firewall rules, object permissions and account rights.

## Enumeration

**Kali / Linux**
```bash
# Check RPC endpoint mapper and SMB reachability.
nmap -Pn -sV -p 135,139,445 __TARGET_IP__
# Enumerate SMB host details with known credentials.
nxc smb __TARGET_IP__ -d '__DOMAIN_FQDN__' -u '__USERNAME__' -p '__PASSWORD__'
```

**PowerShell**
```powershell
# Inspect DCOM configuration and launch permissions locally.
Get-CimInstance Win32_DCOMApplication | Select-Object Name,AppID
# Check whether the remote host is reachable.
Test-NetConnection -ComputerName __TARGET_HOST__ -Port 135
```

## Execution context
Impacket's `dcomexec.py` supports selected DCOM execution methods. Its use is highly dependent on target configuration and tool version. In an authorised lab, consult the installed help before selecting a COM object/method:

```bash
# Display supported DCOM execution options for the installed Impacket version.
impacket-dcomexec -h
```

Do not assume one universal DCOM command works on every host. Select the documented method only after verifying permissions and scope.

## Command breakdown
- `nmap -p 135`: checks the RPC endpoint mapper.
- `Test-NetConnection -Port 135`: checks TCP connectivity to RPC endpoint mapper.
- `Win32_DCOMApplication`: WMI class listing registered DCOM applications.
- `impacket-dcomexec -h`: displays version-specific syntax and options.

## Verification
Confirm the remote identity, hostname and whether a process was created. Distinguish successful DCOM activation from successful command execution.

## Troubleshooting
- **RPC server unavailable**: verify endpoint mapper and dynamic RPC firewall access.
- **Access denied**: inspect DCOM launch/activation permissions and local administrative rights.
- **Tool method fails**: check Impacket version and supported COM object methods.
- **No output**: command execution and output retrieval may be separate issues.

## OSCP notes
DCOM is an additional lateral-movement method. Prioritise WinRM, SMB/PsExec-style execution and WMI first. Understand DCOM's prerequisites rather than memorising a brittle command.

## References
- https://learn.microsoft.com/en-us/windows/win32/com/com-architecture
- https://github.com/fortra/impacket
