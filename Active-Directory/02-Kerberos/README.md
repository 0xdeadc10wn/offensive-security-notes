# Kerberos in Active Directory

Kerberos deserves its own section because several Active Directory techniques use its tickets, keys and delegation features. This folder is organised as a learning path: understand the protocol first, then study one attack at a time.

## Start here

1. [Kerberos Fundamentals](./01-Kerberos-Fundamentals.md): understand the KDC, TGT, TGS, SPNs, pre-authentication and normal ticket flow.
2. [AS-REP Roasting](./02-AS-REP-Roasting.md): identify accounts that do not require pre-authentication and audit returned material offline.
3. [Kerberoasting](./03-Kerberoasting.md): request service tickets for SPN-bearing accounts and audit the ticket material offline.
4. [Pass-the-Ticket](./04-Pass-the-Ticket.md): reuse an already obtained Kerberos ticket.
5. [Overpass-the-Hash / Pass-the-Key](./05-Overpass-the-Hash.md): use account key material to obtain a Kerberos TGT.
6. [Silver Ticket](./06-Silver-Ticket.md): understand forging a service ticket.
7. [Golden Ticket](./07-Golden-Ticket.md): understand forging a TGT.
8. [Kerberos Delegation Abuse](./08-Kerberos-Delegation-Abuse.md): identify and assess unconstrained, constrained and resource-based constrained delegation.

## Quick attack selector

| Evidence or prerequisite | Guide |
|---|---|
| Candidate username and account may not require pre-authentication | [AS-REP Roasting](./02-AS-REP-Roasting.md) |
| Valid domain credentials and SPN-bearing accounts | [Kerberoasting](./03-Kerberoasting.md) |
| Existing usable Kerberos ticket or cache | [Pass-the-Ticket](./04-Pass-the-Ticket.md) |
| Account NT hash or Kerberos key material | [Overpass-the-Hash](./05-Overpass-the-Hash.md) |
| Relevant service-account key and service details | [Silver Ticket](./06-Silver-Ticket.md) |
| KRBTGT account secret and domain details | [Golden Ticket](./07-Golden-Ticket.md) |
| Delegation settings or delegation permissions found | [Delegation Abuse](./08-Kerberos-Delegation-Abuse.md) |

These prerequisites are not interchangeable. An SPN is a lead for Kerberoasting, not proof of a weak password. A valid username may be enough to check the AS-REP condition, but Kerberoasting normally requires valid domain credentials.

## The ticket flow

~~~text
Client                         Domain Controller (KDC)
  |                                      |
  |---- AS-REQ ------------------------->|  Initial authentication request
  |<--- AS-REP containing TGT -----------|  Ticket-Granting Ticket issued
  |                                      |
  |---- TGS-REQ for an SPN ------------>|  Request a ticket for a service
  |<--- TGS-REP containing TGS ----------|  Service ticket issued
  |                                      |
  |---- Present TGS to service -------->|  Authenticate to that service
~~~

See [Kerberos Fundamentals](./01-Kerberos-Fundamentals.md) for the messages and where the attacks fit.

## Ports are not attack names

Kerberos normally uses TCP/UDP 88 to communicate with the KDC on a Domain Controller. That does not mean every Kerberos technique has its own port.

| Port / service | Why it matters |
|---|---|
| TCP/UDP 88 | Kerberos authentication and ticket exchanges with the KDC |
| TCP/UDP 464 | Kerberos password change and set-password operations |
| TCP 445 | SMB service, which may accept Kerberos authentication |
| TCP 1433 | Common MSSQL service port, which may accept Kerberos authentication |
| TCP 80/443 | HTTP/HTTPS services that may use Kerberos-based Windows authentication |

The target service still uses its own port. For example, a Kerberos ticket can authenticate to SMB over TCP 445.

## Where to start in an assessment

- Start with [Discovery and Enumeration](../01-Discovery-and-Enumeration.md) to identify the Domain Controller, DNS FQDN, services and account information.
- Do not guess the domain FQDN. Confirm it before building Kerberos commands.
- Do not run every technique just because port 88 is open. Match each technique to the evidence and its prerequisites.
- Authentication does not automatically mean authorization.
- Keep passwords, hashes, tickets and other secrets out of public notes.

## Scope boundaries

- **Pass-the-Hash** is primarily an NTLM technique. Its guide remains in [Hash and Ticket Attacks](../Attacks/Hash-and-Ticket-Attacks/Pass-the-Hash.md).
- **DCSync** abuses directory replication permissions. It is not a Kerberos ticket attack, so it remains in [Credential Attacks](../Attacks/Credential-Attacks/DCSync.md).
- These guides do not replace the broader [AD Decision Guide](../AD-Decision-Guide.md).

## Command conventions

Replace every value written as __LIKE_THIS__ with a confirmed lab value. See the shared [Command and Placeholder Style Guide](../../COMMAND-STYLE.md).

For Windows-side tasks, the guides show both PowerShell and CMD.exe forms whenever both shells support the same operation. If no genuine CMD equivalent exists, that limitation is stated.

All examples are for authorised labs and assessments. Tool options can vary by version; check the installed tool's help when an option is unavailable.
