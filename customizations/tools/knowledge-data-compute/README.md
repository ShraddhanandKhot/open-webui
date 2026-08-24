# Knowledge Data Compute (Async)

| Field | Value |
|------|--------|
| Type | tool |
| Author | you |
| Created | TBD |
| Version | 1.0 |
| OWUI version | 0.4.0 |
| Status | stable |
| Clients | shared |

## What it does

Performs exact computations (sum, count, mean, min, max, group-by) on tabular data stored as `.converted.md` files in Knowledge collections. Use this for totals, counts, or aggregations — do not compute these mentally in the model.

## When to use

- Any numeric aggregation over Knowledge-stored converted tables
- Cross-checks of financial or operational figures from RAG corpora

## Setup

1. Import `tool.py` into OpenWebUI Tools.
2. Install requirements: `httpx`.
3. Configure Valves for OpenWebUI API access.
4. Ensure source data has been converted (e.g. via Knowledge Excel Converter) to `.converted.md` where applicable.
5. Attach alongside models that answer quantitative questions from Knowledge.

## Notes

- Designed to be the source of truth for arithmetic over Knowledge tables.

## Changelog

- 1.0 — existing implementation migrated into folder layout
