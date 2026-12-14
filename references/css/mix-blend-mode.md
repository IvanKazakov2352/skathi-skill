# mix-blend-mode

> Sets how an element's content blends with what is behind it.

Source: https://skathi.land/css/mix-blend-mode/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mix-blend-mode

## Behavior

- `plus-lighter` blends the old and new view transition images.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `plus-lighter` | Partial | 0.2.0 | Adds the colors of the snapshots painted by `::view-transition-old()` and `::view-transition-new()`. |
| `multiply` | Partial | 0.2.0 | A stylesheet inside an SVG can blend overlapping shapes. App stylesheets reject this value. |
| `other modes in app stylesheets` | Not planned | 0.2.0 | Print an advisory and change nothing. |

## Related

- [background-blend-mode](background-blend-mode.md)
- [isolation](isolation.md)
- [::view-transition](pseudo-view-transition.md)
