# PDF Generator

| Field | Value |
|------|--------|
| Type | tool |
| Author | TBD |
| Created | TBD |
| Version | TBD |
| OWUI version | TBD |
| Status | stable |
| Clients | shared |

## What it does

Generates PDF reports (via fpdf) and stores them through OpenWebUI file APIs.

## When to use

- User asks for a downloadable PDF report/artifact

## Setup

1. Import `tool.py` into OpenWebUI Tools.
2. Install requirements: `fpdf` (and OpenWebUI file model availability in runtime).
3. Confirm file create/download works on the target deployment.
4. Attach to the relevant model(s).

## Notes

- Original file had no `.py` extension; preserved content as `tool.py`.
- No OpenWebUI docstring header was present; fill Author/Version when known.

## Changelog

- TBD — existing implementation migrated into folder layout
