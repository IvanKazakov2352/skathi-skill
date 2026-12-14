# CRC32

> Computes the CRC-32 checksum that zlib and PNG use, in one call or over data that arrives in pieces.

Source: https://skathi.land/std/crc32/

- Kind: Namespace (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { CRC32 } from "skathi:binary";

/** CRC-32 as zlib and PNG compute it. `seed` is the CRC of the bytes before these. */
CRC32.compute(bytes: Bytes, seed?: number): number
CRC32.create(): { update(bytes: Bytes): void; digest(): number; }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bytes` | `BufferSource` | An `ArrayBuffer`, a typed array or a `DataView`. |
| `seed` (optional) | `number` | The CRC of the bytes before these, to continue a checksum. Default: `0`. |

Returns: The checksum as an unsigned 32-bit `number`.

## Behavior

- `CRC32.compute(bytes)` is CRC-32 as zlib and PNG compute it. The check value of the ASCII text `123456789` is `0xcbf43926`.
- `seed` chains calls: `CRC32.compute(b, CRC32.compute(a))` is the CRC of `a` followed by `b`.
- `CRC32.create()` returns an object with `update(bytes)` and `digest()`, for data in pieces. `digest()` returns the CRC of everything passed to `update` so far.
- The module is the same on every platform.

## Examples

### One call, chained calls and a stream

```ts
import { CRC32 } from "skathi:binary";

const utf8 = (text: string) => new TextEncoder().encode(text);

CRC32.compute(utf8("123456789")); // 0xcbf43926
CRC32.compute(utf8("56789"), CRC32.compute(utf8("1234"))); // 0xcbf43926

const stream = CRC32.create();
stream.update(utf8("1234"));
stream.update(utf8("56789"));
stream.digest(); // 0xcbf43926
```

### Checksum data that arrives in chunks

```ts
import { CRC32 } from "skathi:binary";

export async function checksum(chunks: AsyncIterable<Uint8Array>): Promise<number> {
  const crc = CRC32.create();
  for await (const chunk of chunks) crc.update(chunk);
  return crc.digest();
}
```

## Edge cases

- A `bytes` argument that is not an `ArrayBuffer`, a typed array, a `DataView` or a `NativeBuffer` throws a `TypeError`; a freed `NativeBuffer` throws `InvalidStateError`.

## Types

### Bytes

Bytes read in place: a `NativeBuffer` freed by then throws `InvalidStateError`.

```ts
export type Bytes = BufferSource | NativeBuffer;
```

## Related

- [CRC64](crc64.md)
- [BinaryWriter](binary-writer.md)
