# Base64

> Encodes bytes as Base64 or base64url text and back.

Source: https://skathi.land/std/base64/

- Kind: Namespace (skathi:encoding)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Base64 } from "skathi:encoding";

Base64.encode(bytes: BufferSource, options?: { alphabet?: Base64Alphabet; omitPadding?: boolean; }): string
/** Padding optional, whitespace skipped. Without `alphabet` the characters of both are taken;
with it, the other one's throw a `SyntaxError`. */
Base64.decode(text: string, options?: { alphabet?: Base64Alphabet; }): Uint8Array
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bytes` | `BufferSource` | An `ArrayBuffer`, a typed array or a `DataView`. |
| `options.alphabet` (optional) | `"base64" \| "base64url"` | `encode`: the alphabet to write. `decode`: the only alphabet to accept. Default: `"base64" for encode; both for decode`. |
| `options.omitPadding` (optional) | `boolean` | `encode`: leave out the `=` at the end. Default: `false`. |

## Behavior

- `encode` pads with `=` in both alphabets unless `omitPadding` is set.
- `decode` without `alphabet` takes the characters of both alphabets. With `alphabet`, the other alphabet's characters throw.
- `decode` skips whitespace, and padding is optional.
- `Base64` works on bytes. To encode text, turn it into bytes first with `TextEncoder` or [Encoding](encoding.md).
- The same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `"base64"` | Supported | 0.7.0 | `A` to `Z`, `a` to `z`, `0` to `9`, `+` and `/`. The default of `encode`. |
| `"base64url"` | Supported | 0.7.0 | The same with `-` and `_` in place of `+` and `/`. |

## Examples

### Both alphabets

```ts
import { Base64 } from "skathi:encoding";

const bytes = new Uint8Array([0xfb, 0xff]);

Base64.encode(bytes); // "+/8="
Base64.encode(bytes, { alphabet: "base64url", omitPadding: true }); // "-_8"

Base64.decode("-_8"); // Uint8Array [251, 255]
Base64.decode("+/8=\n"); // Uint8Array [251, 255]
```

### Read the payload of a JWT

```ts
import { Base64 } from "skathi:encoding";

export function jwtPayload(token: string): unknown {
  const part = token.split(".")[1];
  if (part === undefined) throw new Error("Not a JWT.");
  const bytes = Base64.decode(part, { alphabet: "base64url" });
  return JSON.parse(new TextDecoder().decode(bytes));
}
```

## Edge cases

- `decode` throws a `SyntaxError` for a character outside the alphabet: `Base64.decode: character 0 is not in the alphabet`.
- `decode` with `alphabet` throws a `SyntaxError` for the other alphabet's characters: `Base64.decode("-_8", { alphabet: "base64" })` throws.
- `decode` throws a `SyntaxError` when the last group has a single character, which is less than a byte.
- An `alphabet` other than `"base64"` or `"base64url"` throws a `TypeError`.
- A `bytes` argument that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`.
- A `text` argument that is not a string throws a `TypeError`.

## Types

### Base64Alphabet

```ts
export type Base64Alphabet = "base64" | "base64url";
```

## Related

- [Base32](base32.md)
- [Hex](hex.md)
- [Encoding](encoding.md)
