# grid-row

> Places a grid item between row lines.

Source: https://skathi.land/css/grid-row/

- Kind: Shorthand (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-row

## Behavior

- Line numbers and `span` are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `named lines and areas` | Not planned | 0.2.0 | Place items by line number. |

## Examples

### Make a portrait photo two rows tall

```css
.photo.portrait {
  grid-row: span 2;
}
```

### Run a sidebar down the full height of a shell grid

```css
.shell {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-rows: 40px 1fr;
}
.shell .sidebar {
  grid-column: 1;
  grid-row: 1 / 3;
}
```

## Related

- [grid-column](grid-column.md)
- [grid-area](grid-area.md)
