# ADR-0009: Deterministic canonical regulation IDs for persistence and dedup

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The LLM invents `regulation_id` slugs (e.g. `eu-ai-act`, `eu-ai-act-art-50`), so the same regulation found by different queries or scans produced duplicate rows. Commit 9ee3226 is titled "Improve scan stability and canonical dedup".

## Decision
`regitel/utils/canonical.py` derives a stable id from authoritative signals instead of the LLM id: EU ELI URLs and "Regulation (EU) YYYY/N" → `eu-reg-YYYY-N`; CJEU case numbers; well-known names (AI Act, DORA, GDPR); and a hand-written table of per-jurisdiction references (PRA SS/PS, OCC bulletins, Fed SR letters, MAS notices, FINMA guidance/circulars, APRA CPS/CPG, Brazil CMN/BCB resolutions, OSFI guidelines, and keyword rules for others), falling back to `<jurisdiction>-<slug(name)>`. `canonical_match_keys` adds `id:`, `url:` (normalised, language suffix and fragment stripped, CELEX kept), `name:` and `short:` keys. The persister maps each finding onto an existing row by any key, or onto its stable id, and merges same-batch findings (ADR-0011). `db dedup` groups existing rows by `(jurisdiction, stable_regulation_id)`, keeps the highest-confidence/most-complete row, re-parents child rows with raw SQL and deletes the rest (dry-run by default).

## Consequences
### Positive
- Re-scans update rather than duplicate (tested for same-batch merge, URL/name match and no-op reconfirmation).
- IDs are readable and tied to official references.

### Negative
- The reference table is hand-maintained and jurisdiction-specific; new jurisdictions or reference styles fall back to name slugs.
- Keyword rules are coarse (e.g. any Austrian text containing "ai act" maps to `austria-reg-2024-1689`) and could merge distinct instruments (from reading).
- Dedup's raw SQL bypasses the ORM; requirements merged from duplicates are re-parented without checking for duplicate requirements.

## Alternatives considered
Trusting LLM ids, or name-only matching (the sibling pentest repo's ADR-0011 dedups by jurisdiction + normalised name). Replaced here by canonical identity.

## Evidence
- `regitel/utils/canonical.py` lines 10-302; `regitel/agents/persister.py` lines 53-138, 239-266; `regitel/storage/dedup.py` lines 31-196.
- `tests/test_canonical.py` (10 tests); `tests/test_persister_canonical.py` (3 tests); `tests/test_storage.py` `TestDeduplication`.
- Commit 9ee3226 (`canonical.py` +302, `persister.py` +306/−, `dedup.py` changes).
