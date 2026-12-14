# ADR-0010: Two-tier validation: rule pre-checks, then batched LLM validation that fails closed

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Extracted findings can lack a source URL, be misclassified, or be hallucinated. A single large validator call over many findings risked truncated JSON.

## Decision
`validate_node` (`regitel/agents/validator.py`): (1) rule pre-checks with no LLM — missing `url`, `name`, `jurisdiction_id` or a requirement's `requirement_type` are errors; a missing `ai_specific` flag is a warning; if errors exceed half the findings, fail fast and reject all. (2) LLM validation in batches of `validator_batch_size` (default 4); each batch result is normalised (`_normalize_validation_result`): only known ids count, errors with an id reject that id, an error without an id rejects the whole batch, `passed = no errors`. Batches are merged and confidences averaged. LLM failures retry 3 times with backoff and then raise `LLMProviderError` (fatal on quota) — the validator never approves when the LLM is unavailable (tested). Unparseable output becomes a failed result with an error issue. The validator prompt defines severities (`error` blocks persistence, `warning`/`info` do not) and says "When in doubt, APPROVE with a warning".

## Consequences
### Positive
- Cheap deterministic checks run first; every persisted finding has a URL.
- Batching avoids truncation; failure modes reject rather than approve.

### Negative
- Validation depends on the model's own knowledge for "factual accuracy"; there is no fetch of the cited URL.
- The persister still approves every canonical finding when the approved list is empty (`persister.py` lines 293-296); this is fine after a fail-fast (all rejected) but would approve all if a validator returned neither list (from reading; Q7).

## Alternatives considered
Single unbatched validator call (the pre-9ee3226 behaviour per the commit's +237/− changes in `validator.py`, inferred); LLM-only validation.

## Evidence
- `regitel/agents/validator.py` lines 17-298; `regitel/utils/prompts.py` `VALIDATOR_SYSTEM`/`VALIDATOR_PROMPT` lines 189-264.
- `tests/test_validator_batching.py`; `tests/test_agent_json_guards.py`.
- `regitel/agents/persister.py` lines 283-304; commit 9ee3226 (`tests/test_validator_batching.py` added).
