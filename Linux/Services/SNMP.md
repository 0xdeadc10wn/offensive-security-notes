# SNMP Enumeration

## Objective

Query SNMP to discover system details, network interfaces, routes, running processes, installed software and configuration information that may not be exposed through other services.

## Ports

- UDP 161: SNMP queries.
- UDP 162: SNMP traps/notifications.

SNMPv1 and SNMPv2c commonly use community strings. SNMPv3 supports user-based authentication and privacy; it is not interchangeable with a v2c community string.

## 1. Identify SNMP

```bash
# Check common SNMP UDP ports and attempt service detection.
sudo nmap -Pn -sU -sV -p161,162 __TARGET_IP__

# Run Nmap SNMP information scripts.
sudo nmap -Pn -sU -p161 --script snmp-info,snmp-sysdescr __TARGET_IP__
```

## 2. Query standard information with snmpwalk

```bash
# Query system information using an authorised or lab-provided v2c community string.
snmpwalk -v2c -c __COMMUNITY__ __TARGET_IP__ 1.3.6.1.2.1.1

# Query interface information.
snmpwalk -v2c -c __COMMUNITY__ __TARGET_IP__ 1.3.6.1.2.1.2

# Query the host resources tree, if implemented and permitted.
snmpwalk -v2c -c __COMMUNITY__ __TARGET_IP__ 1.3.6.1.2.1.25
```

**Command breakdown**

| Part | Type | Meaning |
|---|---|---|
| `snmpwalk` | Tool | Walks an SNMP OID subtree and prints returned values. |
| `-v2c` | Flag + value | Selects SNMP version 2c. |
| `-c` | Flag | Supplies the community string. |
| `__COMMUNITY__` | Placeholder | Replace with a community string explicitly provided or discovered within the authorised lab. |
| `1.3.6.1.2.1.1` | OID | System group: description, uptime, contact, name and location. |
| `1.3.6.1.2.1.2` | OID | Interface table and interface counters. |
| `1.3.6.1.2.1.25` | OID | Host resources information, such as storage, devices and running software where exposed. |

## 3. Useful Nmap scripts

```bash
# Retrieve basic SNMP system information.
sudo nmap -Pn -sU -p161 --script snmp-info __TARGET_IP__

# Try the installed Nmap SNMP discovery scripts.
sudo nmap -Pn -sU -p161 --script 'snmp-*' __TARGET_IP__
```

Nmap script availability and output depend on the local Nmap version. Use `nmap --script-help 'snmp-*'` to inspect the scripts installed locally.

## 4. What to look for

- Hostname, OS description and system uptime.
- Interface names, IP addresses and network masks.
- Routing and neighbour information, where available.
- Running processes and installed software.
- Contact/location fields that disclose internal naming or support details.
- Read/write community exposure. Read/write access is more sensitive than read-only disclosure.

Do not assume a community string such as `public` or `private` is valid. Use only values allowed by the lab or assessment. Community strings are often transmitted without encryption in v1/v2c.

## Troubleshooting

- **No response:** UDP scans can report `open|filtered`; check routing and try protocol-aware SNMP queries.
- **Timeout:** community string may be wrong, SNMP may be filtered or the requested OID may not be implemented.
- **NoSuchObject:** the agent may not expose that OID subtree.
- **SNMPv3 host:** you need the appropriate v3 security name/authentication/privacy parameters; a v2c query will not work.

## OSCP notes

SNMP is valuable because a read-only query can disclose a broad system inventory. Prioritise system, interface and host-resource OIDs; then correlate hostnames, users, software and network details with other exposed services.

## References

- [Net-SNMP documentation](https://www.net-snmp.org/docs/)
- [Nmap NSE documentation](https://nmap.org/nsedoc/scripts/)
- [RFC 3411 - SNMP architecture](https://www.rfc-editor.org/rfc/rfc3411)
