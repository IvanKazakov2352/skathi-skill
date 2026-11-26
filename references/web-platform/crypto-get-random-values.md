# crypto.getRandomValues

> Fills a typed array with cryptographically strong random values.

Source: https://skathi.land/web-platform/crypto-get-random-values/

- Kind: Method (Streams, binary data and encoding)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Crypto/getRandomValues

## Examples

### Generate an invite code

The alphabet has 32 letters, which divides 256, so every letter is equally likely.

```ts
const ALPHABET = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";

function inviteCode(length = 8): string {
  const bytes = crypto.getRandomValues(new Uint8Array(length));
  return Array.from(bytes, (b) => ALPHABET[b % ALPHABET.length]).join("");
}
```

## Edge cases

- More than 65,536 bytes throws `QuotaExceededError`: fill a larger buffer in slices.
- A float array or a `DataView` throws `TypeMismatchError`.
- It returns the array it filled.

## Related

- [crypto.randomUUID](crypto-random-uuid.md)
- [SubtleCrypto](subtle-crypto.md)
