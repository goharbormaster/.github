# Contributing

Thanks for your interest in contributing to HarborMaster! This file is
the organization-wide default; individual repositories may carry their
own `CONTRIBUTING.md` with more specific guidance (the core
`harbormaster` repository’s rules win there).

## Getting started

- Browse [Issues](https://github.com/goharbormaster/harbormaster/issues)
  for bugs and enhancement requests, and
  [Discussions](https://github.com/orgs/goharbormaster/discussions) for
  questions and ideas.
- HarborMaster ships as a single Go binary with an embedded React
  frontend. Per-repo READMEs cover build and test commands — run the
  tests for the component you touch before opening a PR:
  - core: `go vet ./...`, `go test ./...`, frontend typecheck/build
  - plugins: `go vet ./...`, `go test ./...`, and a windows/arm64
    cross-compile check

## Pull requests

- Branch from `main` with a prefixed slug: `feat/<slug>`,
  `fix/<slug>`, `docs/<slug>`, `ci/<slug>`, `chore/<slug>`
- One-line commit subjects; squash-merged — write the subject so it
  reads well standalone in the changelog history
- Update docs (`docs/`, README, changelog) in the same PR when
  behavior changes
- CI must be green (branch rulesets gate merges)

## Community

Be respectful and constructive. Security vulnerabilities go through
private reporting — see `SECURITY.md`, never public issues.
