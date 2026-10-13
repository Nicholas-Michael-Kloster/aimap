# Security Policy

## Scope

aimap is an active network scanner for AI/ML infrastructure. Its threat model covers:

- **Attacker-controlled inputs**: `-target` CIDR ranges (expansion-DoS mitigated by the 65,536-host cap), `-list` target files, and scan output ingested from external sources.
- **Scanner HTTP client**: all HTTP is outbound to scanned targets. `InsecureSkipVerify: true` is intentional — arbitrary scan targets use self-signed certificates and aimap must not silently skip hosts.
- **Credential scanner output**: `enum_credentials.go` redacts extracted keys at 16 characters. Full key values are never written to disk or emitted in reports.

Out of scope: findings discovered on scanned third-party targets (those are the purpose of the tool, not vulnerabilities in it), and the AI/ML fingerprint accuracy / false-positive rate.

## Supported Versions

Only the current `main` branch receives security fixes.

## Reporting a Vulnerability

**Do not open a public GitHub issue for security findings.**

Email: nicholas@nuclide-research.com

Include:
- A description of the vulnerability and its impact.
- Steps to reproduce (command line, target spec, or a minimal reproducer).
- `aimap -version` output.
- Any suggested fix (optional).

You will receive an acknowledgement within 2 business days.

## Response SLAs

| Severity | Acknowledgement | Fix target |
|----------|-----------------|------------|
| Critical | 1 business day  | 7 days     |
| High     | 2 business days | 30 days    |
| Medium   | 5 business days | 90 days    |
| Low      | Best effort     | Next release |

## Known Design Decisions

- **`InsecureSkipVerify: true`**: The HTTP client disables TLS certificate verification. This is by design — aimap scans arbitrary internet hosts, the vast majority of which use self-signed or expired certificates. Disabling verification is the only way to reliably probe them. aimap is a scanner, not a browser.
- **CIDR expansion cap**: CIDR targets are capped at 65,536 hosts (a `/16`). Larger prefixes are rejected with an error at startup to prevent OOM in automation pipelines.
- **Response body limit**: HTTP response bodies are capped at 1 MB per request. This prevents memory exhaustion from large responses on probed targets.

## In-repo SSDF Practice Coverage

The following NIST SP 800-218 (SSDF v1.1) practices have in-repository evidence. This is not a compliance certification — SSDF is a process framework with no accreditation body.

| Practice | Evidence |
|----------|----------|
| PO.1.1   | This document (threat model, scope, posture, design decisions) |
| PO.3.2   | `.github/workflows/ci.yml` — pin Action versions to SHA for full PO.3.2 compliance (currently uses version tags) |
| PW.4.1   | `govulncheck ./...` step in CI (stdlib-only module; zero external deps) |
| PW.5.1   | No `shell=True` in any subprocess; no `exec.Command` in Go source; no hardcoded secrets; CIDR DoS mitigated by expansion cap |
| PW.7.2   | `go vet ./...` in CI |
| PW.8.1   | `go test -race -timeout 5m ./...` in CI |
| RV.1.1   | This document (contact, disclosure process, SLA) |
| RV.1.2   | `govulncheck ./...` in CI |
| RV.2.1   | Response SLA table above |

### GitHub Repository Settings to Enable

- **Branch protection on `main`**: require passing CI, require at least one reviewer approval, disallow direct pushes.
- **Secret scanning**: GitHub Advanced Security → Secret scanning → enabled.
- **Push protection**: prevents secrets from being committed.
- **Pin CI Action versions to commit SHAs** (replace `@v4`/`@v5` tags with full SHA) for supply chain integrity per NIST PO.3.2.
