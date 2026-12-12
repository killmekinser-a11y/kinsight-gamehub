# Kinsight GameHub

**Kinsight Labs | Project 001 — IT & Cybersecurity Portfolio**

A self-hosted, browser-based library and file distribution platform for authorized software and game installers on a local network.

**Status:** Planning and requirements. Application code, deployment and security testing are not yet complete.

## Motivation

Managing installers across multiple computers consumes storage and requires familiarity with network shares. GameHub aims to centralize authorized files and make downloads accessible through a simple browser interface.

## Planned features

- Searchable catalog with cover art, file sizes and one-click downloads.
- Dedicated local storage and automatic library discovery.
- Large-file and multi-file downloads without permanent duplicate archives.
- Administrator and download-only user roles.
- Authentication, authorization, audit logging and secure file serving.

## Proposed technology stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Flask |
| WSGI server | Waitress |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| Host | Windows |
| Version control | Git and GitHub |
| Testing | pytest |

## Proposed architecture

```mermaid
flowchart LR
    C[Authorized LAN browser] --> W[Web application]
    W --> A[Authentication and authorization]
    W --> D[(Catalog database)]
    A --> S[(Dedicated library storage)]
    W --> L[Audit logs]
```

The private service is intended for local-network access only. Public source code is separate from the running service and its data.

## Portfolio demonstration

A core project requirement is to demonstrate the actual working application to interviewers, not only its source code.

| Evidence | Status |
| --- | --- |
| Screenshots of the working application | Planned |
| Screen recording of a real LAN download | Planned |
| Separate public interactive demo with sample downloads | Planned |
| Security assessment with reproducible test results | Planned |
| Download performance measurements | Planned |

The public demo will run separately from the home server using synthetic or appropriately licensed sample files. No production credentials or real private library data will be exposed. Demo limitations will be clearly identified.

## Roadmap

- [x] Create GitHub repository and choose a license.
- [x] Establish project objectives and proposed architecture.
- [ ] Finalize requirements and threat model.
- [ ] Prepare and verify storage hardware.
- [ ] Build the catalog and download prototype.
- [ ] Develop the browser interface.
- [ ] Implement access controls and security measures.
- [ ] Perform functional, security and performance testing.
- [ ] Deploy the application and publish demonstration evidence.

## Documentation

- [Project plan](docs/PROJECT_PLAN.md)
- [Security policy](SECURITY.md)
- [Development history](CHANGELOG.md)

## Responsible use

Only distribute software or files that the operator has permission to share and that the recipient is authorized to access. No third-party game binaries, proprietary assets, credentials, private network details or production data belong in this repository.

## License

Original project code is licensed under the MIT License. This does not grant rights to third-party software or game assets.
