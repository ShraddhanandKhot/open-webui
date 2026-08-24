# Excel Generator

| Field | Value |
|------|--------|
| Type | tool |
| Author | TBD |
| Created | TBD |
| Version | 2.0 |
| OWUI version | TBD |
| Status | stable |
| Clients | shared |

## What it does

Creates styled Excel (`.xlsx`) workbooks from structured JSON (`sheets` / `columns` / `rows`), registers them in OpenWebUI files, and **instantly links** them into the `output` Knowledge Base via SQLite.

## When to use

- User asks for a generated spreadsheet / formatted workbook download
- Generated files should land in the `output` KB without waiting for a collector daemon

## Setup

1. Import `tool.py` into OpenWebUI Tools.
2. Install requirements: `openpyxl`.
3. Confirm the container/process can write to `./data/uploads` and read/write `./data/webui.db`.
4. Attach to the relevant model(s).

### Behavior notes

- Meta tags include `generated` (compatible with output-collection workflows).
- `_link_to_output_kb` creates the `output` KB if missing, then inserts into `knowledge_file`.
- Returns a structured `{ output, files }` payload for chat auto-attachment (same pattern as DOCX generator).

### Example `workbook_data`

```json
{
  "sheets": [
    {
      "name": "Project Inputs",
      "columns": ["Section", "Parameter", "Value", "Unit"],
      "rows": [
        {
          "Section": "Project Inputs",
          "Parameter": "Initial Investment",
          "Value": 5000000,
          "Unit": "INR"
        }
      ]
    }
  ]
}
```

## Notes

- DB path is hardcoded to `./data/webui.db` (typical OWUI data mount). Adjust if your deployment differs.
- Direct SQLite writes bypass the HTTP API; coordinate with any owui2kb/collector setup to avoid double-linking surprises.

## Changelog

- 2.0 — instant `output` KB linking; structured files return payload; Spryntworks info sheet row
- 1.0 — prior generator migrated into folder layout
