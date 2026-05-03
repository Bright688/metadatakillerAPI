# Security Policy — MetadataKiller API

## Supported Versions

MetadataKiller API is currently in active development. Security fixes will be applied to the latest version only.

| Version | Supported |
|---------|-----------|
| latest (main branch) | ✅ Yes |

---

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

If you discover a security vulnerability in MetadataKiller API, please report it responsibly by emailing:

**Email:** [akaraiwebright@gmail.com]
**Subject line:** `[SECURITY] MetadataKiller API — [brief description]`

Please include:
- A description of the vulnerability
- Steps to reproduce the issue
- The potential impact (what could an adversary do with this vulnerability?)
- Any suggested fix, if you have one

---

## Our Commitment

- We will acknowledge receipt of your report within **48 hours**
- We will confirm whether the vulnerability is valid within **7 days**
- We will publish a fix within **14 days** for critical vulnerabilities
- We will credit you in the security advisory if you wish (or keep your report anonymous if you prefer)
- We will never take legal action against researchers who report vulnerabilities in good faith

---

## Security Design Principles

MetadataKiller API is built with the following security principles that all contributions must maintain:

1. **Zero persistent document storage** — files are deleted within 60 minutes of processing
2. **Zero identity logging** — no IP addresses, user agents, or user identifiers are stored
3. **Isolated processing** — files are processed in Docker containers with no network access
4. **No execution** — uploaded files are never executed, only read by parsing libraries
5. **Open source** — all code is publicly auditable

---

## Independent Security Audit

This project will be submitted to the Open Technology Fund's Red Team Lab for an independent security audit before public launch. All findings and resolutions will be published publicly at `SECURITY_AUDIT.md` in this repository.

---

## Scope

The following are **in scope** for security reports:

- API endpoint vulnerabilities (injection, authentication bypass, etc.)
- Data persistence bugs (files stored longer than the 60-minute TTL)
- Identity logging bugs (logs capturing user IP or identity)
- Docker container escape or privilege escalation
- Metadata fields not being removed from supported file formats

The following are **out of scope:**

- Content-based watermarking (documented limitation in THREAT_MODEL.md)
- Printer tracking dots / MICs (documented limitation in THREAT_MODEL.md)
- Attacks requiring physical access to the server
- Social engineering attacks against the development team

---

*This security policy follows responsible disclosure best practices as recommended by the Electronic Frontier Foundation and the Freedom of the Press Foundation.*
