# Excel Query Export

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

Query live Excel files (list, describe, filter, aggregate) and export results to downloadable `.xlsx` files.

## When to use

- User needs to inspect or filter Excel data on the server without downloading the whole workbook first
- User needs a shareable export URL for filtered/aggregated results

## Setup

1. In OpenWebUI: **Workspace → Tools** — create/import and paste `tool.py`.
2. Install requirements: `pandas`, `openpyxl`.
3. Configure Valves:
   - `excel_dir` — folder of source Excel files
   - `export_dir` — where exports are written
   - `export_base_url` — public URL that serves `export_dir`
   - `max_rows_returned` — chat preview row cap
4. Ensure nginx (or similar) serves `export_dir` at `export_base_url`.
5. Attach the tool to the relevant model(s).

## Notes

- Resolves files by basename under `excel_dir` (no path escapes).
- Do not commit real host IPs or secrets; keep them in Valves / env.

## Changelog

- 1.0 — existing implementation migrated into folder layout
