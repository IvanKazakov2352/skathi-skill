# container-name

> Names a query container for `@container` rules.

Source: https://skathi.land/css/container-name/

- Kind: Property (Containment and hints)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/container-name

## Behavior

- A list of names; `@container <name>` picks the nearest ancestor that has the name.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `card` | Supported | 0.4.0 |  |
| `card sidebar` | Supported | 0.4.0 |  |
| `none` | Supported | 0.4.0 |  |

## Edge cases

- A name with no `container-type` makes a style container only: `@container sidebar style(--x: 1)` finds it, a size query does not.

## Related

- [container-type](container-type.md)
- [container](container.md)
- [@container](at-container.md)
