# border-spacing

> Sets the distance between the borders of adjacent table cells.

Source: https://skathi.land/css/border-spacing/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-spacing

## Behavior

- Tables lay out as blocks.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `2px` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Related

- [border-collapse](border-collapse.md)
- [table-layout](table-layout.md)
