# Kerberos Delegation Abuse

## Objective

Understand how Active Directory delegation allows one service to act on behalf of a user to another service, and how unsafe delegation settings or permissions can create attack paths.

Delegation is a feature, not automatically a vulnerability. The exact configuration and permissions determine whether an abuse path exists.

## 1. What delegation means

A service sometimes needs to access another service on behalf of the user who connected to it. Kerberos delegation allows this under defined conditions.

The three common forms are:

| Delegation type | What it allows | What to investigate |
|---|---|---|
| Unconstrained delegation | A trusted host may receive forwardable user TGTs and use them for other services | Which computers/users are trusted, who can access the host, and whether privileged users can authenticate there |
| Constrained delegation | A service account or computer is allowed to delegate to specified SPNs | Which SPNs are allowed and whether protocol transition is enabled |
| Resource-based constrained delegation (RBCD) | The target resource controls which principals may delegate to it | Who can modify the target computer's msDS-AllowedToActOnBehalfOfOtherIdentity attribute |

These are not the same configuration. Identify the delegation type before selecting a tool or technique.

## 2. Prerequisites

The requirements depend on the type:

- **Unconstrained:** a host configured for unconstrained delegation, access to that host, and an opportunity for a relevant user's forwardable TGT to be available there. Privileged-user authentication to such a host is particularly sensitive.
- **Constrained:** a principal configured to delegate to one or more SPNs, and control of that principal or suitable credentials/keys. Impersonation also depends on the relevant S4U and protocol-transition conditions.
- **RBCD:** the ability to modify the target resource's delegation security descriptor, plus control of a suitable account/computer principal that can act as the delegating identity.

Do not assume that seeing a delegation attribute means your current account can exploit it.

## 3. Enumerate delegation settings

### Windows, PowerShell

Requires the ActiveDirectory module and sufficient directory permissions.

~~~powershell
# Find computers with unconstrained, protocol-transition or constrained delegation settings.
Get-ADComputer -Filter * -Properties TrustedForDelegation,TrustedToAuthForDelegation,msDS-AllowedToDelegateTo |
    Where-Object {
        $_.TrustedForDelegation -or
        $_.TrustedToAuthForDelegation -or
        $_.'msDS-AllowedToDelegateTo'
    } |
    Select-Object Name, TrustedForDelegation, TrustedToAuthForDelegation, msDS-AllowedToDelegateTo

# Find user accounts with delegation-related settings.
Get-ADUser -Filter * -Properties TrustedForDelegation,TrustedToAuthForDelegation,msDS-AllowedToDelegateTo |
    Where-Object {
        $_.TrustedForDelegation -or
        $_.TrustedToAuthForDelegation -or
        $_.'msDS-AllowedToDelegateTo'
    } |
    Select-Object SamAccountName, TrustedForDelegation, TrustedToAuthForDelegation, msDS-AllowedToDelegateTo

# Identify computer accounts with an RBCD security descriptor configured.
Get-ADComputer -Filter * -Properties msDS-AllowedToActOnBehalfOfOtherIdentity |
    Where-Object { $_.'msDS-AllowedToActOnBehalfOfOtherIdentity' } |
    Select-Object Name, msDS-AllowedToActOnBehalfOfOtherIdentity
~~~

### Windows, CMD.exe

The built-in dsquery utility can search LDAP attributes. These examples find candidate objects; they do not decode every permission in an RBCD security descriptor.

~~~cmd
REM Find computer objects with the unconstrained-delegation userAccountControl bit set.
dsquery * -filter "(&(objectCategory=computer)(userAccountControl:1.2.840.113556.1.4.803:=524288))" -attr distinguishedName

REM Find objects with a constrained-delegation SPN list.
dsquery * -filter "(msDS-AllowedToDelegateTo=*)" -attr sAMAccountName msDS-AllowedToDelegateTo

REM Find computer objects with an RBCD security descriptor attribute present.
dsquery * -filter "(&(objectCategory=computer)(msDS-AllowedToActOnBehalfOfOtherIdentity=*))" -attr distinguishedName
~~~

The LDAP matching rule 1.2.840.113556.1.4.803 performs a bitwise AND. Decimal 524288 is the TRUSTED_FOR_DELEGATION bit. dsquery is part of the Active Directory Domain Services / RSAT tools and may not be installed on a standard Windows workstation. CMD/dsquery can identify candidate objects, but it is not a direct replacement for parsing the RBCD security descriptor and listing its allowed principals. Use PowerShell/AD tools for that detailed permission inspection.

## 4. Unconstrained delegation

### What to look for

An unconstrained-delegation host may receive forwardable TGTs when users authenticate to services on it. If a privileged user authenticates to a compromised or attacker-controlled host configured this way, the user's ticket material may become exposed to an attacker with sufficient access.

### Assessment questions

