# api-threat-model-notes

Notes on **API and tool-boundary** security review.

Focus areas:

- Classic HTTP JSON APIs
- Admin/debug sidecars
- Agent/MCP-style tools that turn text into actions

## Why tool boundaries matter

A handler that treats model or user text as *data* is different from one that uses it to *execute*, *fetch*, or *change state*. Review work is mostly about finding where that transition happens without enough policy.

## Contents

- `surfaces/` — checklists per surface type
- `examples/` — sanitized boundary analyses

## Principles

1. Every powerful tool needs an allowlist and a caller policy
2. URLs, shell strings, and file paths from outside the trust boundary are hostile by default
3. Logs and errors should not become exfil channels
4. Write findings so maintainers can patch and regression-test

Defensive use only.
