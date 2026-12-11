# Security and responsible use

NEXUS PROXY LAB is intended for learning, configuration inspection, and authorized network troubleshooting.

## Safe handling

- Treat proxy links and subscription URLs as credentials.
- Keep UUIDs, passwords, tokens, and private keys private.
- The UI masks UUIDs by default; revealing them is a local display preference.
- Do not upload real credentials, subscription links, or private configuration files to public issues.
- IP lookup sends the IP you enter to ipwho.is. DNS lookup sends the domain and record type to Cloudflare's public DNS-over-HTTPS endpoint.
- Avoid testing infrastructure without explicit authorization.

## Scope

The application parses configuration text and user-provided diagnostic output. It does not execute arbitrary proxy configurations, initiate connections to parsed endpoints, scan ports, or attempt to bypass access controls.

## Reporting

For a security concern in this project, contact the repository owner privately through GitHub. Do not publish exploitable details or sensitive configuration data in a public issue.
