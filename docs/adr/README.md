# Architecture Decision Records

These are **retrospective ADRs**, written on 2026-12-14 by reading the repository at `main` @ `5030e31` (`5030e3129538b6df72563c87141503b0b54b940c`, "Document local LLM inference setup in README and QUICKSTART", 2026-05-25). They record decisions that the code, configuration, docs and git history (all 4 commits on `main`) evidence; they were not written when the decisions were made. Where a rationale is not written down in the repo it is marked "(inferred)" and logged in [`../assumptions.md`](../assumptions.md) with an A-id. Code/doc contradictions and open questions noticed while reading are in that file under "Questions for Pedro". Nothing was run (no tests, no CLI).

Before this pass the repository had no ADRs; `docs/` held only `DESIGN-document-acquisition.md`, which stays the design record behind ADR-0018.

Format: Title; Status; Context; Decision; Consequences (positive/negative); Alternatives considered; Evidence.

## Index

| # | Title | Status | Link |
|---|-------|--------|------|
| 0001 | Click + Rich CLI (`regitel`) as the only user interface | Accepted (retrospective, inferred 2026-12-14) | [0001](0001-click-rich-cli-as-the-only-interface.md) |
| 0002 | LangGraph StateGraph for plan → research → validate → reflect → persist | Accepted (retrospective, inferred 2026-12-14) | [0002](0002-langgraph-research-pipeline.md) |
| 0003 | First-pass reflection quality gate, configurable and bounded | Accepted (retrospective, inferred 2026-12-14) | [0003](0003-configurable-reflection-quality-gate.md) |
| 0004 | Isolated per-jurisdiction batch scan with early stop on quota exhaustion | Accepted (retrospective, inferred 2026-12-14) | [0004](0004-isolated-per-jurisdiction-batch-scan.md) |
| 0005 | OpenAI Responses API through a thin in-house adapter, one shared model for all agents | Accepted (retrospective, inferred 2026-12-14) | [0005](0005-openai-responses-api-via-thin-adapter.md) |
| 0006 | Pluggable web search: OpenAI hosted web_search, Tavily, or mock | Accepted (retrospective, inferred 2026-12-14) | [0006](0006-pluggable-web-search-openai-tavily-mock.md) |
| 0007 | Support local OpenAI-compatible runtimes via OMLX_* variables and a --quick mode | Accepted (retrospective, inferred 2026-12-14) | [0007](0007-local-openai-compatible-runtime-and-quick-mode.md) |
| 0008 | Local SQLite (SQLAlchemy) for structured data plus ChromaDB with on-device embeddings | Accepted (retrospective, inferred 2026-12-14) | [0008](0008-sqlite-plus-chromadb-local-storage.md) |
| 0009 | Deterministic canonical regulation IDs for persistence and dedup | Accepted (retrospective, inferred 2026-12-14) | [0009](0009-deterministic-canonical-regulation-identity.md) |
| 0010 | Two-tier validation: rule pre-checks, then batched LLM validation that fails closed | Accepted (retrospective, inferred 2026-12-14) | [0010](0010-two-tier-validation-fail-closed.md) |
| 0011 | Persister upserts canonical findings and writes field-level diffs to change_log | Accepted (retrospective, inferred 2026-12-14) | [0011](0011-persister-upsert-and-changelog-event-stream.md) |
| 0012 | Domain model centred on GenAI governance and the ai_specific vs applied-by-analogy distinction | Accepted (retrospective, inferred 2026-12-14) | [0012](0012-ai-specific-vs-applied-classification.md) |
| 0013 | Jurisdiction profiles in jurisdictions.yaml with a built-in fallback and priority tiers | Accepted (retrospective, inferred 2026-12-14) | [0013](0013-yaml-jurisdiction-profiles-with-fallback.md) |
| 0014 | Record token and search usage per research run, with additive schema migration | Accepted (retrospective, inferred 2026-12-14) | [0014](0014-token-usage-accounting-per-run.md) |
| 0015 | Tolerant JSON parsing of model output plus strict output budgets in prompts | Accepted (retrospective, inferred 2026-12-14) | [0015](0015-robust-model-json-parsing-and-output-budgets.md) |
| 0016 | Classify provider errors: quota exhaustion is fatal, other failures retry with backoff | Accepted (retrospective, inferred 2026-12-14) | [0016](0016-provider-error-classification-and-retry.md) |
| 0017 | Fully mocked --dry-run and offline tests with fakes | Accepted (retrospective, inferred 2026-12-14) | [0017](0017-fully-mocked-dry-run-and-offline-tests.md) |
| 0018 | Store regulation metadata only; document acquisition stays a draft design | Accepted (retrospective, inferred 2026-12-14) | [0018](0018-metadata-only-document-acquisition-deferred.md) |
| 0019 | Benchmark DB coverage by fuzzy-matching against a local PDF Knowledge Base | Accepted (retrospective, inferred 2026-12-14) | [0019](0019-benchmark-against-local-pdf-knowledge-base.md) |
| 0020 | License the project under Apache License 2.0 | Accepted (retrospective, inferred 2026-12-14) | [0020](0020-apache-2-license.md) |

Related: [Assumptions register and questions for Pedro](../assumptions.md). Sibling codebase with its own ADRs: `sw30labs/pentest-regulatory-intel` (A-003).
