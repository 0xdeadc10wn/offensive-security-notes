# Pass-the-Ticket (PtT)

## Objective
Use an already obtained Kerberos ticket cache to authenticate to a service without re-entering the account password.

## Minimal theory
Kerberos tickets are bearer credentials for a particular realm/service and validity period. A TGT can request service tickets; a TGS is normally scoped to a specific service principal.

## Prerequisites
- A valid ticket cache obtained within the authorised lab.
- Correct realm, hostname and service SPN.
- Clock and DNS configured correctly.

## Execution

**Kali / Linux**
```bash
# Inspect tickets in a cache.
klist
# Point Kerberos tools at the supplied cache.
export KRB5CCNAME=__TICKET_CACHE__
# Use the cached ticket for SMB authentication.
impacket-smbclient '__DOMAIN_FQDN__/__USERNAME__'@__TARGET_HOST__ -k -no-pass
```

**Alternative: NetExec**
```bash
# Use Kerberos authentication with the selected ccache.
KRB5CCNAME=__TICKET_CACHE__ nxc smb __TARGET_HOST__ -u '__USERNAME__' -d '__DOMAIN_FQDN__' -k
```

## Command breakdown
- `klist`: lists cached Kerberos tickets and their validity.
- `KRB5CCNAME`: selects the ccache file.
- `-k`: use Kerberos rather than NTLM.
- `-no-pass`: do not prompt for a password.
- `__TARGET_HOST__`: use the service hostname matching the SPN where possible.

## Verification
Check that the ticket is present, unexpired and for the intended realm/service. A TGT alone does not guarantee access to every service; the account still needs permissions.

## Troubleshooting
- **KRB_AP_ERR_TKT_EXPIRED**: ticket expired; obtain a fresh authorised ticket.
- **Server not found in Kerberos database**: SPN or hostname mismatch.
- **No credentials cache**: verify KRB5CCNAME and file permissions.
- **Access denied**: ticket authentication succeeded but the account lacks the requested resource permission.

## OSCP notes
Understand TGT vs TGS, ticket lifetime, SPNs and cache handling. Do not treat a ticket as a universal password.

## References
- https://web.mit.edu/kerberos/krb5-latest/doc/user/user_commands/klist.html
- https://github.com/fortra/impacket
