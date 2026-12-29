# DCSync

## Objective
Request directory replication data from a Domain Controller using an account that has the required replication permissions. In a lab, this can expose password-derived secrets for domain accounts.

## Minimal theory
DCSync abuses legitimate directory replication protocols. It does not require local code execution on the DC, but it does require effective replication rights on the domain naming context.

## Prerequisites
- Valid domain credentials.
- Effective rights such as Replicating Directory Changes and Replicating Directory Changes All; additional rights may apply depending on the data requested.
- Network access to the DC replication interfaces.
- Explicit lab authorisation.

## Enumeration

**Kali / Linux**
```bash
# Enumerate domain information and verify the DC identity.
nxc ldap __DC_IP__ -d '__DOMAIN_FQDN__' -u '__USERNAME__' -p '__PASSWORD__'
# Collect directory relationships for ACL analysis where permitted.
bloodhound-python -d __DOMAIN_FQDN__ -u __USERNAME__ -p '__PASSWORD__' -dc __DC_HOST__ -c DCOnly
```

## Execution

```bash
# Request replication data for the specified domain account.
impacket-secretsdump '__DOMAIN_FQDN__/__USERNAME__:__PASSWORD__'@__DC_HOST__ -just-dc-user __TARGET_ACCOUNT__ -dc-ip __DC_IP__
```

## Command breakdown
- `impacket-secretsdump`: extracts secrets from Windows systems and AD replication sources.
- `-just-dc-user`: limits the DCSync request to a named domain account.
- `-dc-ip`: IP address of the Domain Controller.
- `__DC_HOST__`: DC hostname, often required for correct Kerberos/SMB naming.
- `__TARGET_ACCOUNT__`: account whose replication data is requested.

## Verification
Successful output may include NTLM hashes and Kerberos key material. A permission error generally means the account lacks required rights or the request cannot reach the replication interface. Do not publish returned hashes.

## Troubleshooting
- **Access denied / insufficient rights**: inspect the domain object's effective ACL and group memberships.
- **Name resolution errors**: map the DC hostname to its lab IP and confirm the domain.
- **RPC/network errors**: verify required ports and routing.
- **Wrong credential format**: check domain, username and password quoting.

## OSCP notes
DCSync is a conditional technique, not a default expectation. The key exam skill is recognising replication rights in ACL/BloodHound data and validating the path. Never assume Domain User membership grants DCSync.

## References
- https://github.com/fortra/impacket
- https://learn.microsoft.com/en-us/windows/win32/adschema/extended-rights
