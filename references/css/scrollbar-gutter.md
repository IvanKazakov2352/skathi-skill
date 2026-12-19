# scrollbar-gutter

> Reserves space for a scrollbar so the layout does not shift when it appears.

Source: https://skathi.land/css/scrollbar-gutter/

- Kind: Property (Scrolling)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scrollbar-gutter

## Behavior

- `stable` reserves the track width even before the box overflows. Add `both-edges` for equal space on both sides. `scrollbar-width: none` reserves no space.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `stable` | Supported | 0.2.0 |  |
| `stable both-edges` | Supported | 0.2.0 |  |

## Edge cases

- Set `stable both-edges` to keep a centered heading aligned as the panel fills. The reserved space tracks `scrollbar-width`.

## Related

- [scrollbar-width](scrollbar-width.md)
