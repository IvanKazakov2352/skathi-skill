# table-layout

> Sets the algorithm used to size a table's cells, rows and columns.

Source: https://skathi.land/css/table-layout/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/table-layout

## Behavior

- Tables lay out as blocks.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `fixed` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Related

- [border-collapse](border-collapse.md)
- [border-spacing](border-spacing.md)
