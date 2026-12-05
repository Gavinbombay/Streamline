# Security Policy

## Supported Versions

Streamline provides security fixes for the latest release on `main`.

| Version | Supported |
| ------- | --------- |
| 0.1.x   | Yes       |

## Reporting a Vulnerability

Please do not open a public GitHub issue for suspected security vulnerabilities.

Report vulnerabilities privately via GitHub Private Vulnerability Reporting:
https://github.com/Gavinbombay/Streamline/security/advisories/new

Include:
- Vulnerability class (for example, auth bypass, path traversal, redaction bypass, or DoS).
- Affected crate, HTTP route, or MCP tool.
- Minimal sanitized reproduction steps (never attach live grant credentials or private vault content).

You will receive an acknowledgment within 48 hours and updates while a fix is prepared.

## Security Architecture and Audit

- Full security architecture notes: [docs/SECURITY.md](docs/SECURITY.md)
- Latest security audit report: [AUDIT.md](AUDIT.md)
