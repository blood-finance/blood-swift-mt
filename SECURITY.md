# Security Policy (`blood-swift-mt`)

> **Pre-Alpha / Unaudited:** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Do not deploy in production interbank payment or reconciliation systems without an independent security and protocol audit.

## Security Scope

High-priority issues for `blood-swift-mt` include:
- FIN block framing or brace-nesting smuggling (`{1:...}` through `{5:...}`, trailing-byte bypasses, or ambiguous continuation lines starting with `:` or `-` in Block 4)
- Amount parsing bypasses (`.` decimal acceptance, excess fractional digits, whitespace/sign injection, or integer overflow in `u64` minor units)
- MT940 / MT950 balance conservation bypasses (`opening + credits - debits != closing`, currency mismatch, or `RC`/`RD` sign inversion)
- Decoder traps, panics, OOB reads, or malformed Block 3 `{121:UETR}` / LT address / BIC acceptance

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer.
