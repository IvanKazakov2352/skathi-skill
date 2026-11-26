# Namespaced selectors

> Match elements in a given XML namespace, such as `svg|a`.

Source: https://skathi.land/css/selector-namespace/

- Kind: Selector (Selectors)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@namespace

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `*|div` | Supported | 0.2.0 | Matches elements named div. |
| `|div` | Partial | 0.2.0 | Matches by tag without checking the namespace. |
| `named prefixes and namespaced attributes` | Not planned | 0.2.0 |  |

## Edge cases

- A named prefix such as `svg|a` requires `@namespace`, which the engine drops. Namespaced attributes, including `[*|title]`, are rejected.

## Related

- [@namespace](at-namespace.md)
