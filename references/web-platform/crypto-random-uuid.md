# crypto.randomUUID

> Returns a random version 4 UUID.

Source: https://skathi.land/web-platform/crypto-random-uuid/

- Kind: Method (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Crypto/randomUUID

## Examples

### Give a new draft a stable ID

```ts
function newDraft(title = "") {
  return {
    id: crypto.randomUUID(),
    title,
    createdAt: Date.now(),
  };
}
```

## Edge cases

- IDs are lowercase version 4 UUIDs: the 13th digit is `4`, the 17th is one of `8`, `9`, `a`, `b`.
- Calling it detached, as in `const f = crypto.randomUUID; f()`, throws a `TypeError`.

## Related

- [crypto.getRandomValues](crypto-get-random-values.md)
- [SubtleCrypto](subtle-crypto.md)
