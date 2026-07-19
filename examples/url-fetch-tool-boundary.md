# Example boundary note: URL-fetch tool (sanitized)

**Surface:** agent tool `http_get(url: string)`  
**Concern:** CWE-918 class failure if URL is unrestricted  
**Status:** Educational example

## Intended behavior

Allow the agent to fetch documentation from an allowlisted set of public docs hosts.

## Failure mode

If `url` is passed straight to the HTTP client:

- Link-local / metadata endpoints may be reachable
- Internal admin HTTP services may be reachable on the host network
- `file://` or redirect chains may bypass naive filters

## Fix intent

- Allowlist hosts (or deny-all + explicit approvals)
- Block private/link-local/metadata CIDRs after DNS resolution
- Cap response size and time
- Do not follow redirects off-allowlist
- Log destination host for audit, redact query secrets

## Regression checks

- [ ] `http://127.0.0.1/` denied
- [ ] `http://169.254.169.254/` denied
- [ ] allowlisted public docs host still works
- [ ] redirect to internal host denied
