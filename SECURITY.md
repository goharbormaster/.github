# Security policy

## Supported versions

Security fixes land on the latest release line of each repository
(currently HarborMaster `1.0.0` “Maiden Voyage” and the latest plugin
releases). Please reproduce against the newest release before reporting.

## Reporting a vulnerability

Please report security vulnerabilities **privately**:

- Preferred: GitHub Private Vulnerability Reporting on the affected
  repository (Security tab → “Report a vulnerability”), or
- Open a minimal placeholder issue asking for a private channel
  (no technical details in the public issue).

Please do **not** open public issues, discussions, or pull requests
describing a suspected vulnerability until it has been addressed.

## What to expect

- Acknowledgement within about a week (single-maintainer project)
- A fix in the next release of the affected component, coordinated
  disclosure via a GitHub Security Advisory, and credit in the advisory
  and changelog unless you prefer to remain anonymous
- No bounty program

## Scope notes

- HarborMaster runs as a single active instance; sessions and jobs are
  in-memory by design (see the HA guide in the main repository).
- The Quartermaster vault key must be supplied by the operator
  (flag/env/key file) — losing it makes vault entries unrecoverable.
  See `docs/security.md` in the main repository for the full security
  model, trust boundaries, and known limitations.
