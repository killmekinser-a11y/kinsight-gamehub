# Project plan

Status: Initial planning — 2026-12-12.

## Goal
Provide a browser-based local library for authorized installers, with a separate public portfolio demonstration.

## Functional requirements
- Discover approved packages in a configured library directory.
- Present titles, sizes, artwork (where licensed) and search.
- Download complete packages; for multi-file packages evaluate streamed ZIP with ZIP64 and no recompression.
- Provide administrator and read-only download roles.
- Show useful errors and log security-relevant events.

## Nonfunctional requirements
- Windows host, dedicated healthy storage, configurable paths outside the repository.
- No router port forwarding for the private service.
- Restrict firewall access to the intended local subnet; use HTTPS before transmitting credentials.
- Avoid persistent duplicate archives; measure throughput and resource usage rather than claiming targets have been met.

## Milestones and acceptance criteria
1. Storage: verify drive health and available capacity before use; suspect drives are not trusted with unique data.
2. Prototype: a local browser lists sample packages and downloads them with matching SHA-256 hashes.
3. UI: search, navigation and download controls work on desktop and mobile.
4. Security: verify authentication, role enforcement, path traversal and symlink/junction containment, safe file names, session security, and request limits.
5. LAN deployment: confirm permitted clients can download and unintended networks cannot reach the service.
6. Portfolio: publish redacted screenshots, a real transfer recording, a separate synthetic-data interactive demo, and measured test results.

## Design decisions
Initial stack: Flask, Waitress, SQLite, HTML/CSS/JavaScript. These choices are provisional until implementation and testing. Use a dedicated low-privilege service account where practical. Public demo hosting is not selected yet.

## Out of scope
Public access to the home server, sharing proprietary content without permission, bypassing game licensing or DRM, and exposing production data.

## Evidence
Record test procedures, observed results, failures and fixes as work progresses. Screenshots must omit credentials, local addresses and private filenames. No implementation or test results are claimed yet.
