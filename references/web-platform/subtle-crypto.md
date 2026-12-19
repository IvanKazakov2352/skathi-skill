# SubtleCrypto

> Hashes data, derives keys, signs messages and encrypts bytes through `crypto.subtle`.

Source: https://skathi.land/web-platform/subtle-crypto/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/SubtleCrypto
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/crypto.rs)

## Behavior

- Use `generateKey` for HMAC and AES keys. `importKey` and `exportKey` support raw bytes (`raw` or `raw-secret`) and JSON Web Keys for both.
- Available on pages, in workers and in isolates. Small operations can return an already settled promise. PBKDF2 runs off the JavaScript thread.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `SHA-1, SHA-256, SHA-384, SHA-512` | Supported | 0.2.0 | `digest` returns the hash in an ArrayBuffer. |
| `HMAC` | Supported | 0.2.0 | `sign` and `verify` with any of the four hashes. |
| `PBKDF2, HKDF` | Supported | 0.2.0 | `deriveBits` and `deriveKey` with a non-extractable raw input key. |
| `AES-GCM, AES-CBC, AES-CTR` | Supported | 0.2.0 | `encrypt`, `decrypt`, `wrapKey` and `unwrapKey` with 128, 192 or 256 bits. GCM authenticates the ciphertext. |
| `AES-KW` | Supported | 0.2.0 | `wrapKey` and `unwrapKey` with 128, 192 or 256 bits. The exported bytes must be at least 16 bytes long and a multiple of eight, including for JWK. |

## Examples

### Hash a file to find duplicates

```ts
import { Hex } from "skathi:encoding";

async function sha256Hex(data: BufferSource): Promise<string> {
  return Hex.encode(await crypto.subtle.digest("SHA-256", data));
}

const id = await sha256Hex(await file.arrayBuffer());
```

### Build a cache key from a query

```ts
async function cacheKey(query: object): Promise<string> {
  const bytes = new TextEncoder().encode(JSON.stringify(query));
  return "q:" + (await sha256Hex(bytes));
}
```

## Edge cases

- Algorithm names are case-insensitive and may be a string or `{ name }`. Any other algorithm rejects with `NotSupportedError`.
- A string as `data` rejects with a `TypeError`: encode it with `TextEncoder` first.

## Limitations

- Asymmetric algorithms and the `spki` and `pkcs8` formats are unavailable.
- `encapsulateKey`, `encapsulateBits`, `decapsulateKey` and `decapsulateBits` reject with `NotSupportedError`: no algorithm supports them.

## Related

- [CryptoKey](crypto-key.md)
- [crypto.getRandomValues](crypto-get-random-values.md)
- [crypto.randomUUID](crypto-random-uuid.md)
