# ADR-0016: Classify provider errors: quota exhaustion is fatal, other failures retry with backoff

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Transient connection errors are common on long scans; an exhausted OpenAI quota will fail every remaining call.

## Decision
`LLMProviderError(message, fatal=bool)` and `is_insufficient_quota_error` (matches "insufficient_quota" or "exceeded your current quota") live in `regitel/utils/llm_errors.py`. Research, validator and reflection calls retry up to 3 times with 1s/2s backoff; a quota error raises a fatal `LLMProviderError` immediately, other exhausted retries raise a non-fatal one. The batch orchestrator records the error per jurisdiction and stops the batch on a fatal one (ADR-0004). The OpenAI client itself also retries (`max_retries=3`).

## Consequences
### Positive
- Quota exhaustion ends the run quickly with a clear reason.
- Transient failures are retried in place.

### Negative
- Retry loops are duplicated in three agents rather than shared.
- Client-level and agent-level retries stack (up to 3×3 attempts per call, from reading).

## Alternatives considered
None documented.

## Evidence
- `regitel/utils/llm_errors.py`; `regitel/agents/research.py` lines 32-62; `regitel/agents/validator.py` lines 115-141; `regitel/agents/reflection.py` lines 89-116.
- `regitel/graphs/batch_orchestrator.py` lines 165-207; `regitel/utils/llm.py` line 86.
- `tests/test_validator_batching.py` `test_validate_node_does_not_approve_when_llm_fails`; commit 9ee3226 (`llm_errors.py` added).
