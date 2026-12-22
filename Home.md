# Document Intelligence Platform Wiki

Technical engineering documentation for **Document Intelligence Platform** (`v2.3.1`), a multi-tenant, memory-bounded Hybrid RAG platform for ingesting PDFs, Word documents, text files, and scanned images with verifiable page-level citations.

## Documentation Pages

- [[Architecture]] — System topology, deployment split, shared HTTP connection pooling, and multi-tenant isolation.
- [[Ingestion and OCR]] — `512 MB` RAM worker tuning, 2-signal PDF scan/OCR gate, deterministic text cleaning, atomic `v1 -> v2` switching, and hard-deletion saga.
- [[RAG and Guardrails]] — Hybrid pgvector HNSW + `tsvector` GIN search, RRF + Jina Reranker, confidence gating, 3-tier routing, deterministic grounding verification, and evaluation benchmarks.
- [[CI/CD and Security]] — Branch protection, CI-gated Vercel/Render deployments, CodeQL, Dependabot, Secret Scanning, `ACCESS_CODES`, and sliding-window rate limits.

## Repository

- Source: [Dilipsahu01/document-intelligence-plateform](https://github.com/Dilipsahu01/document-intelligence-plateform)
