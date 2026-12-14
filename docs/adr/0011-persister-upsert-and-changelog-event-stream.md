# ADR-0011: Persister upserts canonical findings and writes field-level diffs to `change_log`

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The tool is meant to track how regulations change over time (status, version, new requirements), not just keep the latest snapshot.

## Decision
`persist_node` (`regitel/agents/persister.py`) canonicalises findings (ADR-0009), filters to approved ids, then per finding: insert a new `RegulationRow` or update the existing one; add requirement rows not already present (key: normalised type + notes + sorted controls) and a control framework if its name is new. `_detect_changes` compares tracked fields (`name, status, regulation_type, version, effective_date, issuing_body, url, confidence_score, ai_specific, governance_themes`) and the change is classified as `new`, `superseded`, `revoked`, `updated` (version change or field change) or "Enriched" (only new requirements/frameworks). A no-op reconfirmation writes no change row and does not bump `last_updated_at` (tested). Each run writes a `research_runs` row with counts, validation confidence and token usage. Errors roll back and are returned in `state["error"]`.

## Consequences
### Positive
- `regitel changelog` shows a real event history; re-scans that confirm known data stay quiet.
- Requirements accumulate without duplicating identical ones.

### Negative
- `confidence_score` is a tracked field, so confidence wobble between scans is logged as an "update" (from reading).
- `change_log.reviewed/reviewed_by/reviewed_at` exist and `changelog --unreviewed` filters on them, but nothing in the code sets them (from reading).
- `ChangeType.DEADLINE_APPROACHING` and `CHANGE_SUMMARY_PROMPT` have no producer.

## Alternatives considered
Overwrite-only storage without a log. Not adopted.

## Evidence
- `regitel/agents/persister.py` lines 28-50, 141-236, 269-471; `regitel/storage/database.py` `ChangeLogRow`, `ResearchRunRow`.
- `tests/test_persister_canonical.py` (all three tests).
- `regitel/cli.py` `changelog` lines 263-309; commits 87c1d8e, 9ee3226.
