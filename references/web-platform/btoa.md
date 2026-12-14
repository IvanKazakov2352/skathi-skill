# btoa

> Encodes a string as Base64.

Source: https://skathi.land/web-platform/btoa/

- Kind: Function (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/btoa

## Syntax

```ts
btoa(data: string): string
```

## Examples

### Encode an ASCII string

```ts
btoa("user:secret"); // "dXNlcjpzZWNyZXQ="
```

### Build a Basic authorization header

`btoa` throws on a name with non-Latin characters. [`Base64.encode()`](../std/base64.md) takes the UTF-8 bytes instead.

```ts
import { Base64 } from "skathi:encoding";

const auth = "Basic " + Base64.encode(new TextEncoder().encode(user + ":" + password));
```

## Edge cases

- A character above U+00FF throws `InvalidCharacterError`.

## Related

- [atob](atob.md)
