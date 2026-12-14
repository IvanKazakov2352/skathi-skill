# grid-area

> Places a grid item by its row and column lines, or by a named area.

Source: https://skathi.land/css/grid-area/

- Kind: Shorthand (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-area

## Behavior

- Line numbers and `span` are supported.
- Named areas are not mapped.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `named areas` | Not planned | 0.2.0 | Place items by line number. |
| `auto` | Supported | 0.2.0 |  |
| `1 / 2` | Supported | 0.2.0 |  |
| `a` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Place a preview pane by its four lines

The order is row-start / column-start / row-end / column-end.

```css
.mail {
  display: grid;
  grid-template-columns: 200px 320px 1fr;
  grid-template-rows: 40px 1fr;
}
.mail .preview {
  grid-area: 1 / 3 / 3 / 4;
}
```

## Related

- [grid-column](grid-column.md)
- [grid-row](grid-row.md)
- [grid-template-areas](grid-template-areas.md)
