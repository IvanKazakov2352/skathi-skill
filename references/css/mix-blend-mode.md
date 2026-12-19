# mix-blend-mode

> Sets how an element's content blends with what is behind it.

Source: https://skathi.land/css/mix-blend-mode/

- Kind: Property (Effects)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mix-blend-mode

## Behavior

- `plus-lighter` blends the old and new view transition images.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported |  | The default paint order is unchanged. |
| `plus-lighter` | Unsupported |  | Only the snapshots painted by `::view-transition-old()` and `::view-transition-new()` can add their colors. |
| `multiply` | Unsupported |  | Styles inside an SVG can blend overlapping shapes. App stylesheets reject this value. |
| `other modes in app stylesheets` | Not planned |  | Print an advisory and change nothing. |

## Related

- [background-blend-mode](background-blend-mode.md)
- [isolation](isolation.md)
- [::view-transition](pseudo-view-transition.md)
