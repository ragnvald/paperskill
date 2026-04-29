---
name: paperless-ngx
description: "Search and retrieve documents from a Paperless-ngx archive via REST API. Use when the user wants to find, read, or update documents stored in Paperless-ngx (for example: search by keyword or tag, fetch document content, or update document metadata)."
user-invocable: true
triggers:
  - "paperless"
  - "search documents"
  - "find document"
  - "fetch document"
  - "update metadata"
  - "paperless-ngx"
---

# Paperless-ngx

## Overview
Use this skill to query a Paperless-ngx instance and retrieve or update documents via its REST API using the bundled scripts.

## Prerequisites
- Set `PAPERLESS_URL` and `PAPERLESS_TOKEN` environment variables.
- Install Python 3.10+ and `requests`.

## Quick Start
```bash
python scripts/search.py --query "tax form" --limit 5
python scripts/fetch.py --id 123 --text
python scripts/update_meta.py --id 123 --add-tag important
```

## Tasks

### Search documents
Run `scripts/search.py` to find documents by keyword, tag, type, correspondent, or date.
`--query` performs server-side full-text search in Paperless-ngx, including OCR/content when the server index has it. No document contents are downloaded for searching.

Filters:
- `--query` full-text search string
- `--tag` tag name (repeatable)
- `--type` document type name
- `--correspondent` correspondent name
- `--after` created after (YYYY-MM-DD)
- `--before` created before (YYYY-MM-DD)
- `--limit` max results (default 10)
- `--json` output as JSON

Example:
```bash
python scripts/search.py --query "invoice" --tag receipts --after 2024-01-01 --limit 20
```

### Fetch documents
Run `scripts/fetch.py` to download files or print OCR/text content.

Options:
- `--id` document ID (required)
- `--out` output file path or directory
- `--text` print the document `content` field instead of downloading

Example:
```bash
python scripts/fetch.py --id 123 --out ./downloads/
```

### Update metadata
Run `scripts/update_meta.py` to change tags, title, or correspondent.

Options:
- `--add-tag` tag name to add (repeatable)
- `--remove-tag` tag name to remove (repeatable)
- `--title` new title
- `--correspondent` new correspondent name

Example:
```bash
python scripts/update_meta.py --id 123 --add-tag important --remove-tag inbox
```

## Typical Workflow
A common multi-step sequence: search for documents, verify the results, then fetch or update.

```bash
# 1. Search for matching documents
python scripts/search.py --query "Q1 invoice" --tag receipts --json

# 2. Verify: confirm the returned IDs and titles match expectations before proceeding.
#    If search returns no results, broaden filters or check spelling.

# 3. Fetch the document content to confirm it's the right one
python scripts/fetch.py --id 42 --text

# 4. Update metadata based on what you found
python scripts/update_meta.py --id 42 --add-tag reviewed --title "Q1 Invoice — Acme Corp"

# 5. Re-fetch to confirm the update applied correctly
python scripts/fetch.py --id 42 --text
```

**Validation checkpoints:**
- After search: confirm result count and document IDs before fetch or update.
- After update: re-fetch the document to verify changes took effect.
- If `update_meta.py` returns a 404, verify the document ID exists with `search.py`.

## Output
- Search output is a table by default with columns `id`, `title`, `created`, `correspondent`, `tags`, `document_type`.
- Use `--json` for machine-readable search results.

## Notes
- Authentication uses `Authorization: Token {PAPERLESS_TOKEN}`.
- Pagination is handled automatically.
- If text output is missing, OCR may still be processing. Reprocess in Paperless-ngx and retry.
- Full-text results depend on OCR/content availability, which is determined by Paperless-ngx settings and processing status.
