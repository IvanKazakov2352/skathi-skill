# SubtleCrypto

> Low-level cryptography under `crypto.subtle`, such as hashing data.

Source: https://skathi.land/web-platform/subtle-crypto/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/SubtleCrypto
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/crypto.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Methods | `digest` |

## Behavior

- `digest` with `SHA-1`, `SHA-256`, `SHA-384` and `SHA-512`.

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

- `sign`, `encrypt`, `importKey`, `generateKey` and the other methods are not defined.

## Related

- [crypto.getRandomValues](crypto-get-random-values.md)
- [crypto.randomUUID](crypto-random-uuid.md)
