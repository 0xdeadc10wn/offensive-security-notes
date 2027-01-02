# Kerberos Fundamentals

## Objective

Understand how Kerberos authenticates a domain identity using tickets. This is the foundation for AS-REP Roasting, Kerberoasting, ticket reuse, ticket forging and delegation abuse.

Open this guide after [general discovery](../01-Discovery-and-Enumeration.md) has identified an Active Directory environment. It is not a replacement for initial port scanning or domain discovery.

## 1. The main components

| Term | Meaning |
|---|---|
| KDC | Key Distribution Center. The Kerberos service that issues tickets. In Active Directory, it runs on a Domain Controller. |
| AS | Authentication Service. The KDC component involved in the first ticket exchange. |
| TGS | Ticket-Granting Service. The KDC component that issues tickets for particular services. |
| TGT | Ticket-Granting Ticket. A ticket used to request other Kerberos tickets. |
| TGS ticket / service ticket | A ticket intended for a particular service, identified by an SPN. |
| SPN | Service Principal Name. Identifies a service instance and is registered on the AD account used by that service. |
| Pre-authentication | The normal preliminary proof that a client knows its Kerberos key before the KDC returns the normal AS response. |
| Service account | An AD user or managed account under which a service runs. |
| PAC | Privilege Attribute Certificate. Kerberos authorization data that can carry identity and group information. |

## 2. Normal Kerberos ticket flow

~~~text
Client                         Domain Controller (KDC)
  |                                      |
  |---- AS-REQ ------------------------->|  Request initial authentication
  |<--- AS-REP containing TGT -----------|  Receive a Ticket-Granting Ticket
  |                                      |
  |---- TGS-REQ for an SPN ------------>|  Ask for a ticket to one service
  |<--- TGS-REP containing TGS ----------|  Receive the service ticket
  |                                      |
  |---- AP-REQ with TGS ---------------->|  Present ticket to the target service
  |<--- Service response ---------------|  Service allows or denies the request
~~~

### Step 1: AS exchange

The client asks the KDC for initial authentication. In the normal configuration, the client performs pre-authentication to prove knowledge of the account's password-derived key. The KDC then returns an AS-REP containing a TGT and related encrypted data.

The TGT is not a ticket to every service. It is used to ask the KDC for service tickets.

### Step 2: TGS exchange

When the client wants to access a service, it sends a TGS-REQ identifying the service through its SPN. The KDC returns a TGS-REP containing a ticket for that service.

### Step 3: Service authentication

The client presents the service ticket to the target service in an AP-REQ. The service checks the ticket and identity/authorization information. The service still decides what the identity is permitted to do.

**Authentication answers “Who are you?” Authorization answers “What are you allowed to access?”** A valid ticket does not automatically grant administrator rights.

## 3. What is an SPN?

An SPN identifies a service instance. It is registered on the AD account that the service runs under.

Example:

~~~text
MSSQLSvc/sql01.corp.example.local:1433
~~~

This identifies an MSSQL service on sql01.corp.example.local using port 1433.

An SPN enumeration result might look like:

~~~text
ServicePrincipalName                          Name
-------------------------------------------------------
MSSQLSvc/sql01.corp.example.local:1433        svc_sql
HTTP/web01.corp.example.local                 svc_web
~~~

This tells you that svc_sql and svc_web are the accounts associated with those SPNs.

It does **not** prove that:
- The account can log in interactively.
- The account has administrative rights.
- The service-account password is weak.
- The target service is reachable from your machine.

An SPN is evidence to investigate, not proof of a vulnerability.

## 4. What is pre-authentication?

Pre-authentication is normally required before the KDC returns the normal AS response. It helps prevent an unauthenticated party from requesting useful AS-REP material for arbitrary usernames.

An AD account can be configured with **Do not require Kerberos preauthentication**. If you know the username of such an account, you may be able to request AS-REP material and audit it offline.

That condition is the basis of [AS-REP Roasting](./02-AS-REP-Roasting.md).

