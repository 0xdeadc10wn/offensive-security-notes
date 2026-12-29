# Machine Assessment Reports

This directory contains machine-specific reports from authorised training labs. These reports record what happened on a particular host; reusable techniques belong in the Linux, Windows, Active Directory and Network Enumeration sections.

## Reporting standard

Each report should read like an internal penetration-test deliverable:

1. Engagement details and scope.
2. Executive summary and overall result.
3. Methodology and attack narrative.
4. Findings with severity, evidence, impact and remediation.
5. Verification of access and privilege level.
6. Lessons learned and evidence limitations.

## Confidentiality

- Never commit flags, passwords, hashes, tokens, private keys, VPN configuration or other secrets.
- Redact live credentials and sensitive data from terminal output and screenshots.
- Use the assigned lab IP for context only; it may change after a reset.
- Do not present an unverified command, output or exploit step as something executed during the assessment.
- Keep a distinction between observed evidence, operator-reported outcomes and example commands used to explain a technique.

## Reports

- [HTB](./HTB/README.md)
