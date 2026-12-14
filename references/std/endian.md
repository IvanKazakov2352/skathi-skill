# Endian

> Tells this machine's byte order and reverses the bytes of every element of a typed array.

Source: https://skathi.land/std/endian/

- Kind: Namespace (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Endian } from "skathi:binary";

/** This machine's byte order. */
readonly Endian.native: Endian
/** Reverses the bytes of every element in place. */
Endian.swap16(array: Uint16Array | Int16Array | Float16Array): void
Endian.swap32(array: Uint32Array | Int32Array | Float32Array): void
Endian.swap64(array: BigUint64Array | BigInt64Array | Float64Array): void
```

## Behavior

- `Endian.native` is `"little"` or `"big"`: this machine's byte order, which is the order a typed array stores its elements in.
- `swap16`, `swap32` and `swap64` reverse the bytes of every element in place. They return nothing and allocate nothing.
- A typed array over a subrange of a buffer swaps that subrange only.
- The module is the same on every platform.

## Examples

### Use big-endian samples on a little-endian machine

```ts
import { Endian } from "skathi:binary";

export function fromBigEndian(samples: Int16Array): Int16Array {
  if (Endian.native === "little") Endian.swap16(samples);
  return samples;
}

const word = new Uint16Array([0x1234]);
Endian.swap16(word);
word[0]; // 0x3412
```

## Edge cases

- An array whose elements are not of the function's size throws a `TypeError`: `Endian.swap16: the array must be a typed array of 2-byte elements`. A `DataView` and an `ArrayBuffer` throw too.

## Related

- [BinaryReader](binary-reader.md)
- [BinaryWriter](binary-writer.md)
