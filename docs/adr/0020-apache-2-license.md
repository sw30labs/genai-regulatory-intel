# ADR-0020: License the project under Apache License 2.0

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The repository is public and needs a license.

## Decision
`LICENSE` is the Apache License 2.0 text and GitHub reports the license as `Apache-2.0`. `pyproject.toml` declares no license field.

## Consequences
### Positive
- Permissive license with an explicit patent grant.

### Negative
- README "## License" says "MIT", which contradicts `LICENSE` (A-017, Q4).

## Alternatives considered
MIT (stated in README only).

## Evidence
- `LICENSE` (first line "Apache License, Version 2.0"); GitHub API `license.spdx_id = Apache-2.0`.
- README.md lines 134-136; commit 87c1d8e.
