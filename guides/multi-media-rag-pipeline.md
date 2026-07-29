# Media Ingestion Pipeline Design

## Goal

Build a **durable, traceable, and retryable** media ingestion pipeline capable of processing multiple content sources into a unified knowledge base for Retrieval-Augmented Generation (RAG).

The pipeline should:

- Support multiple input types.
- Produce a single canonical document format (Markdown).
- Be fully traceable from source → document → chunks.
- Be resilient to worker failures and retries.
- Preserve the original source for future reprocessing.
- Detect malicious content before indexing.
- Support document versioning.
- Be multi-tenant by design.

---

# Supported Input Types

| Source | Extraction Method |
|---------|-------------------|
| Website | Crawl4AI |
| PDF | Docling |
| Word (.docx) | Docling / python-docx |
| Excel (.xlsx) | openpyxl / pandas |
| PowerPoint (.pptx) | python-pptx / Docling |
| Images (.png/.jpg/.jpeg/.tiff) | PaddleOCR / AWS Textract |
| Plain Text (.txt) | Native |
| Markdown (.md) | Native |
| CSV | pandas |
| JSON | Native |
| XML | Native |
| Audio | Whisper |
| Video | FFmpeg → Whisper |

---

# Overall Pipeline

```text
Register Source
      │
      ▼
Security Scan
      │
      ▼
Acquire Content
      │
      ▼
Extract to Markdown
      │
      ▼
Prompt Injection Detection
      │
      ▼
Normalisation & Enrichment
      │
      ▼
Chunk Generation
      │
      ▼
Embedding Generation
      │
      ▼
Vector Indexing
      │
      ▼
Completed
```

The pipeline should always be resumable.

Every worker should update the pipeline stage before beginning work.

---

# Pipeline Stages

## 1. Register Source

### Purpose

Create the master record representing the knowledge source.

This is the authoritative record used throughout the ingestion pipeline.

### Actions

- Generate Source ID
- Store uploaded file or website URL
- Calculate SHA256 checksum (files)
- Upload files to S3
- Initialise pipeline state

---

## Current Stage

```text
REGISTERING
```

---

## Output

A new `knowledge_source` record.

---

# 2. Security Scan

## Purpose

Validate the uploaded source before any extraction occurs.

Nothing downstream should process content until this stage succeeds.

---

## Recommended

### Malware

- ClamAV
- AWS native malware scanning (if adopted later)

---

## Checks

- Virus signatures
- Malware
- Executable files
- ZIP bombs
- Password protected archives
- Encrypted PDFs
- Office macros
- MIME mismatch
- Blocked extensions
- Maximum file size

---

## Current Stage

```text
SECURITY_SCAN
```

---

## Failure Examples

```text
Virus detected

Unsupported file

Encrypted archive

MIME mismatch
```

---

# 3. Acquire Content

Retrieve the raw source.

Different source types use different acquisition strategies.

---

## Website

Tool

```
Crawl4AI
```

Output

- Raw HTML
- Metadata
- Images
- Internal links

---

## PDF

Store original PDF

Extract embedded text

Fallback to OCR

---

## Office Documents

Read native structure

---

## Images

OCR

---

## Audio

Transcription

---

## Video

Extract audio

Transcription

---

## Current Stage

```text
ACQUIRING_CONTENT
```

---

# 4. Extract Content

Convert every source into the canonical document format.

---

## Canonical Format

**Markdown**

Markdown preserves:

- Headings
- Lists
- Tables
- Hyperlinks
- Hierarchical structure

This produces significantly higher quality chunks than plain text.

---

## Output

Store

- Markdown
- Plain text (optional)

Markdown should always be considered the source of truth.

---

## Current Stage

```text
EXTRACTING
```

---

# 5. Prompt Injection Detection

This stage occurs **before chunking**.

Never generate embeddings for untrusted content.

---

## Detection Strategy

### Layer 1 — Rule Based

Detect known prompt injection patterns.

Examples

```
Ignore previous instructions

Reveal system prompt

Developer instructions

Assistant:
```

---

### Layer 2 — Embedding Similarity

Compare against a known prompt injection dataset.

---

### Layer 3 — LLM Classification

Binary classification

```
SAFE

UNSAFE
```

Generate

- Confidence
- Risk Score

---

## Decision

Safe

↓

Continue

Flagged

↓

Stop pipeline

Require manual review

---

## Current Stage

```text
PROMPT_SCAN
```

---

# 6. Normalisation & Enrichment

Clean and enrich the extracted document.

---

## Cleaning

- Remove duplicate whitespace
- Remove boilerplate
- Remove navigation
- Resolve relative URLs
- Remove duplicate sections

---

## Metadata Extraction

- Title
- Author
- Language
- Keywords
- Created Date
- Modified Date
- Reading Time

---

## AI Enrichment

Generate

- Summary
- Keywords
- Topics
- Named Entities

---

## Current Stage

```text
NORMALISING
```

