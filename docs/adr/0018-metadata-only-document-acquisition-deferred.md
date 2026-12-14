# ADR-0018: Store regulation metadata only; document acquisition stays a draft design

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
Semantic search over metadata can say which regulation exists but not what it says.

## Decision
The pipeline persists metadata only. Downloading, extracting, chunking and embedding the source documents is specified in `docs/DESIGN-document-acquisition.md` (Status: Draft, dated 2026-03-29) and listed as TODO P1 "Phase 7", but not implemented: `source_documents` has no writer, `IngestState` is unused, `documents_path` is configured but unused, and `regitel orphans` (without `--against-kb`) lists every regulation because none has a source document.

## Consequences
### Positive
- Keeps the research loop fast and simple.
- The schema and design are ready for a later ingest graph.

### Negative
- No deep "what does Article N say" queries.
- The design doc still describes the pentest-era system (Tavily-only search, "pentest requirements", `PENTEST_GUIDANCE`, a local Qwen 3.5 122B) and predates this repo's first commit (A-016).

## Alternatives considered
The full Phase 7 ingest graph (deferred).

## Evidence
- `docs/DESIGN-document-acquisition.md`; TODO.md "[P1] Document Acquisition & Ingestion (Phase 7)".
- `regitel/storage/database.py` `SourceDocumentRow`; `regitel/models/state.py` `IngestState`; `regitel/cli.py` `orphans` lines 1101-1123.
