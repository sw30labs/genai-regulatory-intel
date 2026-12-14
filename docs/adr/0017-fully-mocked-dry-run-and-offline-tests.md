# ADR-0017: Fully mocked `--dry-run` and offline tests with fakes

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Live scans cost money and need keys; the pipeline and CLI still need to be exercised.

## Decision
`--dry-run` on `research`/`scan` swaps in `MockChatModel` (a LangChain `BaseChatModel` that recognises each agent by prompt text and returns canned GenAI-governance JSON, validator always passing) and `MockSearchTool`. Tests never call the network: they inject fake LLMs/clients (`SimpleNamespace` responses, fake `responses.create`, fake httpx client), use temp SQLite and Chroma directories, and monkeypatch the orchestrator. AGENTS.md: "prefer mock LLM/search utilities where possible so OpenAI calls are not required". There are 68 test functions in 12 modules (README says 42).

## Consequences
### Positive
- The graph, routing, persistence and CLI paths can be checked for free.
- Tests are deterministic.

### Negative
- Mock detection depends on exact prompt phrases; editing prompts can silently break dry-run (from reading).
- Vector store tests download the sentence-transformers model on first run (network needed despite "offline" intent, inferred).
- No CLI tests exist (`tests/test_cli/` and `tests/test_agents/` are empty packages; README's `tests/test_agents.py` does not exist).

## Alternatives considered
Recorded live fixtures; not used.

## Evidence
- `regitel/utils/mock_llm.py`; `regitel/tools/search.py` `MockSearchTool`; `regitel/graphs/research_graph.py` lines 119-125.
- `tests/` (all modules); AGENTS.md "Testing Guidelines"; QUICKSTART "Running Tests".
