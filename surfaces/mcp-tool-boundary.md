# MCP / agent tool surface checklist

## Trust transition
- [ ] Document which tools are read-only vs side-effecting
- [ ] Side-effecting tools require explicit policy (who/what/where)
- [ ] Model output is never implicitly trusted as a capability grant

## Dangerous capability classes
- [ ] `shell` / `exec` — command construction is structured, not string-glued
- [ ] `fetch` / `http` — SSRF controls identical to backend SSRF policy
- [ ] `file read/write` — rooted to a workspace, no path escape
- [ ] `db` — parameterized only; no raw SQL from model text

## Output handling
- [ ] Tool results treated as untrusted when echoed back to prompts or logs
- [ ] Secrets redacted before tool transcripts leave the host

## Review questions
1. Where does input stop being data and start being an action?
2. Can a prompt alone reach that action without a human/policy gate?
3. What is the blast radius if the model is tricked?
