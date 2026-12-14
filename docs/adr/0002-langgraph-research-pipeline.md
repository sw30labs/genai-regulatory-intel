# ADR-0002: LangGraph StateGraph for plan → research → validate → reflect → persist

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Research per jurisdiction is a loop, not a straight line: findings are validated, and failed or suspect findings are sent back for targeted re-research. The loop needs shared state (queries, findings, validation result, iteration count, token usage) and conditional routing.

## Decision
`build_research_graph` (`regitel/graphs/research_graph.py` lines 103-194) compiles a LangGraph `StateGraph(ResearchState)` with nodes `plan`, `research`, `validate`, `reflect`, `persist`: `START → plan → research → validate → [persist | reflect]`, `reflect → [research | validate]`, `persist → END`. Dependencies (LLM, search tool, seeds map, DB manager) are bound with `functools.partial`. State is the `ResearchState` TypedDict (`regitel/models/state.py`); `raw_findings` and `changes_detected` use a concatenating reducer, `token_usage` uses `merge_usage`, and `search_queries`/`structured_findings` have no reducer so a node can replace (and clear) them — a test asserts this (`tests/test_research_runtime.py` lines 21-42). Each agent is a plain function in `regitel/agents/`.

## Consequences
### Positive
- The repair loop is explicit and testable (routing functions are unit-tested).
- Findings and queries can be replaced, so reflection's drops really remove findings and an empty query list routes to `validate` (tests lines 45-46).

### Negative
- LangGraph is an unpinned dependency (`langgraph>=0.2`); the open VulnOps PR #1 pins it (not reviewed here).
- `QueryState` and `IngestState` are defined but no graph uses them.

## Alternatives considered
None documented. Why LangGraph rather than a hand-written loop is inferred (A-006).

## Evidence
- `regitel/graphs/research_graph.py` lines 57-194; `regitel/models/state.py` lines 26-87.
- `tests/test_research_runtime.py` lines 21-58.
- README "4-Agent State Machine — Research → Validate → Reflect → Persist (LangGraph)"; TODO.md Phase 2.
- Commits 87c1d8e, 9ee3226 (state reducers and routing changed: `regitel/models/state.py` 5 lines, `research_graph.py` +79/−).
