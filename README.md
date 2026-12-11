# NEXUS PROXY LAB

A local-first, browser-based workspace for **authorized proxy configuration parsing and network observability**.

## Current status — v0.2.0

- VLESS, VMess and Shadowsocks URI parsing (metadata only; no connection is initiated).
- UUID masking by default.
- Static Security Audit for visible URI settings, including `allowInsecure`, TLS/Reality metadata, SNI presence, and extractable identifiers. Findings are warnings, not proof of server safety.
- Public IPv4 lookup via ipwho.is (explicit user action; the queried IP is sent to that provider).
- DNS-over-HTTPS lookup via Cloudflare (explicit user action; the domain is sent to that resolver).
- Offline parsing of user-supplied traceroute/tracert text.
- JSON and CSV export of the current browser session.
- Persian RTL interface and responsive layout.

## Run

No build tools or package installation are required.

1. Open `index.html` in a modern browser, or serve this folder with any static web server.
2. Use the Config Inspector to parse a URI.
3. Use IP Intelligence only for an IP you are authorized to investigate.
4. Paste existing traceroute output into Route Evidence.
5. Export reports when needed.

For GitHub Pages: open **Settings → Pages**, select **Deploy from a branch**, choose **main** and **/(root)**, then save.

## Important limitations

- Parsing a URI reveals only fields encoded in that URI. It does not establish the real egress IP, physical server location, provider, tunnel chain, or actual protocol behavior.
- IP geolocation and ASN information are third-party estimates and may be inaccurate.
- Browser DNS lookup is a query to a public resolver; it is not a DNS leak test for a running tunnel.
- Route Evidence parses text supplied by the user; it does not run traceroute.
- No arbitrary proxy URI is executed and no connection is made to its endpoint.
- The browser release does not execute proxy protocols, validate remote TLS certificates, perform active tunnel tests, port scans, or remote service fingerprinting. The Security Audit is static and cannot establish server trustworthiness.

## Privacy

Configuration parsing runs locally in your browser. Reports remain in memory until the page is closed or refreshed. Do not paste private keys, passwords, access tokens, or sensitive subscription URLs into third-party tools. IP and DNS lookups send the entered value to the named external provider.

## Roadmap

- [x] Local config parser and secret masking
- [x] IP intelligence lookup
- [x] DNS-over-HTTPS lookup
- [x] Traceroute text parser
- [x] JSON/CSV reports
- [ ] Unit tests for parser edge cases
- [ ] Import/export with explicit redaction controls
- [ ] Optional local desktop lab guide (VM isolation and packet capture)
- [ ] More robust IPv6 validation and URI format coverage

## Responsible use

Use only configurations, addresses, and networks you own or have permission to assess. See [SECURITY.md](SECURITY.md).
