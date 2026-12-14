# ADR-0014: Record token and search usage per research run, with additive schema migration

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Live runs call a paid API for both LLM and hosted search; the operator needs to see what a scan cost.

## Decision
`regitel/utils/usage.py` normalises Responses usage (input, output, total, cached input, reasoning tokens) and counts `llm_calls`/`web_search_calls`. Usage flows through graph state with the `merge_usage` reducer, is summed across the batch, printed by `research`/`scan` (`_format_token_usage`), and stored on `research_runs` in seven integer columns. Existing databases are upgraded by `_ensure_research_run_usage_columns`, which `ALTER TABLE ADD COLUMN`s any missing usage column on `init_db`; there is no migration framework.

## Consequences
### Positive
- Cost of each scan is visible and queryable.
- Old databases keep working without a manual migration.

### Negative
- Schema evolution is ad hoc (only this one table has an upgrade path; other v1→v2 changes needed a fresh DB, inferred).
- Tavily calls are counted but have no token figures.

## Alternatives considered
Alembic migrations; not adopted.

## Evidence
- `regitel/utils/usage.py`; `regitel/models/state.py` line 55; `regitel/storage/database.py` lines 156-216.
- `regitel/cli.py` lines 52-73, 444, 595.
- `tests/test_storage.py` `test_research_runs_store_token_usage`; `tests/test_openai_responses.py`; `tests/test_validator_batching.py` (usage summed across batches).
- README "Token Usage Tracking"; commit 87c1d8e.
