# SMB and MS-RPC Enumeration

## Objective

Discover exposed SMB shares, identify authentication behaviour, determine which data is readable or writable, and collect useful host or domain information from SMB/RPC.

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../../COMMAND-STYLE.md) for placeholder names, comments and command breakdowns.

## 1. Confirm SMB

From Kali/Linux:

~~~bash
# Scan the target ports and identify the services exposed.
nmap -Pn -p 139,445 -sV --script smb-protocols,smb-security-mode,smb-os-discovery __TARGET_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nmap` | Command/tool | Scans a target and reports open ports and detected services. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `-Pn` | Flag/option | Nmap: skips host discovery and scans the target as if it is online. |
| `-p` | Flag/option | Nmap: selects the ports to scan. |
| `-sV` | Flag/option | Nmap: attempts to identify the service and its version. |
| `--script` | Flag/option | Nmap: selects NSE scripts to run against the service. |


Useful observations include supported SMB dialects, signing configuration and limited host/domain metadata. Do not enable SMBv1 on your attack machine or target merely because an old script suggests it.

## 2. Enumerate shares

Try an anonymous/null-session listing when permitted:

~~~bash
# List the SMB shares offered by the target.
smbclient -L //__TARGET_IP__ -N -U '%'
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `smbclient` | Command/tool | Connects to SMB shares and can list, download or upload files, depending on permissions. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `-L` | Flag/option | smbclient: lists shares available on the SMB server. |
| `-N` | Flag/option | smbclient/rpcclient: does not prompt for a password; commonly used for an anonymous/null-session test. |
| `-U` | Flag/option | smbclient/rpcclient: supplies the username or account string. |


A named anonymous account is a different test:

~~~bash
# List the SMB shares offered by the target.
smbclient -L //__TARGET_IP__ -U anonymous
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `smbclient` | Command/tool | Connects to SMB shares and can list, download or upload files, depending on permissions. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `-L` | Flag/option | smbclient: lists shares available on the SMB server. |
| `-U` | Flag/option | smbclient/rpcclient: supplies the username or account string. |


For known credentials, use an interactive password prompt rather than placing a real password in shell history:

~~~bash
# List the SMB shares offered by the target.
smbclient -L //__TARGET_IP__ -U '__DOMAIN_FQDN__/__USERNAME__'
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `smbclient` | Command/tool | Connects to SMB shares and can list, download or upload files, depending on permissions. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `__DOMAIN_FQDN__` | Placeholder | Full DNS domain name. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `-L` | Flag/option | smbclient: lists shares available on the SMB server. |
| `-U` | Flag/option | smbclient/rpcclient: supplies the username or account string. |


If a share is listed, test access to that share separately:

~~~bash
# Connect to the specified SMB share.
smbclient //__TARGET_IP__/__SHARE_NAME__ -N -U '%' 
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `smbclient` | Command/tool | Connects to SMB shares and can list, download or upload files, depending on permissions. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `__SHARE_NAME__` | Placeholder | Name of the SMB share. |
| `-N` | Flag/option | smbclient/rpcclient: does not prompt for a password; commonly used for an anonymous/null-session test. |
| `-U` | Flag/option | smbclient/rpcclient: supplies the username or account string. |
| `//__TARGET_IP__/` | Target path | SMB network path to the target server and share. |


Inside the smbclient prompt, useful commands include:

~~~text
ls
pwd
cd directory
get filename
recurse ON
prompt OFF
mget *
quit
~~~

Use recursive downloads only when authorised and useful. Check file sizes and hashes locally. A visible share is not necessarily readable, and a readable share is not necessarily writable.

## 3. NetExec

NetExec (command name: nxc) can test authentication and enumerate SMB information:

~~~bash
# Share enumeration with a supplied account
# Check SMB information, authentication or share access on the target.
nxc smb __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__' --shares

# User enumeration when the server and account permissions allow it
# Check SMB information, authentication or share access on the target.
nxc smb __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__' --users

# Local/domain information
# Check SMB information, authentication or share access on the target.
nxc smb __TARGET_IP__ -u __USERNAME__ -p '__PASSWORD__'
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `nxc` | Command/tool | NetExec. Runs the selected network protocol module against a target. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `__USERNAME__` | Placeholder | Account name to use. |
| `__PASSWORD__` | Placeholder | Password for that account. Do not put real passwords in public notes or shell history. |
| `-u` | Flag/option | NetExec: supplies the username. |
| `-p` | Flag/option | NetExec: supplies the account password. |
| `--shares` | Flag/option | NetExec: requests SMB share enumeration. |
| `--users` | Flag/option | NetExec: requests user enumeration if the server permits it. |


Quote passwords containing shell metacharacters. Avoid uncontrolled password spraying: first understand scope, account lockout policy and the potential impact.

## 4. RPC enumeration

Attempt anonymous RPC only when the server permits it:

~~~bash
# Connect to the target's RPC service.
rpcclient -U '' -N __TARGET_IP__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `rpcclient` | Command/tool | Connects to a server's MS-RPC services. |
| `__TARGET_IP__` | Placeholder | IP address of the target machine. |
| `-U` | Flag/option | smbclient/rpcclient: supplies the username or account string. |
| `-N` | Flag/option | smbclient/rpcclient: does not prompt for a password; commonly used for an anonymous/null-session test. |


Useful rpcclient commands after a session is established:

~~~text
srvinfo
enumdomains
querydominfo
netshareenumall
enumdomusers
enumdomgroups
queryuser RID
querygroup RID
quit
~~~

Anonymous RPC restrictions vary. Empty output or access denied does not prove that no users or shares exist.

## 5. Windows-side share checks

On a Windows host with suitable permissions:

~~~cmd
REM Run this command for the check described in this section.
net share
~~~

PowerShell:

~~~powershell
# Run this command for the check described in this section.
Get-SmbShare
# Run this command for the check described in this section.
Get-SmbShareAccess -Name __SHARE_NAME__
~~~

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `__SHARE_NAME__` | Placeholder | Name of the SMB share. |


For a remote share, test the actual path with the account being assessed. Distinguish share permissions from NTFS ACLs; effective access is constrained by both.

## 6. SMB observations and follow-up

| Finding | Follow-up |
|---|---|
| Anonymous listing succeeds | Test each interesting share individually |
| Guest access succeeds | Determine the mapped security context and actual permissions |
| Readable share | Search for scripts, deployment files, backups and documentation |
| Writable share | Determine who consumes files from it and whether a safe, authorised test is possible |
| SMB signing is not required | Record the condition; assess relay feasibility separately rather than assuming it |
| SMB1 is enabled | Record the legacy protocol exposure and investigate whether it is actually necessary |
| Domain name or computer name discovered | Use it to guide DNS, LDAP and AD enumeration |

## 7. Common mistakes

- Confusing an empty username/password null session with the literal account named anonymous.
- Assuming that successful share enumeration grants access to every share.
- Assuming that SMB signing not required automatically means a relay attack will work.
- Forgetting to inspect file contents and metadata after downloading an accessible share.
- Treating NetBIOS names as guaranteed DNS domain names.
- Exposing passwords in command history or public notes.

## References

- [HTB Academy - Attacking Common Services](https://academy.hackthebox.com/course/preview/attacking-common-services/the-concept-of-attacks)
- [Microsoft - Server Message Block overview](https://learn.microsoft.com/en-us/windows-server/storage/file-server/file-server-smb-overview)
- [Samba smbclient manual](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html)
- [NetExec documentation](https://www.netexec.wiki/)
