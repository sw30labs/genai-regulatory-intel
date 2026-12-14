# ADR-0004: Isolated per-jurisdiction batch scan with early stop on quota exhaustion

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Scanning 16 jurisdictions in one research graph would mix findings across jurisdictions and let one failure sink the whole run.

## Decision
`regitel scan` runs `run_batch_scan` (`regitel/graphs/batch_orchestrator.py`), itself a small LangGraph: `pick_next → run_one → record_result → [pick_next | summarise]`. `run_one_node` calls `run_research` with a single jurisdiction and a fresh graph, catches every exception and records it as a per-jurisdiction error. `check_done_node` stops the batch early when the last error was a fatal provider error (`LLMProviderError.fatal` or an "insufficient_quota" message, ADR-0016). Targets come from the jurisdiction seeds (ADR-0013): explicit `-j a,b`, `--priority N` (`research_priority <= N`), or all, ordered by priority. `recursion_limit = max(25, 4*n+10)`. Findings from another jurisdiction are dropped in `research_node` (`_append_target_jurisdiction_findings`).

## Consequences
### Positive
- One jurisdiction's failure does not affect the others; the summary lists failures.
- Out-of-quota runs stop instead of burning through every remaining jurisdiction.
- The recursion budget scales with jurisdiction count (test with 16).

### Negative
- Jurisdictions run strictly sequentially; a full scan is slow (no parallelism).
- `regitel research --full` uses a different list (`config.jurisdiction_priorities`, which names jurisdictions such as `cayman_islands`, `jersey`, `taiwan`, `monaco`, `bahamas` that are not in `jurisdictions.yaml`, and omits `global_standards`, `japan`, `canada`) than `regitel scan --all` (seeds). From reading; Q6.

## Alternatives considered
A single graph over all jurisdictions (what `regitel research --full` still does).

## Evidence
- `regitel/graphs/batch_orchestrator.py` lines 101-369; `regitel/agents/research.py` lines 88-113.
- `regitel/config.py` lines 88-105; `regitel/cli.py` `scan` lines 475-601.
- `tests/test_research_runtime.py` `test_batch_scan_all_has_enough_recursion_budget`, `test_research_node_drops_cross_jurisdiction_extractions`.
- TODO.md "Batch orchestrator — `regitel scan` with per-jurisdiction isolation"; commits 87c1d8e, 9ee3226 (+25 lines in the orchestrator).
