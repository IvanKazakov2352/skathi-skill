# btoa

> Encodes a string as Base64.

Source: https://skathi.land/web-platform/btoa/

- Kind: Function (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/btoa

## Examples

### Build a Basic authorization header

Encoding to UTF-8 first keeps names with non-Latin characters working.

```ts
function bytesToBase64(bytes: Uint8Array): string {
  let binary = "";
  for (const b of bytes) binary += String.fromCharCode(b);
  return btoa(binary);
}

const auth = "Basic " + bytesToBase64(new TextEncoder().encode(user + ":" + password));
```

## Edge cases

- A character above U+00FF throws `InvalidCharacterError`.

## Related

- [atob](atob.md)
