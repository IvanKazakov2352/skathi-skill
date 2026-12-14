# Base32

> Encodes bytes as Base32 text and back, in the RFC 4648, base32hex or Crockford alphabet.

Source: https://skathi.land/std/base32/

- Kind: Namespace (skathi:encoding)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Base32 } from "skathi:encoding";

/** Padded with `=` unless the alphabet is Crockford's, which has no padding. */
Base32.encode(bytes: BufferSource, options?: { alphabet?: Base32Alphabet; padding?: boolean; }): string
/** Either case, padding optional, whitespace skipped. Crockford also reads `O` as `0`, `I` and `L`
as `1`, and skips hyphens. Throws a `SyntaxError` for any other character. */
Base32.decode(text: string, options?: { alphabet?: Base32Alphabet; }): Uint8Array
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bytes` | `BufferSource` | An `ArrayBuffer`, a typed array or a `DataView`. |
| `options.alphabet` (optional) | `"rfc4648" \| "hex" \| "crockford"` | The alphabet to write or to read. Default: `"rfc4648"`. |
| `options.padding` (optional) | `boolean` | `encode`: pad the text with `=` to a multiple of eight characters. Default: `true; false for Crockford's alphabet`. |

## Behavior

- `encode` writes uppercase.
- `decode` takes either case and optional padding, and skips whitespace.
- With Crockford's alphabet, `decode` also reads `O` as `0`, `I` and `L` as `1`, and skips hyphens.
- Pass the same `alphabet` to `decode` as to `encode`: it is not detected.
- The same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `"rfc4648"` | Supported | 0.7.0 | `A` to `Z` and `2` to `7`. The default. |
| `"hex"` | Supported | 0.7.0 | base32hex: `0` to `9` and `A` to `V`. |
| `"crockford"` | Supported | 0.7.0 | `0` to `9` and `A` to `Z` without `I`, `L`, `O` and `U`. No padding by default. |

## Examples

### The three alphabets

```ts
import { Base32 } from "skathi:encoding";

const utf8 = (text: string) => new TextEncoder().encode(text);

Base32.encode(utf8("foobar")); // "MZXW6YTBOI======"
Base32.encode(utf8("fo"), { padding: false }); // "MZXQ"
Base32.encode(utf8("fooba"), { alphabet: "hex" }); // "CPNMUOJ1"
Base32.encode(new Uint8Array([255, 0, 16]), { alphabet: "crockford" }); // "ZW010"

Base32.decode("mzxw6ytboi"); // the bytes of "foobar"
Base32.decode("zw-o1o", { alphabet: "crockford" }); // Uint8Array [255, 0, 16]
```

## Edge cases

- `decode` throws a `SyntaxError` for a character outside the alphabet: `Base32.decode: character 1 is not in the alphabet`.
- An `alphabet` outside the three names throws a `TypeError`.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`.
- A `text` argument that is not a string throws a `TypeError`.

## Types

### Base32Alphabet

```ts
export type Base32Alphabet = "rfc4648" | "hex" | "crockford";
```

## Related

- [Base64](base64.md)
- [Hex](hex.md)
- [Base16](base16.md)
