# HTTP JSON API surface checklist

## Authn / authz
- [ ] Every state-changing route authenticates
- [ ] Object-level authz on ids in path/body
- [ ] Service-to-service credentials not reusable from browsers

## Injection & parsing
- [ ] SQL/NoSQL queries parameterized
- [ ] Template/partial rendering encodes untrusted fields
- [ ] Deserializer limits (depth, size) in place

## SSRF & egress
- [ ] User-supplied URLs pass allowlist / block link-local and metadata ranges
- [ ] Redirects not followed into internal ranges
- [ ] Webhooks signed and rate-limited

## Abuse
- [ ] Rate limits on auth and export endpoints
- [ ] Bulk export requires elevated role + audit log
- [ ] Pagination caps prevent full-table drain
