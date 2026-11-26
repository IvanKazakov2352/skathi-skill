# VarInt

> Encodes and decodes arrays of integers as LEB128 variable-length bytes, with optional zigzag for signed values.

Source: https://skathi.land/std/var-int/

- Kind: Namespace (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { VarInt } from "skathi:binary";

VarInt.encodeAll(values: ArrayLike<number>, zigzag?: boolean): Uint8Array
VarInt.decodeAll(bytes: BufferSource, zigzag?: boolean): Float64Array
VarInt.size(value: number, zigzag?: boolean): number
```

| Parameter | Type | Description |
| --- | --- | --- |
| `values` | `ArrayLike<number>` | An array or a typed array of integers within ±2^53. |
| `zigzag` (optional) | `boolean` | Map signed integers to unsigned ones first (0, -1, 1, -2 become 0, 1, 2, 3), as Protocol Buffers' `sint` types do. Needed for negative values. Default: `false`. |

## Behavior

- `encodeAll` returns the LEB128 bytes of every value, one after another: seven bits a byte, low bits first, the high bit set on every byte but a value's last.
- `decodeAll` reads every value in `bytes` to the end and returns them as a `Float64Array`.
- `size` returns the bytes one value takes: 1 for 0 to 127, 2 up to 16383, and so on.
- Pass the same `zigzag` to `encodeAll`, `decodeAll` and `size`.
- To read a known number of values from the middle of a buffer, use [BinaryReader](binary-reader.md)'s `varUints(count)`.
- The module is the same on every platform.

## Examples

### Round-trip signed values

```ts
import { VarInt } from "skathi:binary";

const bytes = VarInt.encodeAll([0, 300, -1, 2 ** 40], true);
VarInt.decodeAll(bytes, true); // Float64Array [0, 300, -1, 1099511627776]

VarInt.encodeAll([300]); // Uint8Array [0xac, 0x02]
VarInt.size(300); // 2
VarInt.decodeAll(new Uint8Array([0xe5, 0x8e, 0x26, 0x7f])); // Float64Array [624485, 127]
```

## Edge cases

- `encodeAll` and `size` throw a `RangeError` for a value that is not an integer, is beyond ±2^53, or is negative without `zigzag`.
- `decodeAll` throws a `RangeError` for a value cut short by the end of `bytes`, a value longer than 64 bits, or a value beyond ±2^53. The message gives the byte the value starts at.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array, a `DataView` or a `NativeBuffer` throws a `TypeError`; a freed `NativeBuffer` throws `InvalidStateError`.

## Related

- [BinaryReader](binary-reader.md)
- [BinaryWriter](binary-writer.md)
