# cbor

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency **RFC 8949 CBOR** codec (`0.1.5`), built for **Lin 0.22.0** (`lin >= 0.22.0`) with strict safety limits, deterministic encoding, and zero-copy streaming APIs (ready for COSE / WebAuthn / Passkey / FIDO2 and embedded messaging).

## Features

- Full **RFC 8949** Major Types `0–7`:
  - `Unsigned(U64)` (Major 0), `NegInt(I64)` (Major 1, `-2^63..-1`)
  - `Bytes(List[U8])` (Major 2), `Text(String)` (Major 3, strict UTF-8 validation)
  - `Array(List[CborValue])` (Major 4), `Map(List[CborMapEntry])` (Major 5)
  - `Tag(U64, ^CborValue)` (Major 6)
  - Simple values & IEEE 754 floats (Major 7): `Bool`, `Null`, `Undefined`, `Float(F64)` (half `f16` / single `f32` / double `f64`)
- **Deterministic / Canonical encoding** (`EncodeDeterministic` / `EncodeDeterministicInto` / `DecodeDeterministic`, RFC 8949 §4.2.1): shortest-form integer/length/float encodings, bytewise lexicographic map-key sorting, duplicate-key rejection, and indefinite-length rejection.
- **Zero-copy streaming API** (`CborReader` / `CborWriter`): stream decode and encode directly over `Slice[U8]` / `List[U8]` without building `CborValue` AST trees, with zero-allocation `SkipValue()`.
- **Anti-bomb safety caps** with overflow-safe subtraction bounds:
  - `MAX_CBOR_DEPTH = 32`
  - `MAX_CBOR_ITEMS = 65536`
  - `MAX_CBOR_BYTES = 16 MiB`
- Pure-Lin, zero external dependencies, zero FFI; `@NoGC` SWAR UTF-8 fast-path (`5/5` audited `// SAFETY:` annotations, verified with `--race` and `--ubsan`).

## Benchmarks (`0.1.5`, Lin 0.22.0)

Measured on `aarch64-macos` via `lin bench --opt speed --time 100ms --samples 3 .`:

| Benchmark | Median | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchDecodeCoseKey` | `1.9 us` | `38.7 MB/s` | `474 B` | `6` |
| `BenchEncodeDecodeMap64` | `27.1 us` | — | `6.3 KB` | `68` |
| `BenchDecodeAttestation4KB` | `11.3 us` | `348.9 MB/s` | `4.7 KB` | `19` |

## Non-Goals

- Does not represent negative integers below `-2^63` (returns `.IntegerOverflow` cleanly rather than wrapping).
- Does not decode unassigned simple values (`<20`, `24..31` invalid byte) or reserved additional info (`28/29/30`).
- Does not perform schema/serde reflection (operates on `CborValue` trees and `CborReader`/`CborWriter` streams; zero `std.json` dependency).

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
