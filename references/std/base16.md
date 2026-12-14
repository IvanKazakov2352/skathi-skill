# Base16

> The `encode` and `decode` of `Hex`, under the RFC 4648 name.

Source: https://skathi.land/std/base16/

- Kind: Namespace (skathi:encoding)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Base16 } from "skathi:encoding";

/** Lowercase hex, two digits a byte. */
Base16.encode(bytes: BufferSource): string
/** Either case. Throws a `SyntaxError` for an odd length or a character that is not a digit. */
Base16.decode(text: string): Uint8Array
```

## Behavior

- `Base16.encode` and `Base16.decode` are the same functions as `Hex.encode` and `Hex.decode`. `Base16` has no `dump` and no `format`.
- `encode` writes lowercase, two digits a byte. `decode` reads either case.
- The same on every platform.

## Examples

### Decode an uppercase digest

```ts
import { Base16 } from "skathi:encoding";

Base16.decode("00FF10"); // Uint8Array [0, 255, 16]
Base16.encode(new Uint8Array([0, 255, 16])); // "00ff10"
```

## Edge cases

- `decode` throws a `SyntaxError` for an odd number of digits and for a character that is not a hex digit.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`.
- A `text` argument that is not a string throws a `TypeError`.

## Related

- [Hex](hex.md)
- [Base32](base32.md)
- [Base64](base64.md)