## 5. Where the attacks fit

| Technique | Kerberos stage or feature | What the attacker needs |
|---|---|---|
| AS-REP Roasting | Initial AS exchange | Candidate username for an account without pre-authentication |
| Kerberoasting | TGS exchange | Valid domain credentials and an SPN-bearing account |
| Pass-the-Ticket | Ticket use | An existing usable ticket |
| Overpass-the-Hash / Pass-the-Key | Initial Kerberos authentication | Suitable account key material, commonly an NT hash used as an RC4 key |
| Silver Ticket | Service-ticket use | Relevant service-account key and service details |
| Golden Ticket | TGT use | KRBTGT account secret and domain details |
| Delegation abuse | S4U / delegation behaviour | Delegation configuration and the identity or permissions needed to abuse it |

These techniques do not all exploit the same weakness. Some target account configuration, some reuse tickets, some forge tickets and some abuse how services are trusted to act for users.

## 6. Kerberos ports versus target-service ports

Kerberos normally communicates with the KDC over TCP/UDP 88. TCP/UDP 464 is used for Kerberos password change/set-password operations.

The service being accessed keeps its own port:

| Service | Common port | How Kerberos relates |
|---|---:|---|
| KDC on a Domain Controller | TCP/UDP 88 | Issues and processes Kerberos tickets |
| SMB | TCP 445 | Can accept Kerberos authentication for an SMB service |
| MSSQL | TCP 1433 | Can accept Kerberos authentication for a SQL service |
| HTTP / HTTPS | TCP 80 / 443 | May use SPN-based Kerberos authentication, depending on configuration |

Do not say “Silver Ticket runs on port 88” as a blanket rule. A Silver Ticket is a forged service ticket presented to the target service, which may be SMB, HTTP, MSSQL or another service. A Golden Ticket is a forged TGT commonly used to request service tickets from the KDC.

The technique is about ticket type and trust, not a unique port number.

## 7. Understand the key distinctions

### AS-REP Roasting vs Kerberoasting

- AS-REP Roasting targets an account that does not require pre-authentication. It concerns the initial AS exchange.
- Kerberoasting targets an SPN-bearing account. A valid domain user requests a service ticket, then the returned material is audited offline.
- The two conditions are independent. A domain can have both types of exposure.

### Pass-the-Ticket vs Overpass-the-Hash

- Pass-the-Ticket reuses a Kerberos ticket that already exists.
- Overpass-the-Hash starts with key material such as an NT hash and uses it to obtain a Kerberos ticket.
- Ordinary Pass-the-Hash is an NTLM technique, not the same as Overpass-the-Hash.

### Silver Ticket vs Golden Ticket

- Silver Ticket: forged TGS/service ticket for a particular service.
- Golden Ticket: forged TGT for the domain.
- Silver Ticket requires the target service account's key. Golden Ticket requires the KRBTGT account secret.
- Neither is a routine first step after discovering port 88.

## 8. Time and name resolution matter

Kerberos tickets contain time information and identify principals using names such as realms and SPNs.

Common causes of failure:
- Client and domain clocks are too far apart.
- The domain FQDN is wrong.
- The service is accessed by IP address even though the ticket is for a hostname/SPN.
- The SPN does not match the service being accessed.
- The ticket is expired or not yet valid.

Discover the domain FQDN rather than guessing it. Follow [01 - Discovery and Enumeration](../01-Discovery-and-Enumeration.md#1a-identify-the-domain-when-the-fqdn-is-unknown).

## 9. What to remember during a lab

1. Identify the Domain Controller and confirmed DNS FQDN.
2. Record usernames, credentials, SPNs and ticket material separately.
3. Match each finding to the prerequisite table in this folder.
4. Check the account and service context before assuming access.
5. Verify whether a result proves authentication, authorization or neither.

## References

- [Microsoft - Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
- [Microsoft - Kerberos delegation overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)
- [MITRE ATT&CK - Steal or Forge Kerberos Tickets](https://attack.mitre.org/techniques/T1558/)
