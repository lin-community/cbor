# cbor

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency **RFC 8949 CBOR** codec (`0.1.1`), built for `lin >= 0.22.0` with strict safety limits and deterministic encoding (ready for COSE / WebAuthn / Passkey / FIDO2 and embedded messaging).

## Features

- Full **RFC 8949** Major Types `0–7`:
  - `Unsigned(U64)` (Major 0), `NegInt(I64)` (Major 1, `-2^63..-1`)
  - `Bytes(List[U8])` (Major 2), `Text(String)` (Major 3, strict UTF-8 validation)
  - `Array(List[CborValue])` (Major 4), `Map(List[CborMapEntry])` (Major 5)
  - `Tag(U64, ^CborValue)` (Major 6)
  - Simple values & IEEE 754 floats (Major 7): `Bool`, `Null`, `Undefined`, `Float(F64)` (half `f16` / single `f32` / double `f64`)
- **Deterministic / Canonical encoding** (`EncodeDeterministic` / `DecodeDeterministic`, RFC 8949 §4.2.1): shortest-form integer/length/float encodings, bytewise lexicographic map-key sorting, duplicate-key rejection, and indefinite-length rejection.
- **Anti-bomb safety caps** with overflow-safe subtraction bounds (`len - off >= need`):
  - `MAX_CBOR_DEPTH = 32`
  - `MAX_CBOR_ITEMS = 65536`
  - `MAX_CBOR_BYTES = 16 MiB`
- Zero external dependencies, zero `unsafe`, zero FFI; passes `native`, `x86_64-linux`, `wasm32-wasi`, and `js-none`.

## Non-Goals

- Does not represent negative integers below `-2^63` (returns `.IntegerOverflow` cleanly rather than wrapping).
- Does not decode unassigned simple values (`<20`, `24..31` invalid byte) or reserved additional info (`28/29/30`).
- Does not perform schema/serde reflection (operates on `CborValue` trees; zero `std.json` dependency).

## Quick Example

```lin
import cbor

let key = cbor.CborValue.Map([
    cbor.CborMapEntry{ key: cbor.CborValue.Unsigned(1u64); val: cbor.CborValue.Unsigned(2u64) },
    cbor.CborMapEntry{ key: cbor.CborValue.Unsigned(3u64); val: cbor.CborValue.NegInt(-7) },
])
let bytes = try cbor.EncodeDeterministic(key)
let decoded = try cbor.DecodeDeterministic(bytes.AsSlice())
```

## License

Apache-2.0
