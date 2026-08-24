# DOCX Generator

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

Generates styled Word (`.docx`) documents (title, headings, paragraphs, bullets, numbered lists, tables), registers them in OpenWebUI files, and **instantly links** them into the `output` Knowledge Base via SQLite. Can also export the current chat when `content` contains phrases like `this chat`.

## When to use

- User asks for a downloadable Word report or formatted document
- User asks to export / convert the current chat to DOCX
- Generated files should land in the `output` KB without waiting for a collector daemon

## Setup

1. Import `tool.py` into OpenWebUI Tools.
2. Install requirements: `python-docx` (OpenWebUI file models are provided by the runtime).
3. Confirm the container/process can write to `./data/uploads` and read/write `./data/webui.db`.
4. Attach to the relevant model(s).

### Behavior notes

- Footer branding: **OpenWebUI** / *Spryntworks*; gray page border.
- Meta tags on the file include `generated` (compatible with output-collection workflows).
- `_link_to_output_kb` creates the `output` KB if missing, then inserts into `knowledge_file`.

## Notes

- DB path is hardcoded to `./data/webui.db` (typical OWUI data mount). Adjust if your deployment differs.
- Direct SQLite writes bypass the HTTP API; coordinate with any owui2kb/collector setup to avoid double-linking surprises.

## Changelog

- 2.0 — instant `output` KB linking; Spryntworks footer; chat-export phrases; structured files return payload
- 1.0 — prior generator migrated into folder layout
