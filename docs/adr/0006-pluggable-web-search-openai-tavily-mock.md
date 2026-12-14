# ADR-0006: Pluggable web search: OpenAI hosted `web_search`, Tavily, or mock

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The research agent needs live search results (title, url, content, score). OpenAI's hosted `web_search` tool is not available on local OpenAI-compatible endpoints (QUICKSTART "Switch web search off OpenAI").

## Decision
`build_research_graph` picks the search tool from `research.search_provider`: `tavily` → `TavilySearchTool` (plain `httpx` POST to `https://api.tavily.com/search`, `TAVILY_API_KEY`); anything else → `OpenAIWebSearchTool` (unknown values log a warning and fall back to OpenAI); `--dry-run` → `MockSearchTool`. `OpenAIWebSearchTool` calls Responses with `tools=[{"type":"web_search"}]` (plus `filters.allowed_domains`), `tool_choice="required"` and a strict `json_schema` output of up to 5 compact results; the code comment says the 5-result cap avoids truncated/malformed JSON because the extractor only reads the top five. Both real tools return `[]` on error or missing key and expose `consume_usage()`. The code default is `openai` (`ResearchConfig`), but the shipped `regitel.yaml` sets `tavily` (commit 9ee3226).

## Consequences
### Positive
- Works with cloud and local LLMs; one result shape for the extractor.
- Search failures degrade to "no results" instead of aborting a jurisdiction.

### Negative
- Two defaults disagree: code/README/QUICKSTART say OpenAI hosted search, shipped `regitel.yaml` says Tavily, and `regitel doctor` marks any provider other than `openai` as a failed check (`cli.py` lines 1265-1266). Q2/Q3.
- `.env.example` does not mention `TAVILY_API_KEY`; with the shipped yaml and no key every search silently returns nothing (from reading).
- `include_domains` is supported by the tools but `research_node` never passes domains.

## Alternatives considered
Tavily-only (the sibling pentest repo's approach, per its ADR-0007); OpenAI-only. Both kept, selectable.

## Evidence
- `regitel/tools/search.py` lines 31-278 (cap comment lines 67-69); `regitel/graphs/research_graph.py` lines 119-143.
- `regitel.yaml` line 28; `regitel/config.py` line 58; `regitel/cli.py` lines 1265-1266.
- `tests/test_openai_responses.py` `test_openai_web_search_returns_research_result_shape`; `tests/test_search_tools.py`.
- Commits 87c1d8e (OpenAI search), 9ee3226 (Tavily tool +85 lines, yaml switched to tavily).
