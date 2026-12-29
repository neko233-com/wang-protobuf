---
name: wang-protobuf
description: "Encode/decode checked proto3 wire fields using bounded hex windows."
---

<!-- wang-library-agent-skill:v1 -->
# wang-protobuf

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-protobuf`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `804bfc3f65f86f2b2292c3a4b2f49edf7e25feae` (reviewed source, not a release tag).
- Catalog source evidence: `804bfc3f65f86f2b2292c3a4b2f49edf7e25feae` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `protobuf = { git = "https://github.com/neko233-com/wang-protobuf", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import protobuf;`. Do not silently update an existing lock.

## Choose the API

`NewWriter`, `NewReader`, `ReaderOk`, `WriteTag`, `WriteInt64`, `WriteBytesRaw`

- Check ReaderOk before treating zero/empty defaults as data; stop on sticky malformed/truncated input and preserve unknown-field handling.

## Boundaries

- No schema/descriptor compiler, float/double conversion or groups. Hex buffers are not streaming large binary transport.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/CheckedWire.test.wang`, `tests/Protobuf.test.wang`.
- Example from repo root: `wang test tests/CheckedWire.test.wang --strict -j 1` and `wang test tests/CheckedWire.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
