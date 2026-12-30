# wang-protobuf

English | [简体中文](README-CN.md)

Protocol Buffers proto3 wire-format codec in pure Wang (hex byte windows).

- Writer/Reader: varint, zigzag (`sint32`/`sint64`), fixed32/fixed64, length-delimited string/bytes/message, packed repeated varints, unknown-field skipping.
- Field helpers omit proto3 defaults (`0`, `false`, `""`, empty bytes).
- Negative int32/int64 are encoded as ten-byte sign-extended varints.
- Schema/descriptor generation and float/double bit conversion are not included.

## Checked wire API

`NewReader(hex)` validates hexadecimal input. A failed read latches
`Reader.Error` and stops at the start of the failed field. Always check
`ReaderOk(reader)` before using a zero/empty return value; `BytesAtEnd` also
stops loops on error. Varints are bounded to ten bytes; lengths, tag numbers,
wire types and fixed-width windows are checked. Protobuf groups (wire types
3 and 4) remain unsupported. Non-minimal but representable varints are
accepted. Text decoding does not claim strict UTF-8 validation.

Use `WriteUnsignedVarint(writer, value: uint64)` and
`ReadUnsignedVarint(reader) → uint64` to preserve the full uint64 range.
The existing signed APIs encode and decode full two's-complement bit patterns;
`WriteSint64` / `ReadSint64` handle both signed extrema with unsigned ZigZag.
Fixed64 signed bit patterns round-trip; ReadFixed32 exposes unsigned bits.

`ReadPackedVarintsChecked(hex)` returns `Ok`, `Error`, and `Values`.
Invalid packed fields produce no partial values. Legacy list-only
`ReadPackedVarints` returns an empty list on malformed input; prefer the
checked result for external inputs. Writer field-number validation, descriptor
generation, strict string UTF-8, and float/double conversion are separate work.

Wang 1.0.9 macOS arm64 focused validation:
`wang test tests --strict -j 1` and `wang test tests --native --strict -j 1`,
each 9/9 (including full-width golden bytes and malformed/truncated fields).
No production cross-language generated-code compatibility is claimed.


2026-12-29: canonical Wang `const` declarations and a branch-selected
wang-bytes dependency locked to `44e15f7b388dbb69010033fe22d0ef0464b548de`.
The previous tag stays unchanged. Strict Mac arm64 VM/native 9/9 each.

## Canonical owner-safe source

Code-visible aliases `Protobuf` and `ByteCodec`; Git distribution identity and historical tags unchanged. Exact ByteCodec e5fda831df8bcdfb8f518cdf58fb2223ad042fce, canonical v3 lock SHA-256 94fe4c30a81dac6bc4d8e22e3858f6cc3855a55abf1149d4724d519a9eeb36c3. Reader/Writer mutation occurs in owning methods; existing free APIs delegate and preserve cursor/first-error/bit-pattern semantics. Protobuf decoder intentionally retains prior permissive zero-extended varint acceptance (8000), not the separate shortest-only Varint contract. CWANG=0 strict retirement compiler19f2689 ownership clean, original nine local wire cases plus independent state/first-error/overlong test actual. No descriptor/production or new native claim.
