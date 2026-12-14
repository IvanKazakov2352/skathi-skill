# border-collapse

> Sets whether the borders of table cells are shared or separate.

Source: https://skathi.land/css/border-collapse/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-collapse

## Behavior

- Tables lay out as blocks.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `collapse` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Related

- [border-spacing](border-spacing.md)
- [table-layout](table-layout.md)
