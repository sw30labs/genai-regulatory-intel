# ADR-0003: First-pass reflection quality gate, configurable and bounded

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
A validator that approves on the first pass would let hallucinated regulations straight into the database. Reflection costs an extra LLM call per jurisdiction, which matters on slow local models.

## Decision
`_route_after_validation` (`research_graph.py` lines 57-92): persist if `iteration_count >= max_iterations`; reflect if validation failed; if validation passed on iteration 0 with findings and `quality_gate_reflection` is true, reflect once as a quality gate; otherwise persist. `reflect_node` (`regitel/agents/reflection.py`) uses a different prompt reason for the gate vs a failure, drops ids in `drop_regulation_ids`, and turns `actions[].search_query` into new priority-1 queries limited to the active jurisdiction(s) (lines 127-147). Past `max_iterations` it forces `validation_passed=True` so the run ends. `quality_gate_reflection` (default true) and `max_reflection_iterations` (default 3) are config; `--quick` sets them to false and 1 (ADR-0007).

## Consequences
### Positive
- Every new first-pass discovery gets a second look by default.
- The loop always ends (iteration ceiling) and can be made cheaper for local models.
- Reflection cannot widen a scan to other jurisdictions (tested).

### Negative
- At the ceiling the notes say "Findings persisted with low confidence", but no confidence downgrade is applied in code (from reading, not run; Q7).
- With `--quick` there is no quality gate at all, so passed findings go straight to the DB.

## Alternatives considered
Trusting the validator alone (what `--quick` effectively does). No other alternative documented.

## Evidence
- `regitel/graphs/research_graph.py` lines 29-49, 57-100; `regitel/agents/reflection.py` lines 33-159; `regitel/config.py` `ResearchConfig`.
- `tests/test_research_runtime.py` `test_quality_gate_can_be_disabled`, `test_reflection_skips_queries_outside_active_jurisdiction`.
- Commit 9ee3226 added `quality_gate_reflection` to config and `regitel.yaml`.
