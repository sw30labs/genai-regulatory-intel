# ADR-0007: Support local OpenAI-compatible runtimes via `OMLX_*` variables and a `--quick` mode

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Running every agent call on the OpenAI cloud costs money; the author runs local models (oMLX, Ollama, LM Studio, llama.cpp). Local models have smaller context windows and weaker JSON adherence (QUICKSTART).

## Decision
(1) The shipped `regitel.yaml` wires `llm.base_url/api_key/model` to `${OMLX_BASE_URL}`, `${OMLX_API_KEY}`, `${OMLX_MODEL}` (changed from `OPENAI_*` in 9ee3226), and `search_provider: tavily` (ADR-0006). (2) `--quick` on `research` and `scan` applies `_apply_quick_scan_defaults` to a deep copy of the config: max 3 queries per jurisdiction, max 3 search results per query, validator batch size 3, at most 1 reflection iteration, quality gate off. Commit 5030e31 documents the setup and "rationale for --quick with smaller models".

## Consequences
### Positive
- The same code runs against OpenAI or a local server by changing env vars.
- `--quick` keeps local scans bounded; the original config object is not mutated (tested).

### Negative
- README, QUICKSTART and `.env.example` still tell users to set `OPENAI_API_KEY`/`OPENAI_MODEL`, but the shipped yaml (auto-loaded from the working directory) reads `OMLX_*`. `_resolve_env` leaves an unset placeholder as the literal string, so without `OMLX_*` the client gets `base_url="${OMLX_BASE_URL}"` and doctor reports the key/model as not configured (from reading, not run; A-012, Q2).
- `--quick` trades away the quality gate (ADR-0003).

## Alternatives considered
Keeping `OPENAI_*` in the shipped yaml and documenting local use as an override (the state before 9ee3226).

## Evidence
- `regitel.yaml` lines 7-14, 28; `regitel/config.py` `_resolve_env` lines 119-128.
- `regitel/graphs/research_graph.py` lines 29-49; `regitel/cli.py` `--quick` options (lines 403-404, 484-485).
- `tests/test_research_runtime.py` `test_quick_scan_config_caps_expensive_fanout_without_mutating_original`.
- README "Local LLM inference"; QUICKSTART "Local LLM Inference"; commits 9ee3226, 5030e31.
