# Overpass-the-Hash / Pass-the-Key

## Objective

Use an account's NT hash or another supported Kerberos key to obtain a Kerberos ticket, then authenticate to a service with Kerberos.

## 1. How it works

An NT hash can be used as the RC4-HMAC Kerberos key for an account when that encryption type is supported and accepted by the domain.

Overpass-the-Hash uses that key material to perform Kerberos authentication and obtain a TGT. The resulting ticket can then be used with Kerberos-aware tools.

This differs from ordinary Pass-the-Hash:

| Technique | Authentication path |
|---|---|
| Pass-the-Hash | Uses an NT hash in an NTLM authentication flow |
| Overpass-the-Hash | Uses key material to obtain a Kerberos ticket from the KDC |
| Pass-the-Ticket | Reuses an existing Kerberos ticket |

A NetNTLMv1/v2 challenge-response capture is not the same thing as an NT hash and cannot simply be supplied as one.

## 2. Prerequisites

- A valid domain account name.
- Its NT hash or suitable Kerberos key material, obtained in the authorised lab.
- Confirmed domain FQDN and Domain Controller.
- Network reachability to the KDC, normally TCP/UDP 88.
- Correct time and DNS/hostname resolution.
- A target service that accepts Kerberos and grants the account the required permissions.

A hash does not automatically mean that the account is privileged.

## 3. Request a TGT on Kali/Linux with Impacket

~~~bash
# Request a TGT using the account's NT hash as the RC4 key.
impacket-getTGT '__DOMAIN_FQDN__/__USERNAME__' -hashes ':__NT_HASH__' -dc-ip __DC_IP__
~~~

Impacket saves the ticket cache using the account name, commonly as USERNAME.ccache.

Point Kerberos-aware tools at the generated cache and verify it:

~~~bash
# Use the ccache file created by getTGT.py.
export KRB5CCNAME=__TICKET_CACHE__

# Inspect the TGT in the selected cache.
klist

# Use the ticket to authenticate to an in-scope SMB service.
impacket-smbclient '__DOMAIN_FQDN__/__USERNAME__@__TARGET_HOST__' -k -no-pass
~~~

### Command breakdown

| Part | Type | Meaning |
|---|---|---|
| impacket-getTGT | Tool | Requests a Kerberos TGT and saves it as a ccache file |
| __DOMAIN_FQDN__/__USERNAME__ | Target argument | Domain and account whose key material is being used |
| -hashes | Flag | Supplies LM:NT hash material |
| :__NT_HASH__ | Argument value | Empty LM hash field, followed by the NT hash |
| -dc-ip | Flag | Selects the Domain Controller IP |
| KRB5CCNAME | Environment variable | Selects the ticket cache for later Kerberos tools |
| -k | Flag | Tells Impacket to use Kerberos |
| -no-pass | Flag | Does not prompt for a password |

The command shows an empty LM hash before the colon. Replace only the NT hash placeholder.

## 4. Windows alternative: Rubeus

Rubeus can request a TGT using the NT hash as an RC4 key and inject the ticket into the current logon session.

**PowerShell**

~~~powershell
# Request a TGT with the account's NT hash and inject it into the current session.
.\Rubeus.exe asktgt /user:__USERNAME__ /domain:__DOMAIN_FQDN__ /dc:__DC_HOST__ /rc4:__NT_HASH__ /ptt
~~~

**CMD.exe**

~~~cmd
REM Request a TGT with the account's NT hash and inject it into the current session.
Rubeus.exe asktgt /user:__USERNAME__ /domain:__DOMAIN_FQDN__ /dc:__DC_HOST__ /rc4:__NT_HASH__ /ptt
~~~

| Part | Type | Meaning |
|---|---|---|
| asktgt | Rubeus action | Requests a Ticket-Granting Ticket |
| /user | Option | Domain account name |
| /domain | Option | DNS domain FQDN |
| /dc | Option | Domain Controller hostname |
| /rc4 | Option | Supplies the NT hash as the RC4-HMAC key |
| /ptt | Option | Injects the returned ticket into the current logon session |

Verify the result from either shell:

~~~cmd
REM List Kerberos tickets in the current logon session.
klist
~~~

If the domain does not accept RC4, the request may fail even when the hash is correct. Where available and accepted, an AES Kerberos key can be used with the Rubeus AES option instead. Do not assume every domain or account supports the same encryption types.

## 5. What success looks like

- The TGT request completes without an authentication error.
- Impacket creates a ccache file, or Rubeus reports successful ticket injection.
- The ticket is visible in klist.
- A Kerberos-aware client can request or present a service ticket for a reachable service.

A successful TGT request still does not prove that the user has access to SMB, WinRM, MSSQL or another service. Check the service permissions separately.

## 6. Common problems

| Symptom | Checks |
|---|---|
| KDC cannot be found | Confirm domain FQDN, DC address, DNS and reachability |
| Pre-authentication or integrity error | Confirm the hash/key, account and encryption type |
| RC4 not accepted | Check domain encryption policy and whether an AES key is available |
| Ticket is not visible | Check the selected ccache or Windows logon session |
| Service authentication fails | Check service hostname/SPN, ticket expiry and target permissions |
| Password works but hash does not | Verify that the value is an NT hash, not a NetNTLM challenge-response capture |

## OSCP notes

The key idea is the transition from hash/key material to a Kerberos TGT. Do not confuse this with reusing an existing ticket, which is Pass-the-Ticket, or with classic NTLM Pass-the-Hash.

## References

- [Impacket - getTGT.py](https://github.com/fortra/impacket/blob/master/examples/getTGT.py)
- [Rubeus](https://github.com/GhostPack/Rubeus)
- [Microsoft - Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview)
