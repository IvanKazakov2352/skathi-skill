# grid-template-rows

> Defines the sizes of a grid's rows.

Source: https://skathi.land/css/grid-template-rows/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-template-rows

## Behavior

- Lengths, `%`, `fr`, `auto`, `min-content`, `max-content`, `minmax()` and `repeat()` including `auto-fill` / `auto-fit` are supported.
- For grid lanes, `auto-fill` and `auto-fit` can repeat intrinsic tracks. Give each track outside the repetition a fixed minimum or maximum.
- Track fit-content() is not supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 | Clears the explicit tracks. |
| `repeat(auto-fill, max-content)` | Supported | 0.14.0 | An intrinsic size can set the number of repeated lanes. |
| `fit-content()` | Not planned | 0.2.0 |  |
| `named lines` | Partial | 0.2.0 | Track sizes are applied. The line names are ignored, so place items by line number. |
| `subgrid` | Not planned | 0.2.0 |  |
| `masonry` | Not planned | 0.2.0 |  |
| `1fr 1fr` | Supported | 0.2.0 |  |
| `repeat(3, 10px)` | Supported | 0.2.0 |  |
| `fit-content(2em)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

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

## Related

- [grid-template-columns](grid-template-columns.md)
- [grid-template](grid-template.md)
- [grid-auto-rows](grid-auto-rows.md)
