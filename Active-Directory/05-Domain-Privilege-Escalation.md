# Active Directory Privilege Escalation and Attack Paths

## Objective

> **Command format:** Replace values written as `__LIKE_THIS__` with the matching target or lab value. See the [Command and Placeholder Style Guide](../COMMAND-STYLE.md) for placeholder names, command comments and breakdown labels.


Identify a verifiable path from the current domain identity to a more privileged domain principal. In AD, the path often depends on relationships between users, groups, computers, OUs, GPOs, service accounts and trust boundaries.

Do not treat a single suspicious attribute as proof of compromise. Validate every permission and prerequisite.

## 1. Start from the current identity

Record:
- Current user and domain.
- SID and group memberships.
- User account flags and SPNs.
- Computer memberships and local-admin relationships.
- Sessions and remote-management access where collected.
- Credentials and authentication context available.

Re-run discovery after obtaining a new account or moving to another host.

## 2. Review high-value relationships

BloodHound can highlight relationships such as:
- MemberOf and nested group membership.
- AdminTo / local administrative access.
- GenericAll and GenericWrite.
- WriteDACL and WriteOwner.
- AddMember and ForceChangePassword.
- GPO application and edit rights.
- Trust relationships.
- Delegation-related relationships.
- Replication permissions.

The exact edge names and available collection data depend on BloodHound version and schema. Confirm the target object's ACL and relevant group membership in the directory.

## 3. ACL misconfigurations

An Access Control Entry (ACE) grants or denies a principal specific rights on an AD object.

Rights worth understanding include:
- GenericAll: broad control over the object.
- GenericWrite: ability to modify certain object attributes.
- WriteDACL: ability to modify the object's DACL.
- WriteOwner: ability to change ownership subject to directory rules.
- ForceChangePassword: extended right to reset a user's password.
- AddMember: ability to add members to a group.
- Replication rights: permissions that may enable directory replication operations.

For each suspected ACL path:
1. Identify the principal that owns the right.
2. Identify the exact target object.
3. Inspect inherited and explicit ACEs.
4. Confirm the right is effective and not blocked by other conditions.
5. Determine what change the right permits.
6. Assess the impact and scope before making any modification.

## 4. Group membership and delegated administration

Investigate:
- Nested group membership.
- Privileged built-in and delegated groups.
- Groups that administer specific servers or OUs.
- Helpdesk, backup, server-operator and DNS-related delegations.
- Whether membership grants local rights on one system or domain-wide rights.

Do not equate membership in a non-privileged group with Domain Admin. Understand the actual rights assigned to the group.

## 5. Group Policy Objects (GPOs)

GPOs can apply security settings, scripts, software and preferences to users or computers.

Investigate:
- Which GPOs are linked to the domain and relevant OUs.
- Which users/groups can edit or link the GPO.
- Which computers/users receive the policy.
- Whether scripts or files referenced by the policy are writable.
- Whether the GPO contains exposed preferences or deployment secrets.

A right to edit a GPO is useful only when the policy applies to a relevant target and the change can be processed.

## 6. Delegation

Understand the main forms:
- Unconstrained delegation.
- Constrained delegation.
- Resource-Based Constrained Delegation (RBCD).

For each case, identify the trusted service/computer account, the allowed delegation targets and the required control over the relevant principal. Do not assume that seeing a delegation flag means the current user can abuse it.

## 7. Directory replication rights

Directory replication permissions such as Replicating Directory Changes, Replicating Directory Changes All and, in some scenarios, Replicating Directory Changes In Filtered Set can be security-sensitive.

DCSync-style operations require the relevant effective rights in the domain context. A user being a member of an ordinary group does not automatically possess replication rights.

Validate the rights on the domain naming context and understand the impact before attempting any lab exercise.

## 8. Service accounts and gMSA

Inspect:
- Accounts with SPNs.
- Password age and operational purpose where visible.
- Group memberships and delegated rights.
- Whether group Managed Service Accounts are used.
- Which computers are authorised to retrieve a gMSA password.

Prefer long random service-account passwords or gMSAs in defended environments. A service account should have only the rights it needs.

## 9. Trusts and forest boundaries

Enumerate:
- Parent/child and forest trusts.
- Trust direction and transitivity.
- Selective authentication and SID filtering settings where relevant.
- Which identities and resources are reachable across the trust.

A trust is not automatically an escalation path. Determine which principals can authenticate across it and what permissions they have in the destination domain.

## 10. Certificate Services and other extensions

Active Directory Certificate Services (AD CS) can create additional attack paths when templates, enrollment permissions, subject/SAN settings, issuance requirements or CA permissions are misconfigured.

Treat AD CS as a separate assessment area:
- Identify CA servers and published templates.
- Review enrollment and template permissions.
- Understand subject/SAN supply and issuance controls.
- Verify the exact certificate mapping and authentication conditions.
- Use current, version-appropriate references before testing.

Other advanced areas include LAPS/gMSA configuration, DNS administration, server-operator rights and cloud/hybrid identity. They are not automatically present in every OSCP-style domain.

## 11. Verify and document the path

~~~text
Starting principal:
Target object:
Permission or relationship:
Evidence source:
Required prerequisites:
Proposed effect:
Affected host/domain:
Verification performed:
Defensive control:
~~~

A BloodHound path is a prioritisation aid. Confirm the underlying ACLs, group membership, policy scope and authentication requirements before relying on it.

## Defensive recommendations

- Minimise delegated permissions and privileged group membership.
- Audit ACLs on users, groups, computers, OUs, GPOs and domain objects.
- Use gMSAs and unique service-account secrets.
- Restrict delegation and protect privileged accounts.
- Review AD CS templates and CA permissions.
- Monitor replication-right changes and sensitive group membership changes.
- Apply tiering and limit where privileged credentials can log on.

## References

- [HTB Academy - Active Directory BloodHound](https://academy.hackthebox.com/course/preview/active-directory-bloodhound)
- [HTB Academy - Active Directory LDAP](https://academy.hackthebox.com/course/preview/active-directory-ldap)
- [Microsoft - Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)
- [Microsoft - Group Policy](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [BloodHound](https://github.com/SpecterOps/BloodHound)
