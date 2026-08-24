# OpenRouter Usage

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

Queries OpenRouter usage/billing related information using an API key supplied via Valves or environment.

## When to use

- Operators need usage visibility for OpenRouter-backed models

## Setup

1. Import `tool.py` into OpenWebUI Tools.
2. Install requirements: `requests` (and pydantic, provided by OWUI).
3. Set Valve `OPENROUTER_API_KEY`, or rely on env `OPENROUTER_API_KEY`.
4. Never commit real API keys.

## Notes

- Prefer Valves / env over hardcoding credentials.

## Changelog

- TBD — existing implementation migrated into folder layout
