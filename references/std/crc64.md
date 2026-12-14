# CRC64

> Computes a CRC-64 checksum as a `bigint`, in the XZ or the NVMe variant.

Source: https://skathi.land/std/crc64/

- Kind: Namespace (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { CRC64 } from "skathi:binary";

/** `"ecma"` is CRC-64/XZ (the ECMA-182 polynomial, as xz and Go compute it); `"nvme"` is CRC-64/NVME. */
CRC64.compute(bytes: Bytes, variant?: "ecma" | "nvme"): bigint
CRC64.create(variant?: "ecma" | "nvme"): { update(bytes: Bytes): void; digest(): bigint; }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bytes` | `BufferSource` | An `ArrayBuffer`, a typed array or a `DataView`. |
| `variant` (optional) | `"ecma" \| "nvme"` | Which CRC-64 to compute. Default: `"ecma"`. |

Returns: The checksum as an unsigned 64-bit `bigint`.

## Behavior

- `CRC64.create(variant?)` returns an object with `update(bytes)` and `digest()`, for data in pieces. `digest()` returns the CRC of everything passed to `update` so far.
- `compute` has no seed argument. Use `create()` to continue a checksum.
- The module is the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `"ecma"` | Supported | 0.7.0 | CRC-64/XZ: the ECMA-182 polynomial, as xz and Go compute it. The check value of `123456789` is `0x995dc9bbdf1939fa`. |
| `"nvme"` | Supported | 0.7.0 | CRC-64/NVME. The check value of `123456789` is `0xae8b14860a799888`. |

## Examples

### Both variants

```ts
import { CRC64 } from "skathi:binary";

const bytes = new TextEncoder().encode("123456789");

CRC64.compute(bytes).toString(16); // "995dc9bbdf1939fa"
CRC64.compute(bytes, "nvme").toString(16); // "ae8b14860a799888"

const stream = CRC64.create("nvme");
stream.update(bytes.subarray(0, 4));
stream.update(bytes.subarray(4));
stream.digest().toString(16); // "ae8b14860a799888"
```

## Edge cases

- A `variant` other than `"ecma"` or `"nvme"` throws a `TypeError`.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array, a `DataView` or a `NativeBuffer` throws a `TypeError`; a freed `NativeBuffer` throws `InvalidStateError`.

## Types

### Bytes

Bytes read in place: a `NativeBuffer` freed by then throws `InvalidStateError`.

```ts
export type Bytes = BufferSource | NativeBuffer;
```

## Related

- [CRC32](crc32.md)
- [i64, u64](integer-types-64.md)
