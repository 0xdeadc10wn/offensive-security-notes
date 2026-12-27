# SMB and MS-RPC Enumeration

## Objective

Discover exposed SMB shares, identify authentication behaviour, determine which data is readable or writable, and collect useful host or domain information from SMB/RPC.

## 1. Confirm SMB

From Kali/Linux:

~~~bash
nmap -Pn -p 139,445 -sV --script smb-protocols,smb-security-mode,smb-os-discovery TARGET
~~~

Useful observations include supported SMB dialects, signing configuration and limited host/domain metadata. Do not enable SMBv1 on your attack machine or target merely because an old script suggests it.

## 2. Enumerate shares

Try an anonymous/null-session listing when permitted:

~~~bash
smbclient -L //TARGET -N -U '%'
~~~

A named anonymous account is a different test:

~~~bash
smbclient -L //TARGET -U anonymous
~~~

For known credentials, use an interactive password prompt rather than placing a real password in shell history:

~~~bash
smbclient -L //TARGET -U 'DOMAIN/USER'
~~~

If a share is listed, test access to that share separately:

~~~bash
smbclient //TARGET/SHARE -N -U '%' 
~~~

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
nxc smb TARGET -u USER -p 'PASSWORD' --shares

# User enumeration when the server and account permissions allow it
nxc smb TARGET -u USER -p 'PASSWORD' --users

# Local/domain information
nxc smb TARGET -u USER -p 'PASSWORD'
~~~

Quote passwords containing shell metacharacters. Avoid uncontrolled password spraying: first understand scope, account lockout policy and the potential impact.

## 4. RPC enumeration

Attempt anonymous RPC only when the server permits it:

~~~bash
rpcclient -U '' -N TARGET
~~~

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
net share
~~~

PowerShell:

~~~powershell
Get-SmbShare
Get-SmbShareAccess -Name SHARE
~~~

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
