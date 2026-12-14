# ADR-0012: Domain model centred on GenAI governance and the `ai_specific` vs applied-by-analogy distinction

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The repo targets GenAI/agentic-AI governance for Tier 1 banks. The prompts state the author's thesis: "The friction of getting AI through a Tier 1 bank is NOT driven by AI-specific regulation. It's driven by pre-existing regulatory machinery … being applied to AI" (`regitel/utils/prompts.py` lines 15-20). TODO.md records a "Domain pivot — Full rewrite from penetration testing to GenAI/agentic AI governance".

## Decision
Every regulation carries `ai_specific` (true only for instruments created for AI; false for existing rules applied by analogy) and `governance_themes` tags. Requirements use a fixed `RequirementType` taxonomy (model risk management, data residency, AI inventory, explainability, third-party risk, transparency/disclosure, human oversight (`human_overview`), fair lending, automated decision-making, ICT third party, security controls, general), plus `AIGovernanceScope`, `EntityType` and EU-AI-Act-style `RiskTier`. Control frameworks record inventory/explainability/human-oversight/data-governance/third-party flags and `binding`. Prompts, validator and reflection all stress the `ai_specific` check; the validator prompt names the only instruments it treats as truly AI-specific (EU AI Act, FINMA 08/2024, NYDFS AI guidance, Colorado AI Act). Queries, exports, `matrix`, `frameworks` and `gaps` are built on these fields.

## Consequences
### Positive
- Answers the question the author cares about ("is this new AI law or old rules applied to AI?") directly in the data.
- Fixed enums make cross-jurisdiction matrices possible.

### Negative
- The thesis and the hard-coded list of "truly AI-specific" instruments are baked into prompts; they bias classification and need maintenance as laws change (A-013).
- The ORM stores enums as free strings, and the CLI `gaps` matrix uses `transparency` and `human_oversight`, which are not `RequirementType` values, so those columns are always empty (from reading; Q6).
- Leftover pentest naming remains (`pyproject.toml` description, `regitel/__init__.py` docstring, benchmark field names).

## Alternatives considered
Keeping the pentest/TLPT domain model (the sibling repo). Replaced here.

## Evidence
- `regitel/models/domain.py` lines 19-252; `regitel/storage/database.py` lines 55-121.
- `regitel/utils/prompts.py` lines 10-45, 166-171, 196-200, 224-226.
- `regitel/cli.py` `gap_analysis` lines 1393-1512; TODO.md line 14; `tests/test_models.py`.
- Commit 87c1d8e.