1. Which computer accounts have TrustedForDelegation enabled?
2. Which users or administrators can log on to those computers?
3. Are privileged or sensitive accounts allowed to delegate?
4. Is the host genuinely required to use unconstrained delegation?
5. Can the setting be removed or restricted without breaking a required service?

Enumeration alone does not prove that a privileged user's TGT is present. Verify the actual host/session context in an authorised lab.

## 5. Constrained delegation

### What to look for

Constrained delegation limits a service account or computer to a configured list of target SPNs. The list is stored in msDS-AllowedToDelegateTo.

Protocol transition (the TRUSTED_TO_AUTH_FOR_DELEGATION setting) can allow a service to obtain a service ticket on behalf of a user through the S4U extensions, subject to the account and target conditions.

Review:
- Delegating account.
- Allowed target SPNs.
- Whether protocol transition is enabled.
- Whether the target service is sensitive.
- Whether the account is protected by delegation restrictions.

### Example assessment with Impacket

When the required constrained-delegation configuration and credentials are confirmed, Impacket getST can request a service ticket on behalf of a user through S4U.

**Kali / Linux**

~~~bash
# Request a service ticket for an impersonated user through a confirmed constrained-delegation path.
impacket-getST -spn __TARGET_SPN__ -impersonate __IMPERSONATED_USER__ '__DOMAIN_FQDN__/__DELEGATION_ACCOUNT__' -dc-ip __DC_IP__
~~~

This command is not a generic test for every account. It only applies when the delegation permissions and S4U requirements are met. The tool normally prompts for the delegating account's password when it is not supplied in the identity argument.

The resulting ticket is usually saved as a ccache file. Inspect it with klist and use it only against the service named by the SPN, subject to that identity's authorization.

## 6. Resource-based constrained delegation (RBCD)

### What to look for

With RBCD, the target resource's security descriptor controls which accounts are permitted to delegate to it. The important attribute is msDS-AllowedToActOnBehalfOfOtherIdentity.

The key question is not simply “Is RBCD configured?” It is:

**Can the principal I control modify the target computer's delegation descriptor, and can I use a suitable account as the delegating identity?**

### Read the configured relationship with Impacket

**Kali / Linux**

~~~bash
# Read the RBCD descriptor configured on the target computer account. Supply its sAMAccountName, commonly with the trailing dollar sign.
impacket-rbcd -delegate-to __TARGET_COMPUTER_ACCOUNT__ -action read '__DOMAIN_FQDN__/__USERNAME__' -dc-ip __DC_IP__
~~~

This reads the configured relationship. It does not prove that the current account can modify it.

### Before considering a write operation

Confirm all of the following:
- The current principal has the necessary write permission on the target computer object or its delegation attribute.
- The delegating account/computer is under your control.
- The target SPN is correct.
- The required domain and account context is known.
- The assessment scope permits modifying directory attributes.

Do not try a write operation merely because the attribute exists. Changing delegation affects directory security and may disrupt services.

## 7. Protected accounts and delegation restrictions

Check whether the impersonated account is protected from delegation. Membership in Protected Users, the account's sensitive/not-delegated setting, and other domain protections can prevent the intended delegation flow.

A delegation configuration that looks exploitable on one account may not work for a protected account.

## 8. Common problems

| Symptom | Checks |
|---|---|
| No delegation objects returned | Confirm LDAP visibility and the attributes queried |
| Attribute exists but no useful path | Determine the delegation type and actual permissions |
| S4U request fails | Check SPN, delegating account, protocol-transition setting, ticket flags and account restrictions |
| RBCD descriptor is present but unreadable | Parse the security descriptor with a suitable AD tool; simple LDAP output may not decode its access-control entries |
| Ticket is issued but service denies access | Check service SPN, ticket validity and the impersonated identity's authorization |
| Protected user cannot be impersonated | Review Protected Users and account-not-delegated protections |

## OSCP notes

Delegation is configuration-driven. The practical workflow is:

1. Enumerate delegation-related attributes.
2. Identify the delegation type.
3. Identify the delegating principal and target service.
4. Verify the exact permissions and protocol-transition conditions.
5. Only then choose the matching technique.

Keep delegation abuse separate from Golden/Silver Ticket forging and from DCSync. DCSync abuses directory replication rights; it is not a Kerberos delegation technique.

## References

- [Microsoft - Kerberos constrained delegation overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-constrained-delegation-overview)
- [Microsoft - Security account attributes](https://learn.microsoft.com/en-us/windows/win32/adschema/attributes-all)
- [Impacket - getST.py](https://github.com/fortra/impacket/blob/master/examples/getST.py)
- [Impacket - rbcd.py](https://github.com/fortra/impacket/blob/master/examples/rbcd.py)
- [Rubeus](https://github.com/GhostPack/Rubeus)
