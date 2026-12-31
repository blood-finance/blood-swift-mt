# `blood-swift-mt` — Agent & Contributor Guide

SWIFT FIN Blocks 1–5 parser/serializer, MT103/MT940/MT950 integer codecs, 128-bit balance conservation, and CBPR+ `pacs.008` mapping (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_swift_mt.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `amount.blood` — Exact integer SWIFT comma-decimal amount parser/formatter
- `fin.blood` — SWIFT FIN Block 1–5 framing and tag-block parser
- `types.blood / messages.blood` — Typed MT103/MT940/MT950 structs, balance verification, and CBPR+ mapping
- `swift_mt_tests.blood / bench_tests.blood` — Roundtrip, conservation, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero floats.
- Verify MT940/MT950 opening + statement lines == closing balance in exact 128-bit integer minor units.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