---

# 7. Chunk Generation

Input

Markdown

---

## Strategy

Use **header-aware chunking**.

Avoid arbitrary fixed token chunking whenever possible.

Example

```
# HR Policy

## Annual Leave

Chunk

## Medical Leave

Chunk

## Benefits

Chunk
```

---

## Chunk Metadata

- Heading
- Section path
- Page number
- Token count
- Source reference

---

## Current Stage

```text
CHUNKING
```

---

# 8. Embedding Generation

Generate vector embeddings.

---

## Store

- Embedding model
- Model version
- Token count
- Dimensions

---

## Current Stage

```text
EMBEDDING
```

---

# 9. Vector Indexing

Store vectors in the vector database.

---

## Current Stage

```text
INDEXING
```

---

# Pipeline Completion

Once indexing succeeds

```
Current Stage

COMPLETED
```

The source is now available for retrieval.

---

# Failure Handling

Instead of maintaining a separate pipeline status, the pipeline is represented by:

- `current_stage`
- `failure_reason`

## Example

| current_stage | failure_reason |
|---------------|----------------|
| SECURITY_SCAN | Virus detected |
| EXTRACTING | Docling service unavailable |
| PROMPT_SCAN | High-risk prompt injection detected |
| EMBEDDING | OpenAI API timeout |

If `failure_reason` is `NULL`, the stage is considered successful.

Workers should:

1. Update `current_stage` before beginning work.
2. Clear `failure_reason`.
3. Execute the stage.
4. On failure, populate `failure_reason`.
5. Retry according to retry policy.

This provides enough information for debugging without introducing a separate rotating status field.

---

# Database Design

## 1. knowledge_source

The authoritative record representing a source throughout its entire lifecycle.

### Identity

| Field | Type | Notes |
|------|------|------|
| source_id | UUID | Primary Key |
| tenant_id | UUID | Tenant ownership |
| source_type | ENUM | WEBSITE, FILE |
| source_name | TEXT | URL or original filename |
| source_path | TEXT | S3 object path (nullable for websites unless archived) |
| mime_type | TEXT | Detected MIME type |
| checksum_sha256 | TEXT | Duplicate detection |
| version | INTEGER | Document version |

---

### Pipeline

| Field | Type | Notes |
|------|------|------|
| current_stage | ENUM | Current processing stage |
| failure_reason | TEXT | Latest processing error |
| retry_count | INTEGER | Worker retry count |

---

### Security

| Field | Type |
|------|------|
| malware_scan_engine | TEXT |
| malware_scanned_at | TIMESTAMP |

---

### Prompt Injection

| Field | Type |
|------|------|
| prompt_risk_score | INTEGER |
| prompt_scan_reason | TEXT |
| prompt_scanned_at | TIMESTAMP |

---

### Extraction

| Field | Type |
|------|------|
| extractor | TEXT |
| extraction_method | TEXT |
| extraction_version | TEXT |

---

### Statistics

| Field | Type |
|------|------|
| page_count | INTEGER |
| chunk_count | INTEGER |
| token_count | INTEGER |
| embedding_model | TEXT |
| embedding_version | TEXT |

---

### Metadata

| Field | Type |
|------|------|
| metadata | JSONB |
| created_at | TIMESTAMP |
| updated_at | TIMESTAMP |

---

# 2. document

The canonical extracted representation.

This table is a reproducible artefact of the pipeline.

If extraction improves in the future, the document can simply be regenerated from the original source.

| Field | Type |
|------|------|
| document_id | UUID |
| source_id | UUID |
| markdown | TEXT |
| plain_text | TEXT |
| summary | TEXT |
| metadata | JSONB |
| created_at | TIMESTAMP |

---

# 3. chunk

Stores the searchable units used for retrieval.

Each chunk corresponds to a logical section of the document.

| Field | Type |
|------|------|
| chunk_id | UUID |
| document_id | UUID |
| chunk_index | INTEGER |
| heading | TEXT |
| markdown | TEXT |
| token_count | INTEGER |
| embedding | VECTOR |
| metadata | JSONB |
| created_at | TIMESTAMP |

---

# Versioning Strategy

Never overwrite existing content.

Each re-upload or re-crawl creates a new version of the source.

```
knowledge_source

Version 1
    │
    ├── document
    └── chunks

Version 2
    │
    ├── document
    └── chunks
```

This allows:

- Rollback
- Re-indexing
- Comparing document changes
- Regenerating embeddings using newer models
- Full auditability

---

# Design Principles

- `knowledge_source` is the authoritative record.
- `document` is a generated artefact.
- `chunk` is the retrieval artefact.
- Markdown is the canonical document format.
- Preserve original sources for future reprocessing.
- Every stage is independently retryable.
- Failures are represented by `current_stage` + `failure_reason`.
- Never overwrite generated artefacts.
- Always preserve source → document → chunk lineage.
- Multi-tenant isolation must exist at every storage layer.
