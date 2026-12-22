# RAG Pipeline and Guardrails (`v2.3.0`)

## Retrieval & Reranking

1. **Single-Turn Fast-Path**: Skips the LLM query-rewrite step when conversation history is empty, saving an extra round-trip.
2. **Hybrid Search**: Combines `1024`-dim `pgvector` HNSW cosine similarity with PostgreSQL `tsvector` GIN full-text search via Reciprocal Rank Fusion (RRF), scoped by `tenant_id`, `is_deleted=False`, and `active_version_id`.
3. **Cross-Encoder Reranking**: Top candidates are reranked using `jina-reranker-v2-base-multilingual`.
4. **Confidence-Gated Retry**: If the top reranker score falls below `RERANK_CONFIDENCE_THRESHOLD` (`0.25`), the pipeline triggers a 2-query expansion retry before deciding whether to abstain.

## 3-Tier Answer Routing & Prompt Isolation

- Retrieved chunks are wrapped in `<untrusted_context>` delimiters to isolate untrusted document text from system instructions.
- Queries are routed across 3 tiers:
  1. `document_grounded` — Answers synthesized strictly from retrieved chunks with clickable page citations.
  2. `general_knowledge` — Explanatory/workspace responses using `<workspace_inventory>` and scope guards (when `strict_doc_only=False` or for workspace/greeting queries).
  3. `abstained` — Safe abstention when evidence is below threshold (default `strict_doc_only=True`).

## Deterministic Grounding Verification & Streaming

- `grounding_verifier.py` verifies numeric claims and entities against retrieved chunks before finalizing.
- The SSE `done` event emits structured `confidence_pct` and `confidence_level` fields for UI badge rendering.
- `POST /api/chat/feedback` supports thumbs-up/down feedback and purges the corresponding Redis query cache entry on negative feedback.
- Chat history is lazy-paginated (`limit=10`).

## Evaluation Benchmarks (Evidence-Level, from `BENCHMARK_REPORT.md` & `README.md`)

| Benchmark / Workload | Metric | Observed Result |
| --- | --- | --- |
| 42-question FinanceBench / TAT-QA / DocVQA | Dense Recall@5 / MRR | `0.875` / `0.829` |
| 42-question FinanceBench / TAT-QA / DocVQA | Hybrid+Rerank Recall@5 / MRR | `0.900` / `0.820` |
| 42-question FinanceBench / TAT-QA / DocVQA | Numeric / Span Match | `59.5%` |
| 42-question FinanceBench / TAT-QA / DocVQA | LLM-Judge Correct | `73.8%` |
| 42-question FinanceBench / TAT-QA / DocVQA | Grounding Pass Rate | `83.3%` |
| 42-question FinanceBench / TAT-QA / DocVQA | Latency (p50 / p95) | `5164 ms` / `14674 ms` |
| Locust (`POST /api/chat/stream`) | Median / p95 Latency | `960 ms` / `2700 ms` |
