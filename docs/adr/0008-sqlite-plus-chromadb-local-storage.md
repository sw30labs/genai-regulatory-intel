# ADR-0008: Local SQLite (SQLAlchemy) for structured data plus ChromaDB with on-device embeddings

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The tool needs structured, filterable records (jurisdictions, regulations, requirements, frameworks, change log, research runs) and natural-language search over them, for a single local user.

## Decision
- SQLite at `~/.regitel/data/regitel.db` via SQLAlchemy 2 declarative ORM, seven tables (`regitel/storage/database.py` "Schema v2: GenAI governance domain (replaces pentest-focused v1)"). List-valued fields are stored as JSON text columns.
- ChromaDB `PersistentClient` at `~/.regitel/data/chroma` with telemetry off, collections `regulation_texts`, `ai_governance_guidance`, `research_cache`. Embeddings come from a local sentence-transformers model (`all-MiniLM-L6-v2`, configurable `embedding.model`) wrapped as a Chroma `EmbeddingFunction`; README: "Embeddings via sentence-transformers (on-device)".
- `regitel db embed` builds a text summary per **active** regulation (and per requirement) from the DB metadata and adds it; `--force` re-embeds. Similarity is reported as `1 − distance`.
- Paths can be overridden in yaml; `.env.example` documents `REGITEL_*_PATH` variables (see Negative).

## Consequences
### Positive
- No services to run; data stays on the machine; embeddings cost nothing per call.
- Structured filters and semantic search share the same records.

### Negative
- Only metadata is embedded, not regulation text (ADR-0018).
- `research_cache` has no writer; `source_documents` has no writer.
- `.env.example` documents `REGITEL_DB_PATH`, `REGITEL_CHROMA_PATH`, `REGITEL_DOCUMENTS_PATH`, `REGITEL_LOG_LEVEL`, but nothing in `regitel/` reads them (grep, from reading).
- JSON-in-text columns make filters like `governance_theme` substring `LIKE` matches.
- `embed` without `--force` skips existing ids, so changed regulations keep stale vectors until a forced re-embed (from reading).

## Alternatives considered
Chroma's default embedding function (the sibling pentest repo relies on it, A-008); cloud embeddings (design doc `4.4 mentions `text-embedding-3-small` as a later upgrade).

## Evidence
- `regitel/storage/database.py` lines 42-176; `regitel/storage/vectorstore.py` lines 14-122; `regitel/storage/embeddings.py` lines 34-261.
- `regitel.yaml` `embedding`/`storage`; `.env.example` lines 22-32; `.gitignore` (`*.db`, `data/`).
- `tests/test_storage.py` (`TestVectorStoreManager`).
- README "Hybrid Storage", "Tech Stack"; commit 87c1d8e.
