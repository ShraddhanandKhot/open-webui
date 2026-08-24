# Knowledge Excel Converter (Multi-Collection, Async)

| Field | Value |
|------|--------|
| Type | tool |
| Author | you |
| Created | TBD |
| Version | 4.0 |
| OWUI version | 0.4.0 |
| Status | stable |
| Clients | shared |

## What it does

Async tool that lists Knowledge collections, finds Excel files in a chosen collection, converts them to RAG-friendly `.md`, indexes the converted version back into that collection, and optionally removes the raw xlsx. Async HTTP avoids self-request timeouts when the tool calls its own Open WebUI instance.

## When to use

- Excel files in Knowledge need to be converted for better RAG retrieval
- Multi-collection conversion workflows
- Avoid sync HTTP self-calls that time out inside OpenWebUI

## Setup

1. Import `tool.py` into OpenWebUI Tools.
2. Install requirements: `pandas`, `openpyxl`, `httpx`.
3. Configure Valves / auth as required by the tool (API access to the same OpenWebUI instance).
4. Attach to models that manage Knowledge ingestion.

## Notes

- Prefer this async version over older sync converters when calling back into the same OWUI host.

## Changelog

- 4.0 — existing implementation migrated into folder layout
