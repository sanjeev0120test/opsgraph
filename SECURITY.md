# Security Policy

## Supported versions

Security fixes are applied to the latest release on `main` and the most recent `v*` GitHub Release tag.

## Reporting a vulnerability

Please report security issues **privately** via GitHub Security Advisories for this repository:

https://github.com/sanjeev0120test/opsgraph/security/advisories/new

Do not open a public issue for vulnerabilities that could affect users before a fix is available.

Include:

- Affected version / commit
- Reproduction steps (preferably offline / fixture-based)
- Impact assessment

We aim to acknowledge reports within 7 days.

## Repository controls

The `main` branch ruleset requires a pull request and the aggregator check
`all checks passed`. Direct pushes to `main` are blocked. Pull requests run
the ubuntu test lane; pushes to `main` still run the full 3-OS matrix.
Merges performed with the GitHub Actions token skip that push workflow, so
an owner-token merge is required to start the 3-OS matrix on `main`.
Secret scanning and CodeQL also run. Treat a red tip as not releasable.
Pack extraction rejects archive entry names that contain `..` before any
file is written. The extractor uses `strings.Contains` on the entry name,
which is the sanitizer CodeQL `go/zipslip` recognizes. See
`internal/ingest/packzip.go`.
