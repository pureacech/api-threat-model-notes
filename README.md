# api-threat-model-notes

Notes on **API and agent-tool boundary** security review.

## Why agents change the threat model

An HTTP handler and an MCP tool look different in product UI, but both can:

- execute commands  
- fetch URLs  
- read/write files  
- touch credentials  

Review work is mostly: **where does input stop being data and start being an action?**

## Contents

- `surfaces/http-json-api.md` — classic JSON API checklist  
- `surfaces/mcp-tool-boundary.md` — MCP / agent tool checklist  
- `examples/` — sanitized boundary notes (SSRF-class fetch, shell tools)

## Principles

1. Powerful tools need policy (who / what / where)  
2. URLs, shell strings, and paths from outside the trust boundary are hostile by default  
3. Write findings so maintainers can patch and regression-test  

Defensive use only.
