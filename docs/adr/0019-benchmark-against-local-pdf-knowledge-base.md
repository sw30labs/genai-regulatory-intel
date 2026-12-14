# ADR-0019: Benchmark DB coverage by fuzzy-matching against a local PDF Knowledge Base

## Status
Accepted (retrospective, inferred 2026-12-14)

## Context
The author has a folder of regulation PDFs per jurisdiction (the "Knowledge Base") and wants to measure how much of it the scans find.

## Decision
`regitel validate --against-kb PATH` and `regitel orphans --against-kb PATH` run `run_benchmark`: PyMuPDF extracts each PDF under `<root>/<Jurisdiction Knowledge Base>/*.pdf` (folder→id map in `pdf_extract.py`, including `PCI DSS` and `WEF Knowldedge Base` "original typo preserved"), and each PDF is matched to DB regulations by title, filename (`SequenceMatcher`) or name-in-first-5000-chars, threshold 0.3. Coverage, unmatched KB docs (gaps) and DB-only regulations (extras) are reported. The relevance keyword list is still the pentest list (`extract_pentest_keywords`), while the CLI labels it "AI-relevant".

## Consequences
### Positive
- Gives a rough recall measure against a trusted corpus.

### Negative
- The "AI-relevant" metric actually counts penetration-testing keywords, so it does not measure AI coverage (from reading; Q4).
- Fuzzy matching at 0.3 is loose; scores are indicative only.
- The KB is not in the repo; its provenance is unknown (A-014, Q9).

## Alternatives considered
Ground-truth datasets (TODO P2, not started).

## Evidence
- `regitel/validate/benchmark.py`; `regitel/validate/pdf_extract.py` lines 29-48, 108-150.
- `regitel/cli.py` `validate` lines 928-1026, `orphans` lines 1033-1195.
- TODO.md "[P2] Validation & Benchmarking"; commit 87c1d8e.
