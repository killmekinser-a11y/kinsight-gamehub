# Security policy

## Status
GameHub is in planning. No release is currently supported, and the controls below are requirements, not implemented guarantees.

## Threat model
Protect private library files, credentials, catalog data and host resources from unauthorized LAN users, compromised clients and malicious requests.

## Planned controls
- Authenticate users and enforce authorization server-side on every protected route.
- Store password hashes using a maintained password-hashing implementation; keep secrets outside source control.
- Restrict file access to an approved root; reject traversal and escapes through symlinks or Windows junctions.
- Use a least-privilege service identity, HTTPS for authenticated sessions, secure cookie settings, CSRF protection on state-changing requests and rate limits.
- Avoid publicly exposing the home server. Keep the public demo isolated with sample files and restricted controls.
- Limit sensitive information in logs, error messages and portfolio evidence.
- Review dependencies and test controls before deployment.

## Reporting
Please report suspected vulnerabilities privately using GitHub private vulnerability reporting if enabled. If unavailable, do not publish secrets, exploit details or private data in a public issue; request a private reporting channel without disclosing sensitive details.

Only test systems and accounts you own or have explicit permission to test.
