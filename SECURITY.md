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

The CI workflow defines an aggregator job named `all checks passed`. Merges to
`main` should wait for that check. Secret scanning and CodeQL also run.
Direct pushes still run the full Actions matrix afterward; treat a red tip as
not releasable.
