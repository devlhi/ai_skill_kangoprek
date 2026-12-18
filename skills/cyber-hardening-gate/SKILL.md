---
name: cyber-hardening-gate
description: "Apply universal cybersecurity hardening and pre-release gates covering secrets hygiene, crypto/licensing integrity, reverse-proxy/server surface, and final static + security_scan verification."
---

# Cyber Hardening & Pre-Release Security Gate

Universal cybersecurity hardening and pre-release verification checklist for web servers, APIs, licensing/auth systems, and production deployments.

## 1. Secrets, Keys & Configuration Hardening
- Scan modified files and configs to ensure zero hardcoded API keys, private keys, JWT secrets, database credentials, or debug tokens are committed.
- Confirm production configs enforce `debug = false`, strict environment separation, minimal file/directory permissions, and non-predictable cryptographic keys (`CSPRNG` only — `random_bytes`, `crypto.randomBytes`, `secrets`).
- Verify sensitive secrets and signing keys are never exposed in client bundles, public endpoints, health checks, error payloads, or logs.

## 2. Infrastructure, Reverse-Proxy & Runtime Surface
- **Web Server / Proxy (Nginx, Caddy, Apache, Cloud)**: Block public access to dotfiles (`.env`, `.git`), internal storage, backup archives (`*.sql`, `*.tar.gz`), and debug routes; enforce TLS, request body size limits, and upstream timeouts.
- **Process & Container Least Privilege**: Avoid running app workers as `root`; isolate background workers/queues; restrict outbound network and filesystem write paths to required directories only.
- **Client / License / Integrity Controls**: Never rely solely on client-side checks for licensing, entitlements, pricing, or permissions — enforce cryptographic signatures (Ed25519/RSA-PSS/HMAC with server-held secrets) and server-side state validation with replay/clock-tamper protection.

## 3. Final Pre-Release Verification Gate
Before declaring a security-sensitive feature or release ready:
1. Run `security_scan` and `lsp` diagnostics on changed modules.
2. Run the project's static analyzer/linter and relevant unit/integration tests, including negative tests for unauthorized, malformed, replayed, and boundary inputs.
3. Explicitly list any required deployment actions (migrations, dependency install, reverse-proxy rules, worker restarts, secret rotation).
