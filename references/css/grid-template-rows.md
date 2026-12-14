# grid-template-rows

> Defines the sizes of a grid's rows.

Source: https://skathi.land/css/grid-template-rows/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-template-rows

## Behavior

- Lengths, `%`, `fr`, `auto`, `min-content`, `max-content`, `minmax()` and `repeat()` including `auto-fill` / `auto-fit` are supported.
- `none` cannot undo an earlier track list.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `fit-content()` | Not planned | 0.2.0 |  |
| `named lines` | Partial | 0.2.0 | Track sizes are applied. The line names are ignored, so place items by line number. |
| `subgrid` | Not planned | 0.2.0 |  |
| `masonry` | Not planned | 0.2.0 |  |
| `1fr 1fr` | Supported | 0.2.0 |  |
| `repeat(3, 10px)` | Supported | 0.2.0 |  |
| `none` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Give an app shell a header, a scrolling body and a footer

```css
.shell {
  display: grid;
  grid-template-rows: auto 1fr auto;
  height: 100vh;
}
.shell-body {
  min-height: 0;
  overflow-y: auto;
}
```

## Limitations

- `none` cannot undo an earlier track list.

## Related

- [grid-template-columns](grid-template-columns.md)
- [grid-template](grid-template.md)
- [grid-auto-rows](grid-auto-rows.md)
