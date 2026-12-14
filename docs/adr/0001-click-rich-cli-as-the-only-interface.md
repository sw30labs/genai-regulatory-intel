# ADR-0001: Click + Rich CLI (`regitel`) as the only user interface

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
RegIntel needs to run scans, query results, export data and run housekeeping (dedup, rescore, embed, doctor) for one operator on a workstation. There is no web UI, API server or notebook in the repo.

## Decision
All functionality is exposed through one Click command group, `regitel` (entry point `regitel = "regitel.cli:cli"` in `pyproject.toml`), defined in a single module `regitel/cli.py` (1,645 lines). Output is rendered with Rich tables and panels through a shared, themed `console` (`regitel/utils/logging.py`). Commands: `db init|stats|seed|dedup|embed|rescore`, `status`, `changelog`, `export`, `research`, `scan`, `query search|compare|semantic`, `matrix`, `frameworks`, `validate`, `orphans`, `doctor`, `gaps`. `AppContext` loads config once per invocation; heavy modules are imported inside each command. `load_dotenv()` runs at import time (`cli.py` line 20).

## Consequences
### Positive
- One scriptable surface for every operation; Rich tables make the comparison/matrix views readable in a terminal.
- Lazy imports inside commands keep `regitel --help` cheap (from reading, not measured).

### Negative
- `cli.py` is a single 1,645-line module mixing presentation and query logic (gap analysis and rescoring heuristics live in the CLI, not in `query/`).
- README/QUICKSTART command forms have drifted from the actual Click signatures (see Q4 in `docs/assumptions.md`).

## Alternatives considered
No alternative is documented. The sibling `sw30labs/pentest-regulatory-intel` later split its CLI into a package (A-003); this repo did not.

## Evidence
- `regitel/cli.py` (command definitions; `AppContext` lines 27-46; `load_dotenv` line 20).
- `pyproject.toml` `[project.scripts]`; `regitel/utils/logging.py`.
- AGENTS.md "`cli.py` defines the Click command entry point".
- Commit 87c1d8e (initial drop, `regitel/cli.py` +1631 lines).
