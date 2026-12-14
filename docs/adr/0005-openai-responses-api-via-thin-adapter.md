# ADR-0005: OpenAI Responses API through a thin in-house adapter, one shared model for all agents

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The agents were written against a LangChain-style `llm.invoke(messages).content` interface. The project moved to the OpenAI Responses API ("Initial RegIntel OpenAI Responses implementation", 87c1d8e).

## Decision
`OpenAIResponsesChatModel` (`regitel/utils/llm.py` lines 73-120) wraps `openai.OpenAI().responses.create`: system/developer messages become `instructions`, the rest is flattened into a role-labelled `input` string; `temperature` is sent only when configured (left null for GPT-5-class models); usage is attached to `response_metadata["usage"]`. The client is cached with `lru_cache` (`_get_llm`) and `get_agent_llm` returns the same model for every agent ("All agents share the same model"). `base_url` is optional, so any OpenAI-compatible endpoint can be used (ADR-0007). The docstring states the reason: "Keeping that small interface avoids a wider LangChain migration while still using Responses."

## Consequences
### Positive
- Minimal surface; agents did not need rewriting.
- Token usage, including cached and reasoning tokens, is captured per call (ADR-0014).

### Negative
- No per-agent model choice (the sibling pentest repo routes agents between cloud and local; this repo dropped that, A-003).
- Conversation history is flattened to text, so tool calls or multimodal input are not supported.
- `langchain`/`langchain-community` remain dependencies although only `langchain_core` message types are used here (from reading).

## Alternatives considered
A wider LangChain migration (explicitly avoided per the docstring); per-agent model routing (not adopted).

## Evidence
- `regitel/utils/llm.py` lines 55-162 (docstring lines 75-78).
- `tests/test_openai_responses.py` lines 30-69.
- `regitel/config.py` `LLMEndpointConfig` lines 17-32; `.env.example` (`OPENAI_MODEL=gpt-5.5`).
- Commit 87c1d8e.
