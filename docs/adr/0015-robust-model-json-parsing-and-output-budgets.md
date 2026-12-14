# ADR-0015: Tolerant JSON parsing of model output plus strict output budgets in prompts

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
All agents exchange JSON with the model. Models wrap JSON in fences or prose and long outputs get truncated, especially on local models.

## Decision
`parse_model_json` (`regitel/utils/json_parse.py`) strips code fences, tries the whole text, then the first balanced object/array, then salvages complete items from a truncated array, logging head/tail on failure and returning `None`. Each agent wraps it with a shape guard (validator turns a list into a failed result with an error issue; reflection turns a list into "no actions"). Prompts cap output size: the extract prompt returns at most one regulation per query, at most 2 requirements, 3 controls, notes ≤180 characters; hosted search returns ≤5 compact results under a strict JSON schema. These came with 9ee3226 ("Improve scan stability").

## Consequences
### Positive
- Partial outputs still yield usable findings; malformed outputs fail safe.
- Smaller outputs reduce truncation and cost.

### Negative
- One regulation per query limits recall per search; coverage relies on query fan-out.
- Salvage can silently drop the truncated tail (logged as a warning only).

## Alternatives considered
Strict `json.loads` only; Responses structured output for every agent (used only for hosted search).

## Evidence
- `regitel/utils/json_parse.py` lines 10-159; `regitel/agents/validator.py` lines 17-37; `regitel/agents/reflection.py` lines 18-30.
- `regitel/utils/prompts.py` lines 105-113, 180-181; `regitel/tools/search.py` lines 67-125.
- `tests/test_json_parse.py`; `tests/test_agent_json_guards.py`; commit 9ee3226.
