# scrollbar-gutter

> Reserves space for a scrollbar so the layout does not shift when it appears.

Source: https://skathi.land/css/scrollbar-gutter/

- Kind: Property (Scrolling)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scrollbar-gutter

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `stable` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- A `scrollbar-gutter` declaration is dropped with an advisory, and `CSS.supports()` returns `false` for it. Scrollbars here are overlays and take no layout space, so there is no shift to reserve against.

## Related

- [scrollbar-width](scrollbar-width.md)
