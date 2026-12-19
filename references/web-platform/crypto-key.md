# CryptoKey

> A key created by Web Crypto. Its usages control which operations can use it.

Source: https://skathi.land/web-platform/crypto-key/

- Kind: Interface (Streams, binary data and encoding)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/CryptoKey
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/crypto.rs)

## Instance members

| Kind | Members |
| --- | --- |
| Read-only properties | `type`, `extractable`, `algorithm`, `usages` |

## Behavior

- Read `type`, `algorithm`, `extractable` and `usages` to inspect a key. Only extractable keys can be exported or wrapped.
- `structuredClone` and worker messages share the underlying key. A non-extractable key stays non-extractable in the receiving context.

## Limitations

- Only secret keys are supported. Keys cannot be stored in IndexedDB or history state, passed across isolate boundaries, or placed in a transfer list.

## Related

- [SubtleCrypto](subtle-crypto.md)
