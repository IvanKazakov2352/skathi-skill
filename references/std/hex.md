# Hex

> Converts bytes to hex text and back, prints a hex dump, and formats a number as `0x…`.

Source: https://skathi.land/std/hex/

- Kind: Namespace (skathi:encoding)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Hex } from "skathi:encoding";

/** Lines of offset, hex pairs and ASCII, as `xxd` prints them. `width` is bytes a line, 16 by default. */
Hex.dump(bytes: BufferSource, options?: { width?: number; offset?: number; }): string
/** `0x` and the digits, padded with zeros to `width` digits: `Hex.format(255, 4)` is `"0x00ff"`. */
Hex.format(value: number | bigint, width?: number): string
/** Lowercase hex, two digits a byte. */
Hex.encode(bytes: BufferSource): string
/** Either case. Throws a `SyntaxError` for an odd length or a character that is not a digit. */
Hex.decode(text: string): Uint8Array
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bytes` | `BufferSource` | An `ArrayBuffer`, a typed array or a `DataView`. |
| `text` | `string` | `decode`: hex digits, two a byte, in either case. |
| `options.width` (optional) | `number` | `dump`: bytes a line, from 1 to 256. Default: `16`. |
| `options.offset` (optional) | `number` | `dump`: the offset printed for the first byte. Default: `0`. |
| `width` (optional) | `number` | `format`: the least number of digits. Shorter values are padded with zeros. At most 64. Default: `no padding`. |

## Behavior

- `encode` writes lowercase, two digits a byte. `decode` reads either case.
- `dump` prints lines of offset, hex pairs and ASCII, the way `xxd` does. A byte that is not printable ASCII shows as `.`. Every line ends with a newline, and the last line is padded so the ASCII column lines up.
- `format` writes `0x` and the digits: `Hex.format(255, 4)` is `"0x00ff"`. It takes a `bigint` of any size. A negative value has the sign first: `Hex.format(-1n)` is `"-0x1"`.
- [Base16](base16.md) is `encode` and `decode` under the RFC 4648 name.
- The same on every platform.

## Examples

### Bytes to hex and back

```ts
import { Hex } from "skathi:encoding";

Hex.encode(new Uint8Array([0xca, 0xfe, 0x01])); // "cafe01"
Hex.decode("00FF10"); // Uint8Array [0, 255, 16]

Hex.format(255, 4); // "0x00ff"
Hex.format(-1n); // "-0x1"
Hex.format(2n ** 64n); // "0x10000000000000000"
```

### Log a packet

```ts
import { Hex } from "skathi:encoding";

const packet = new Uint8Array([0x48, 0x69, 0x21, 0x00]);
console.log(Hex.dump(packet, { width: 3, offset: 0x10 }));
// 00000010: 4869 21  Hi!
// 00000013: 00       .
```

## Edge cases

- `decode` throws a `SyntaxError` for an odd number of digits (`Hex.decode: 3 hex digits is not a whole number of bytes`) and for a character that is not a hex digit. Whitespace and a `0x` prefix are not skipped.
- `dump` throws a `RangeError` for a `width` outside 1 to 256, and for a `width` or an `offset` that is negative or not an integer.
- `format` throws a `RangeError` for a `number` that is not an integer or is beyond ±2^53. Pass a `bigint` for larger values.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`.
- A `text` argument that is not a string throws a `TypeError`.

## Types

### HexCodec

```ts
// `skathi:encoding`: bytes as text and back, and MIME types. The host installs the objects.
export interface HexCodec {
    /** Lowercase hex, two digits a byte. */
    encode(bytes: BufferSource): string;
    /** Either case. Throws a `SyntaxError` for an odd length or a character that is not a digit. */
    decode(text: string): Uint8Array;
}
```

## Related

- [Base16](base16.md)
- [Base32](base32.md)
- [Base64](base64.md)
