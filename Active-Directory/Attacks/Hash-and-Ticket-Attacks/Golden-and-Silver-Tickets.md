# Golden Ticket and Silver Ticket (Recognition Guide)

## Objective
Understand forged Kerberos ticket concepts and recognise the exceptional prerequisites. These are additional/advanced topics, not routine OSCP first-line techniques.

## Minimal theory
- **Golden Ticket**: forged TGT, generally requiring the domain's KRBTGT secret and domain SID.
- **Silver Ticket**: forged service ticket, generally requiring the target service account's key and service SPN.
A forged ticket does not automatically bypass every authorization check or service protection.

## Prerequisites
Golden Ticket requires highly privileged access to obtain the KRBTGT key material. Silver Ticket requires the relevant service-account key. These are not techniques available from an ordinary foothold.

## Enumeration / context

```bash
# Identify the domain SID and domain account context with valid credentials.
impacket-lookupsid '__DOMAIN_FQDN__/__USERNAME__:__PASSWORD__'@__DC_HOST__
# Enumerate SPNs to understand service-account mappings.
impacket-GetUserSPNs '__DOMAIN_FQDN__/__USERNAME__:__PASSWORD__' -dc-ip __DC_IP__
```

## Command reference
Ticket-forging syntax is intentionally not included in this OSCP-focused guide. Focus on understanding the required secrets, ticket types, SPN scope, domain SID, time validity and detection.

## Verification concepts
- A TGT is normally used to request service tickets.
- A TGS is associated with a particular service SPN.
- Service authorization still depends on the identity and service-side checks.
- Ticket timestamps and encryption keys must match the target environment.

## Troubleshooting concepts
Common causes of failure include wrong domain SID, wrong KRBTGT/service key, incorrect SPN, encryption-type mismatch, hostname mismatch and clock skew.

## OSCP notes
Know the distinction and prerequisites, but prioritise AS-REP roasting, Kerberoasting, credential discovery, PtH and practical lateral movement first. These forged-ticket techniques are intentionally kept at recognition level.

## References
- https://github.com/fortra/impacket
- https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview
