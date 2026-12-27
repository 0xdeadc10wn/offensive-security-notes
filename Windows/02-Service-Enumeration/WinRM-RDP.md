# WinRM and RDP Enumeration

## Objective

Determine whether discovered or supplied credentials can be used for remote Windows management or interactive desktop access. These services are often useful after credentials are found elsewhere.

## 1. WinRM

Common ports:
- TCP/5985: WinRM over HTTP.
- TCP/5986: WinRM over HTTPS.

Confirm the ports and service behaviour:

~~~bash
nmap -Pn -sV -p5985,5986 TARGET
~~~

Check reachability from Kali:

~~~bash
nc -vz TARGET 5985
nc -vz TARGET 5986
~~~

A reachable port does not prove that a particular account is authorised to create a remote session.

With NetExec:

~~~bash
nxc winrm TARGET -u USER -p 'PASSWORD'
~~~

With Evil-WinRM, when the account is authorised for remote management:

~~~bash
evil-winrm -i TARGET -u USER -p 'PASSWORD'
~~~

Quote passwords containing shell metacharacters. Avoid placing real credentials in shell history. Use the tool's supported prompt or secret-handling option when available.

## 2. RDP

The common port is TCP/3389.

~~~bash
nmap -Pn -sV -p3389 --script rdp-enum-encryption,rdp-ntlm-info TARGET
~~~

If authorised credentials are available, a Linux client such as FreeRDP can be used:

~~~bash
xfreerdp /v:TARGET /u:USER /cert:ignore
~~~

Supply the password interactively when prompted. The exact FreeRDP options can vary by version; check xfreerdp /help.

## 3. Credential validation

When valid credentials are discovered:
1. Identify whether they are local or domain credentials.
2. Confirm the correct username format, such as USER, HOST/USER or DOMAIN/USER.
3. Test only relevant, in-scope services.
4. Record whether authentication succeeded and what level of access was obtained.
5. Do not assume that success on SMB means the account is permitted to use RDP or WinRM.

Avoid uncontrolled password spraying. Understand account lockout policy and engagement scope before any multi-account authentication testing.

## 4. Interpret the result

| Result | Meaning / next step |
|---|---|
| TCP port closed | Service is not listening on that path or port |
| TCP port open | Continue with protocol negotiation and authentication checks |
| Authentication succeeds but shell denied | Account may lack WinRM remote-management rights |
| RDP credentials rejected | Check domain/local username format, NLA and account logon rights |
| WinRM session obtained | Begin post-compromise enumeration; identify the effective Windows identity |
| RDP session obtained | Enumerate the interactive environment and current user context |

## References

- [Microsoft WinRM installation and configuration](https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management)
- [Microsoft Remote Desktop Services](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/remote-desktop-services-overview)
- [Evil-WinRM](https://github.com/Hackplayers/evil-winrm)
- [FreeRDP](https://www.freerdp.com/)
