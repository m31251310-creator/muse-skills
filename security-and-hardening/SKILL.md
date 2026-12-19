---
name: security-and-hardening
description: Harden code against vulnerabilities with threat-model-first checks. Use when handling user input, auth, sessions, file uploads, webhooks, external APIs, personal data, dependencies/supply chain, or LLM features; complements read-only security patrol with code-level controls.
---

# 安全加固

Source: addyosmani/agent-skills security-and-hardening (MIT, 125,647 stars, updated 2026-12-19; checked 2026-12-19). Learned as a self-written method summary after safety scan; no upstream installer, script, or command was executed — only the method below.

## When to Use
Building anything that accepts untrusted input, manages auth/sessions, stores sensitive data, integrates external services, accepts uploads/webhooks, audits dependencies, or adds LLM features. Treat every external input as hostile, every secret as sacred, every authorization check as mandatory.

## Threat Model First (5 minutes)
1. **Map trust boundaries** — where untrusted data crosses in: HTTP, forms, uploads, webhooks, third-party APIs, queues, **LLM output**, and local values that look internal (another process's argv/env, filenames, job payloads). Trust follows who *wrote* a value, not the channel.
2. **Name the assets** — credentials, PII, payment data, admin actions, money movement.
3. **STRIDE each boundary** — Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation of privilege; one mitigation each.
4. **Write abuse cases next to use cases** — "how would I misuse this?" becomes the first test.

## Three-Tier Boundaries
- **Always:** validate external input at the boundary; parameterize all queries; encode output (framework auto-escaping, never bypass); HTTPS externally; hash passwords (bcrypt ≥12/scrypt/argon2); security headers; httpOnly+secure+sameSite session cookies; run the package manager's native audit on the committed lockfile before release.
- **Ask first:** new auth flows, new categories of sensitive data, new external integrations, CORS changes, upload handlers, rate-limit changes, elevated permissions.
- **Never:** commit secrets; log sensitive data; trust client-side validation; disable security headers; eval/innerHTML with user data; sessions in localStorage; stack traces to users.

## Key Controls
- **Access control:** check authorization on every request, not just authentication — the user must own the specific resource (IDOR).
- **SSRF:** user-influenced URLs get scheme/host allowlists, resolve all DNS records and reject private/reserved addresses (incl. cloud metadata IP), forbid redirects; note the DNS-rebinding TOCTOU gap for high-risk surfaces.
- **Destructive paths:** delete/move/overwrite targets from payloads or other processes need resolved path under an allowlisted root, at least one level below it, plus ownership evidence read before the operation. Shape checks prove form, not authorization. On refusal, log and stop — never fall back to a broader path.
- **Rate limiting:** strict on auth (~10/15min); in-memory counters silently multiply across instances — use a shared store once multi-process.
- **Secrets:** from environment only; placeholder example file committed, real env files gitignored; grep the staged diff. A secret that reached a remote is compromised — rotate first, then purge history.
- **Supply chain:** one lockfile/manager, pinned; block dependency install scripts before first execution and approve minimally; triage audit findings by reachability, never auto-apply forced fixes; audits only match known advisories — review new/typosquatted packages, lockfile diffs, provenance.
- **Privacy:** classify fields (non-personal/PII/sensitive), collect only against a stated purpose, retention TTL + working deletion incl. backups/caches, export/correct/delete support, auditable consent. Data you don't hold can't be breached.
- **LLM features:** model output is untrusted input (never into eval/SQL/shell/DOM/file paths); untrusted text can carry instructions — enforce permissions in code, not prompts; keep secrets/PII/full system prompt out of context; scope tool permissions, validate tool arguments, confirm destructive actions, cap tokens/rate/recursion.

## Red Flags
Input concatenated into queries/commands/HTML; destructive target guarded only by shape check; secrets in code/history; endpoints without auth checks; wildcard CORS with credentials; auth rate limiting absent or per-instance; stack traces exposed; competing lockfiles or blanket-approved install scripts; server fetches without allowlist; LLM output into DOM/SQL/shell; PII collected without purpose/retention/deletion path.

## Verification
Audit has no unmitigated reachable critical/high; no secrets in code/history; boundary validation everywhere; destructive ops verify root+depth+ownership after symlink resolution; authn+authz per endpoint; security headers present; generic errors; shared-store rate limiting; SSRF allowlists; LLM output validated/encoded; personal data classified, minimized, deletable end-to-end.
