# Encoding

> Decodes and encodes text in any encoding `TextDecoder` knows, the legacy ones included, and detects an encoding from a byte order mark.

Source: https://skathi.land/std/encoding/

- Kind: Namespace (skathi:encoding)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { Encoding } from "skathi:encoding";

Encoding.decode(bytes: BufferSource, label: string): string
Encoding.encode(text: string, label: string): Uint8Array
Encoding.isSupported(label: string): boolean
Encoding.detect(bytes: BufferSource): string | null
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bytes` | `BufferSource` | An `ArrayBuffer`, a typed array or a `DataView`. |
| `text` | `string` | `encode`: the text to write. |
| `label` | `string` | Any `TextDecoder` label: `"utf-8"`, `"windows-1251"`, `"shift_jis"`, `"gbk"`, `"utf-16le"`, … |

## Behavior

- `Encoding` takes any `TextDecoder` label.
- `TextEncoder` only writes UTF-8. `Encoding.encode` writes the legacy encodings as well (`windows-1251`, `shift_jis`, `gbk`, …).
- `encode` turns a character the encoding has no bytes for into `?`. It writes UTF-16 without a byte order mark.
- `decode` drops a byte order mark of the encoding it decodes.
- `isSupported(label)` tells whether `decode` accepts the label. It never throws.
- `detect` goes by the byte order mark only. It returns `"utf-8"`, `"utf-16le"` or `"utf-16be"`, and `null` without a mark. It does not guess a legacy encoding from the content.
- The same on every platform.

## Examples

### Write and read a legacy encoding

```ts
import { Encoding } from "skathi:encoding";

const bytes = Encoding.encode("\u0414\u0430€日", "windows-1251"); // Uint8Array [0xc4, 0xe0, 0x88, 0x3f]
Encoding.decode(bytes, "windows-1251"); // "\u0414\u0430€?"

Encoding.isSupported("shift_jis"); // true
Encoding.isSupported("nope"); // false
```

### Decode a text file by its byte order mark

```ts
import { Encoding } from "skathi:encoding";

export function readText(bytes: Uint8Array, fallback = "windows-1252"): string {
  return Encoding.decode(bytes, Encoding.detect(bytes) ?? fallback);
}

Encoding.detect(new Uint8Array([0xff, 0xfe, 0x41, 0])); // "utf-16le"
Encoding.detect(new TextEncoder().encode("a")); // null
```

## Edge cases

- An unknown `label` throws a `RangeError` from `decode` and `encode`: `Encoding.decode: "nope" is not an encoding this host knows`.
- `encode` throws a `RangeError` for a label that names an encoding that can only be decoded.
- A `label` that is not a string throws a `TypeError` from `decode` and `encode`. `isSupported` returns `false` for it.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`.
- A `text` argument that is not a string throws a `TypeError`.

## Related

- [Mime](mime.md)
- [Base64](base64.md)
- [Hex](hex.md)
- [BinaryReader](binary-reader.md)
