# Pass-the-Ticket (PtT)

## Objective

Use an already obtained Kerberos ticket to authenticate to a service without entering the account password again.

## 1. How it works

A Kerberos ticket is a credential that can be presented during authentication.

- A **TGT** is used to request service tickets from the KDC.
- A **TGS/service ticket** is intended for a particular service principal.
- Pass-the-Ticket means loading or reusing a ticket that already exists, rather than recovering the account password or creating a ticket from a secret.

A ticket is not a universal password. Its realm, service identity, validity period and authorization data matter.

## 2. Prerequisites

- A ticket obtained within the authorised lab, commonly a Windows KRB-CRED/Kirbi ticket or a Linux Kerberos credential cache (ccache).
- Ticket must be valid and not expired or revoked by the environment.
- Correct domain/realm and service hostname/SPN.
- Network reachability to the target service.
- The represented identity must have permission to access the requested resource.

You do not need the account's plaintext password if you already have a usable ticket.

## 3. Identify the ticket you have

### Linux / Kali

~~~bash
# Display tickets in the current Kerberos cache.
klist
~~~

If you have a ccache file, inspect it directly:

~~~bash
# Read the specified Kerberos credential cache.
klist -c __TICKET_CACHE__
~~~

Look for the client principal, realm, service principal, start time and expiry time.

### Windows, PowerShell

~~~powershell
# Display Kerberos tickets in the current logon session.
klist
~~~

### Windows, CMD.exe

~~~cmd
REM Display Kerberos tickets in the current logon session.
klist
~~~

The Windows klist utility is available from both shells. It shows tickets in the current logon session, not automatically every ticket on the computer.

## 4. Use a Linux ccache with Impacket

First point Kerberos-aware tools at the ticket cache.

~~~bash
# Set the cache file used by Kerberos-aware tools in this shell.
export KRB5CCNAME=__TICKET_CACHE__

# Confirm which tickets are available in that cache.
klist

# Connect to the target SMB service using Kerberos authentication.
impacket-smbclient '__DOMAIN_FQDN__/__USERNAME__@__TARGET_HOST__' -k -no-pass
~~~

### Command breakdown

| Part | Type | Meaning |
|---|---|---|
| KRB5CCNAME | Environment variable | Tells Kerberos-aware tools which credential cache to use |
| __TICKET_CACHE__ | Placeholder | Path to the existing ccache file |
| impacket-smbclient | Tool | Impacket SMB client |
| __DOMAIN_FQDN__/__USERNAME__@__TARGET_HOST__ | Target argument | Realm/user context and target SMB hostname |
| -k | Flag | Use Kerberos authentication |
| -no-pass | Flag | Do not prompt for a password |

Use the hostname that matches the ticket's service identity where possible. Kerberos authentication can fail when a service is accessed through an IP address that does not match the SPN in the ticket.

## 5. Load a ticket on Windows with Rubeus

A Windows Kerberos ticket in Kirbi/KRB-CRED form can be injected into the current logon session with Rubeus.

**PowerShell**

~~~powershell
# Display tickets Rubeus can identify in the current logon context.
.\Rubeus.exe triage

# Load the supplied base64-encoded ticket into the current logon session.
.\Rubeus.exe ptt /ticket:__BASE64_TICKET__
~~~

**CMD.exe**

~~~cmd
REM Display tickets Rubeus can identify in the current logon context.
Rubeus.exe triage

REM Load the supplied base64-encoded ticket into the current logon session.
Rubeus.exe ptt /ticket:__BASE64_TICKET__
~~~

Verify the current session afterwards:

**PowerShell**

~~~powershell
# Confirm the ticket is visible in the current Windows logon session.
klist
~~~

**CMD.exe**

~~~cmd
REM Confirm the ticket is visible in the current Windows logon session.
klist
~~~

The Rubeus ptt action accepts a ticket blob in the format expected by that build. Do not paste a raw ccache file where a base64 Kirbi ticket is expected. Rubeus can also dump tickets from accessible logon sessions, but access to other sessions may require elevated privileges.

## 6. Authentication is not authorization

A successful Kerberos authentication proves that the service accepted the ticket. It does not prove that the account can read every share, execute commands or administer the host.

For SMB, enumerate the shares and verify access. For another protocol, check the permissions of that service separately.

## 7. Common problems

| Symptom | Checks |
|---|---|
| No ticket appears | Confirm the correct cache/session and ticket format |
| Ticket is expired | Check validity times with klist and obtain a new authorised ticket |
| Server principal not found | Check hostname, realm and the service SPN |
| KDC cannot be located | Check DNS and Domain Controller reachability |
| Authentication succeeds but access is denied | The account may not have permission to the resource |
| Windows ticket is not visible in the expected session | Confirm the logon session into which the ticket was injected |

## OSCP notes

Keep these separate in your notes:
- Ticket type: TGT or service ticket.
- Client principal and realm.
- Target service/SPN.
- Ticket validity period.
- Service authorization result.

Pass-the-Ticket reuses ticket material. It does not crack a password and does not require an NT hash if a usable ticket is already available.

## References

- [Microsoft - Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [MIT Kerberos - klist](https://web.mit.edu/kerberos/krb5-latest/doc/user/user_commands/klist.html)
- [Rubeus](https://github.com/GhostPack/Rubeus)
- [Impacket](https://github.com/fortra/impacket)
