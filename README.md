# PC Logistics Optimizer

Automated pipeline for processing employee transfer/relocation orders (APE-style placement lists) and feeding them into a logistics optimization model. Built for parsing scanned/OCR'd PDF transfer lists, geocoding plant locations, and preparing structured data for route/cost optimization.

## Overview

Each cycle, a transfer list PDF (e.g. `APE-2026 LIST-N (WITH CHANGE OF LOCATION).pdf`) is published listing employees, their grade, current plant/location, new plant/location, new function, and remarks. This project extracts that data reliably from difficult, non-standard PDF layouts, resolves plant names to geographic coordinates, and produces a clean dataset ready for downstream optimization.

## Why this exists

The source PDFs are scanned documents with an OCR text layer — they have **no vector table grid** (no ruled lines/rects) and **no reliably extractable header row** (headers are often rendered as styled graphic boxes or garbled by OCR). Standard table-extraction libraries fail on this format. An earlier approach that flattened PDF text and asked an LLM to reconstruct the table from scratch worked poorly: it scrambled row order, hit LLM token/rate limits, and was expensive to run across a 12+ page document.

This project instead splits the problem into cheap, deterministic steps and uses an LLM only where semantic judgment is genuinely required.

## Architecture

```
PDF upload
    │
    ▼
FastAPI backend (/extract-transfers)
    - pdfplumber: extract_words() per page
    - cluster words into rows by vertical (top) position
    - filter to candidate data rows (first word is a 1–3 digit SN)
    - output compact "x0:word x0:word ..." row strings
    │
    ▼
n8n workflow
    - HTTP Request → /extract-transfers
    - Batch rows (~20–30 per batch)
    - LLM (Groq / llama-3.3-70b) splits each row into
      SN | EMPID | NAME | GRADE | CURRENT | NEW | FUNCTION | REMARKS
    - Parse pipe-delimited LLM output into structured records
    │
    ▼
Plant name extraction
    - Collect unique current_location / new_location values
    │
    ▼
Geocoding (OpenCage API)
    - One request per unique plant name, restricted to India
    - First-word query trimming for compound names (e.g. "DABHOL KLL" → "DABHOL, India")
    - Reject country-level fallback matches; accept district-level and above
    - Manual override table for names that still fail (misspellings, informal names)
    │
    ▼
Coordinate assembly
    - Map each transfer's from/to location back to its geocoded lat/long
    │
    ▼
/optimize
    - Downstream logistics optimization (routing/cost — implementation outside this repo's scope)
```

## Why this design

| Problem | Solution |
|---|---|
| No vector table grid in PDF | Geometry-based row clustering from `extract_words()`, not `extract_table()` |
| No reliable header row | Row filter by "starts with numeric SN" instead of header keyword matching |
| LLM column-splitting was expensive and scrambled rows | LLM only receives pre-clustered, position-annotated rows — not raw flattened text — cutting token usage significantly and eliminating row-scrambling |
| Ambiguous multi-word plant names (e.g. "DABHOL KLL") vs. real multi-column boundaries | Delegated to the LLM (semantic understanding) rather than pure coordinate-boundary heuristics, which proved unable to distinguish the two reliably |
| Free geocoding rate limits (Nominatim 429s) | Switched to OpenCage (2,500 req/day free tier, built for automated use) |
| Geocoding wrong-country / low-confidence matches | `countrycode=in` restriction + confidence filtering, with a manual override table for known-bad names |

## Backend: `/extract-transfers`

FastAPI endpoint. Accepts a PDF as multipart form data (`file` field) and returns clustered, filtered row data per page — no column-parsing or geocoding logic lives here; that's handled downstream in n8n.

```bash
curl -X POST https://<your-ngrok-url>/extract-transfers \
  -F "file=@transfer-list.pdf"
```

Response shape:

```json
{
  "source_filename": "APE-2026-LIST-2.pdf",
  "page_width": 597.85,
  "num_pages": 2,
  "pages": [
    {
      "page_number": 1,
      "rows": [
        "48.2:1 64.1:17788 134.2:ARJUNMS 227.3:E3 261.1:ADIYAKAMANGALAM 382.8:DABHOL 413.5:KLL 506.4:O&M"
      ]
    }
  ],
  "total_candidate_rows": 35
}
```

Debug endpoints (not in the main path, kept for troubleshooting extraction issues on new PDF layouts):

- `POST /debug-header-row` — dumps clustered rows with header-likeness scoring
- `POST /debug-detected-boundaries` — column boundary detection diagnostics (legacy; superseded by LLM-based column splitting)

## n8n Workflow

| Node | Purpose |
|---|---|
| PDF source | Trigger / file upload |
| HTTP Request → `/extract-transfers` | Fetch clustered row data |
| Batch Rows | Group rows into ~20–30 row batches |
| LLM (Groq) | Split each row into structured fields |
| Parse LLM output | Convert pipe-delimited text → JSON |
| Plant name extraction | Build unique location set |
| Loop Over Items → Wait → `coordinates1` | Rate-limited geocoding via OpenCage |
| Coordinate correction | Confidence filtering + manual overrides |
| Coordinate assembly | Attach lat/long to each transfer record |
| `/optimize` | Downstream optimization (external) |

## Setup

1. **Backend**: run the FastAPI service locally, expose it via ngrok for n8n to reach it.
   ```bash
   pip install -r requirements.txt --break-system-packages
   uvicorn app.main:app --reload
   ngrok http 8000
   ```
2. **Geocoding**: sign up for a free [OpenCage](https://opencagedata.com) API key.
3. **LLM**: Groq API key for `llama-3.3-70b-versatile` (or swap for another provider in the LLM node).
4. **n8n**: import the workflow, set the ngrok URL in the HTTP Request node, add API credentials.

## Known limitations

- ngrok free tier URLs change on restart — update the n8n HTTP Request node URL each time.
- A small number of plant names may fail geocoding entirely (obscure villages, inconsistent OCR spelling) and require manual coordinate entry in the override table.
- Column-boundary/positional extraction assumes a consistent scan layout; a PDF from a materially different source/template may need recalibration of the row-clustering tolerance.
- Compound location values with unusual suffix codes (e.g. facility-type abbreviations) can occasionally get mis-split during LLM column parsing — worth spot-checking `Parse LLM output` against the source PDF for new document batches.

## License

Internal / unlicensed — adapt as needed.
```
