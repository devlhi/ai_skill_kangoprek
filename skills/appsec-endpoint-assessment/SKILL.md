---
name: appsec-endpoint-assessment
description: "Perform language-agnostic defensive security assessments of web apps, APIs, auth flows, and services against OWASP Top 10, ASVS, BOLA/IDOR, injection, SSRF, and cryptographic weaknesses."
---

# Application & Endpoint Security Assessment (AppSec / Pentest Review)

Language-agnostic defensive security assessment workflow for web apps, APIs, services, and auth flows against OWASP Top 10 and ASVS weaknesses.

## 1. Attack Surface & Trust Boundary Mapping
- Inventory all entrypoints: HTTP routes/controllers, REST/GraphQL/MCP/RPC endpoints, webhooks, public links, OAuth/SSO callbacks, CLI/IPC handlers, and background workers consuming external data.
- Map privilege tiers (unauthenticated, API-key/token, regular user/tenant, admin, internal service) and verify every route enforces middleware/guards before handler logic executes.

## 2. Authentication, Cryptography & Credential Hygiene
- **Secret Storage & Comparison**: Hash passwords with Argon2id/bcrypt/scrypt; store API keys and tokens hashed (HMAC-SHA256/SHA-256), display raw secrets only once at creation, enforce expiration/revocation, and compare secrets with constant-time primitives (`hash_equals`, `timingSafeEqual`, `hmac.compare_digest`).
- **Session & OAuth/JWT**: Enforce PKCE (`S256`), exact redirect URI & issuer validation, refresh-token rotation with replay detection, explicit JWT algorithm pinning (reject `none` / alg confusion), `HttpOnly` + `Secure` + `SameSite` cookies, and step-up re-authentication for destructive or security-configuration actions.
- **Browser & Transport Headers**: Verify CSRF defenses, strict CORS allowlists (never reflect arbitrary `Origin` with credentials), `Cache-Control: no-store` on sensitive responses, CSP, HSTS, and clickjacking protection (`frame-ancestors` / `X-Frame-Options`).

## 3. Authorization & Tenant Isolation (BOLA / IDOR / Mass Assignment)
- **Object-Level Access Control**: Scope every lookup, update, and delete by authenticated tenant/owner identity in the query/policy — never trust bare client-supplied IDs, filenames, or foreign keys.
- **Property-Level Access Control**: Bind request payloads to explicit allowlisted schemas/DTOs so privilege flags, roles, balances, timestamps, or ownership fields cannot be mass-assigned.

## 4. Injection, Deserialization & Outbound I/O Boundaries
- **Query & Command Sinks**: Audit raw SQL, NoSQL filters, LDAP, template rendering, and OS subprocess calls via `ast_grep`/`grep` to ensure parameterized queries and argument-array execution (never shell-interpolated user input).
- **XSS & Export Injection**: Check unescaped HTML sinks (`innerHTML`, `dangerouslySetInnerHTML`, `{!! !!}`, `|safe`) and neutralize CSV/spreadsheet formula prefixes (`=`, `+`, `-`, `@`, `\t`, `\r`).
- **SSRF, Path Traversal & Uploads**: Canonicalize file paths against an explicit base directory, validate upload content/size outside executable web roots, and validate outbound URLs (HTTPS-only, DNS resolution checks blocking loopback, link-local, metadata `169.254.169.254`, and private IPv4/IPv6 CIDR blocks).
- **Unsafe Deserialization**: Reject untrusted native serialization (`unserialize`, `pickle`, `yaml.load`, polymorphic JSON type gadgets).

## 5. Abuse Controls & Structured Reporting
- Enforce per-route and per-actor/IP rate limits on auth, token issuance, public endpoints, and write operations.
- Fail closed on errors without leaking stack traces, internal paths, or secrets; log security events with secret redaction.
- Report findings with: **Severity & CWE/OWASP class**, **Exact `file:line` & data-flow trace**, **Concrete Impact**, and **Minimal Defensive Patch + Regression Test**.
