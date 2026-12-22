# Ingestion Pipeline and OCR (`v2.3.1`)

The ingestion worker (`docintel-worker`) processes uploaded PDFs, DOCX, TXT, and PNG/JPG files inside a strict `512 MB` RAM budget on Render.

## Upload & Deduplication

1. **Validation**: Magic-byte sniffing verifies file type and enforces a `15 MB` size cap.
2. **Deduplication**: Per-tenant `SHA-256` hashing prevents duplicate storage and re-ingestion.
3. **Resilience**: ARQ jobs run with `max_tries=2`, and `_sweep_orphaned_jobs` recovers jobs stuck in processing for more than `15` minutes.

## 512 MB RAM Optimizations

- PyMuPDF runs with `low_memory_mode=True` and calls `store_shrink(100)` after each page to release decoded image/font buffers immediately.
- Raw file bytes are released promptly once parsed or handed off.

## Vision-First & 2-Signal PDF Scan/OCR Gate

- **Standalone Images**: PNG/JPG uploads route directly to Gemini Vision (`2.5-flash`) for chart, table, and text extraction.
- **PDF Pages**: Before trusting a PDF's embedded text layer, a zero-dependency 2-signal gate decides whether to route the page to Gemini Vision:
  - **Signal 1 (Image Coverage)**: Full-page raster image coverage `> 70%` of page area indicates a scanned page (even when a noisy scanner OCR layer is present).
  - **Signal 3 (Lexical / Symbol Anomaly)**: Flags mid-word symbols (`_MID_WORD_SYMBOL_RE`), erratic mixed-case OCR artifacts (`_MIXED_CASE_ANOMALY_RE`), and high weird-character ratios.

## Deterministic Text Cleaning (`_clean_extracted_text`)

Pages that pass the scan gate undergo deterministic normalization prior to chunking:
- Strips control and zero-width characters.
- Rejoins PDF line-break hyphenation without mutating names, numbers, or domain terms.

## Atomic `v1 -> v2` Versioning & Hard-Deletion Saga

- **Atomic Version Switch**: Re-uploading a document builds `v2` chunks while `active_version_id` remains on `v1`. Chunk-hash matching reuses unchanged embeddings to avoid redundant Jina API calls, then atomically switches `active_version_id` to `v2`.
- **Hard-Deletion Saga**: Deleting a document removes Postgres records, clears Supabase Storage objects, and evicts Redis tag-based cache keys to prevent stale-cache leaks.
