# cbor

[English](README.md) | 简体中文

纯 Lin 零外部依赖 **RFC 8949 CBOR** 编解码库（`0.1.1`，`lin >= 0.22.0`），内置确定性规范编码、严格 UTF-8 校验与防炸弹硬边界，适用于 COSE / WebAuthn / Passkey / FIDO2 与跨端协议通信。

## 核心特性

- 完整支持 **RFC 8949** 主类型 `0–7`：
  - `Unsigned(U64)`（主类型 0）、`NegInt(I64)`（主类型 1，范围 `-2^63..-1`）
  - `Bytes(List[U8])`（主类型 2）、`Text(String)`（主类型 3，严格 UTF-8 校验）
  - `Array(List[CborValue])`（主类型 4）、`Map(List[CborMapEntry])`（主类型 5）
  - `Tag(U64, ^CborValue)`（主类型 6）
  - 简单值与 IEEE 754 浮点（主类型 7）：`Bool`、`Null`、`Undefined`、`Float(F64)`（半精度 `f16` / 单精度 `f32` / 双精度 `f64`）
- **确定性规范编码**（`EncodeDeterministic` / `DecodeDeterministic`，RFC 8949 §4.2.1）：最短整数/长度/浮点编码、按编码字节字典序排列 Map 键、拒绝重复键与不定长编码。
- **防炸弹硬上限**（全路径采用无溢出减法边界 `len - off >= need`）：
  - `MAX_CBOR_DEPTH = 32`
  - `MAX_CBOR_ITEMS = 65536`
  - `MAX_CBOR_BYTES = 16 MiB`
- 零外部依赖、零 `unsafe`、零 FFI，全通过 `native`、`x86_64-linux`、`wasm32-wasi`、`js-none` 零告警检查。

## 非目标与边界

- 不表示小于 `-2^63` 的负整数（安全返回 `.IntegerOverflow`，不会静默回绕）。
- 严格拒收未分配简单值（`<20` 或非法的 `ai=24`）及保留附加信息（`28/29/30`）。
- 不依赖 `std.json`，专注纯 `CborValue` 树编解码（零传递阻塞）。

## 许可协议

Apache-2.0
