# ADR-0013: Jurisdiction profiles in `jurisdictions.yaml` with a built-in fallback and priority tiers

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Each jurisdiction needs regulators, known regulations (so research can focus on what is new) and seed search terms, and the list must be editable without code changes.

## Decision
`get_jurisdiction_seeds` (`regitel/seeds.py`) loads the first of `./jurisdictions.yaml`, `./jurisdictions.yml`, `~/.config/regitel/jurisdictions.yaml`; on no file it uses the built-in `JURISDICTION_SEEDS` (6 entries: eu, uk, usa, singapore, switzerland, global_standards); on a parse error it logs a warning and also falls back. The shipped yaml has 16 jurisdictions in priority tiers 1 (eu, uk, usa, singapore, switzerland, global_standards), 3 (australia, hong_kong, india, brazil, uae, japan) and 5 (austria, luxembourg, canada, korea_south). `db seed`/`db init --seed` upserts them. The plan prompt receives the profile and existing DB regulations; seed search terms are always appended as fallback queries. Jurisdiction facts are kept current by hand (753d1ae corrected Colorado AI Act dates and Brazil citations).

## Consequences
### Positive
- Adding or correcting a jurisdiction is a data edit.
- Known regulations steer research away from rediscovery.

### Negative
- Lookup is relative to the current working directory, not to `regitel.yaml`'s location; running from elsewhere silently uses the 6-entry fallback (from reading).
- The yaml header says "Run: regitel db seed && regitel research -j <your_id>" and "1 = scanned every run (default for --full)", but `research --full` uses `config.jurisdiction_priorities`, a different hard-coded list (ADR-0004, Q6).
- TODO.md says 12 priority jurisdictions; the yaml has 16.

## Alternatives considered
Hard-coded seeds only (still present as the fallback).

## Evidence
- `regitel/seeds.py` lines 26-224; `jurisdictions.yaml` (header lines 1-25; tiers).
- `regitel/agents/research.py` lines 65-80, 120-171; `regitel/cli.py` `_seed_jurisdictions` lines 1609-1637.
- Commit 753d1ae (Colorado/Brazil corrections), 87c1d8e.
