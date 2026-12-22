# System Architecture

The platform separates a Next.js frontend, a stateless FastAPI API service, and an ARQ background ingestion worker across free-tier cloud services, backed by Supabase PostgreSQL (`pgvector`), Supabase Storage, and Upstash Redis.

## End-to-End Topology

```mermaid
flowchart LR
    U["Client (Next.js 16 + React 19 + Tailwind CSS v4)"] -->|"REST + SSE + X-Access-Code"| API["FastAPI API (docintel-api on Render)"]
    API -->|"Enqueue Job (TLS)"| R["Upstash Redis (Queue, Cache, Rate Limits)"]
    API -->|"Upload Raw Bytes"| S3["Supabase Storage (S3 Bucket: ink)"]
    R -->|"Dequeue Job"| W["ARQ Worker (docintel-worker on Render, 512 MB RAM)"]
    W -->|"Read File"| S3
    W -->|"Vision OCR / Text Extraction"| GEM["Gemini (2.5-flash / flash-lite)"]
    W -->|"Embeddings (1024-dim)"| JINA["Jina AI (jina-embeddings-v3)"]
    W -->|"Write Chunks + Atomic v1->v2"| PG["Supabase PostgreSQL (pgvector HNSW + tsvector GIN)"]
    API -->|"Hybrid RRF + Rerank + Grounding"| PG
    API -->|"Rerank"| JINA
    API -->|"Grounded Stream"| GEM
```

## Component Stack

| Layer | Technology | Notes |
| --- | --- | --- |
| Frontend | Next.js 16, React 19, Tailwind CSS v4 | Deployed on Vercel; auto-deploy disabled via `frontend/vercel.json` in favor of CI-gated deploy hook |
| API Server | FastAPI, SQLAlchemy Async (`asyncpg`), `uv` | `docintel-api` on Render |
| Ingestion Worker | ARQ, PyMuPDF, Tesseract 5 | `docintel-worker` on Render (`512 MB` RAM budget); exposes `/health` on port `8001` |
| Vector & Full-Text DB | Supabase PostgreSQL | `1024`-dim `pgvector` HNSW + `tsvector` GIN + Reciprocal Rank Fusion (RRF) |
| Object Storage | Supabase Storage | S3 path-style bucket `ink` |
| Queue / Cache / Limits | Upstash Redis (TLS) | ARQ job queue, tag-invalidated query cache, per-tenant & per-IP sliding-window rate limiters |
| Embeddings & Reranking | Jina AI | `jina-embeddings-v3` and `jina-reranker-v2-base-multilingual` |
| LLMs & Vision | Google Gemini (+ Groq / Anthropic interfaces) | `2.5-flash` (main & vision) and `gemini-flash-lite-latest` (fast) |

## Shared HTTP Connection Pooling (`http_pool.py`)

Outbound API calls to Gemini, Jina, and external providers share a persistent `httpx.AsyncClient` pool (`max_connections=50`, `max_keepalive_connections=20`) in `http_pool.py` to avoid repeated TCP/TLS handshakes per request.

## Multi-Tenant Isolation

- Every document, version, and chunk record is scoped by `tenant_id` and `active_version_id`.
- Retrieval queries filter `tenant_id`, `is_deleted=False`, and `active_version_id` at the database layer before RRF fusion and reranking.
