# atob

> Decodes a Base64 string.

Source: https://skathi.land/web-platform/atob/

- Kind: Function (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/atob

## Syntax

```ts
atob(data: string): string
```

## Examples

### Decode a Base64 payload into bytes

[`Base64.decode()`](../std/base64.md) from `skathi:encoding` returns the bytes directly, without the string in between.

```ts
function base64ToBytes(b64: string): Uint8Array {
  const binary = atob(b64);
  return Uint8Array.from(binary, (c) => c.charCodeAt(0));
}
```

### Read the claims of a JWT

A JWT uses the URL-safe alphabet, which `atob` does not accept. `Base64.decode()` reads both alphabets.

```ts
import { Base64 } from "skathi:encoding";

function jwtClaims(token: string) {
  const [, payload = ""] = token.split(".");
  return JSON.parse(new TextDecoder().decode(Base64.decode(payload)));
}
```

## Edge cases

- ASCII whitespace is skipped, padding is optional, and `=` is ignored wherever it appears.
- `-` and `_` throw `InvalidCharacterError`: map them to `+` and `/` first, or decode with [`Base64`](../std/base64.md).
- The result has one character per byte. Decode UTF-8 text by passing the bytes to `TextDecoder`.

## Related

- [btoa](btoa.md)
