# Contributing to `blood-swift-mt`

`blood-swift-mt` is a zero-capability (`caps: []`), zero-float SWIFT FIN (MT103, MT940, MT950) message parser, builder, validator, and deterministic MT103 → ISO 20022 `pacs.008` field mapper written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Pure deterministic wire codec, validator, and CBPR+ mapper with zero `.Net`, `.Fs`, `.Clock`, or `.Process` host capabilities and zero production `needs {}` services.
- **Zero floating-point arithmetic:** All SWIFT comma-decimal amounts use exact integer minor units (`u64`) and 128-bit unsigned balance conservation checks.
- **Strict fail-closed FIN framing:** Enforce exact Block 1–5 structure, nested-brace depth limits, RFC 4122 UUIDv4 validation for Block 3 `{121:UETR}`, unambiguous `:NN:`/`:NNa:` Block 4 tags with `-}` termination, and exact MT940/MT950 balance conservation. Never trap on arbitrary or truncated bytes.
- **Keep benchmarks in `bench_tests.blood`:** So downstream `caps: []` consumers pass `blood check`.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --workers 4 --fail-under 85
```

Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
