# grid-template-columns

> Defines the sizes of a grid's columns.

Source: https://skathi.land/css/grid-template-columns/

- Kind: Property (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-template-columns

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

### Lay out a sidebar, content and inspector

```css
.ide {
  display: grid;
  grid-template-columns: 240px 1fr 300px;
  height: 100%;
}
```

### Fit as many photo cards as the window allows

In a 450px-wide gallery this makes four 112.5px columns and wraps the fifth card.

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
  gap: 8px;
}
```

## Edge cases

- `auto-fit` collapses the tracks no item uses, so two cards share the whole row; `auto-fill` keeps the empty tracks.
- A `fit-content()` track, or a `repeat(auto-fill, …)` next to a track that is not a fixed size, drops the whole list with an advisory.

## Related

- [grid-template-rows](grid-template-rows.md)
- [grid-template](grid-template.md)
- [grid-auto-columns](grid-auto-columns.md)
