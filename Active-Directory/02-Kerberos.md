# Kerberos in Active Directory

## Objective

Understand how Kerberos authentication works in a Windows domain, recognise the accounts and configurations relevant to common Kerberos assessments, and distinguish AS-REP roasting from Kerberoasting.

## 1. Core concepts

Kerberos is ticket-based network authentication. In a typical AD domain:
- The Key Distribution Center (KDC) runs on a Domain Controller.
- The Authentication Service issues Ticket-Granting Tickets (TGTs).
- The Ticket-Granting Service issues service tickets (TGSs) for services.
- Service Principal Names (SPNs) associate a service instance with an account.
- Tickets are protected using keys derived from account secrets.

Common Kerberos ports include TCP/UDP 88. Time synchronisation matters because excessive clock skew can cause ticket validation failures.

## 2. Identify Kerberos and domain context

~~~bash
nmap -Pn -sV -p88,464 DC_IP
dig @DC_IP _kerberos._tcp.DOMAIN SRV
~~~

On Windows:

~~~cmd
echo %USERDOMAIN%
echo %LOGONSERVER%
nltest /dsgetdc:DOMAIN
w32tm /query /status
~~~

## 3. SPNs and Kerberoasting

A Service Principal Name identifies a service instance. A domain account with one or more SPNs may be eligible for a service-ticket request by an authenticated domain user.

The returned service-ticket material can be assessed offline. The risk depends heavily on the account's password strength, encryption type and operational controls. An SPN is not itself proof of a weak password.

With Impacket, a common lab command is:

~~~bash
impacket-GetUserSPNs 'DOMAIN/USER:PASSWORD' -dc-ip DC_IP -request
~~~

The script may also be named GetUserSPNs.py depending on the installation. Use its help output to confirm syntax.

With Rubeus in an authorised Windows lab, the kerberoast operation can request and format service-ticket material. Options vary by version; check the binary's help.

When a ticket hash is obtained, identify its format before selecting an offline password-auditing mode. Do not assume every returned ticket is the same encryption type.

## 4. AS-REP roasting

Kerberos pre-authentication normally requires a client to prove knowledge of its key before the KDC returns an AS response. If an account is configured not to require pre-authentication, an unauthenticated requester who knows the account name may be able to obtain material for offline password auditing.

With Impacket:

~~~bash
impacket-GetNPUsers 'DOMAIN/' -usersfile users.txt -dc-ip DC_IP -format hashcat -no-pass
~~~

Use the tool's help to confirm options for the installed version. The test requires a valid target account name; it does not mean arbitrary usernames will return useful data.

## 5. Distinguish the two techniques

| Property | AS-REP roasting | Kerberoasting |
|---|---|---|
| Account condition | Pre-authentication not required | Account has an SPN |
| Authentication needed | No valid domain credential is required to request for a known username | Usually requires an authenticated domain principal |
| Material returned | AS-REP response material | Service-ticket material |
| Main password target | User account password | Service account password |
| Main defensive control | Require Kerberos pre-authentication | Strong random service-account passwords; prefer gMSA where appropriate |

## 6. Common failure causes

- Wrong domain name or username.
- Incorrect DC address or DNS configuration.
- Clock skew.
- Account not configured for the relevant condition.
- SPN belongs to a different account than expected.
- Ticket encryption/format mismatch during offline auditing.
- Tool syntax differs between packaged versions.
- Network path blocks Kerberos traffic.

## 7. Defensive interpretation

- Require pre-authentication for normal user accounts.
- Use long, unique service-account passwords or group Managed Service Accounts.
- Minimise privileged group membership for service identities.
- Monitor unusual ticket-request patterns and account configuration changes.
- Avoid using human-managed passwords for long-lived service identities.

## References

- [Microsoft - Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [HTB Academy - Active Directory Enumeration & Attacks](https://academy.hackthebox.com/course/preview/active-directory-enumeration--attacks/introduction-to-active-directory-enumeration--attacks)
- [Impacket](https://github.com/fortra/impacket)
- [Rubeus](https://github.com/GhostPack/Rubeus)
