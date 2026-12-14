# grid-column

> Places a grid item between column lines.

Source: https://skathi.land/css/grid-column/

- Kind: Shorthand (Layout)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-column

## Behavior

- Line numbers and `span` are supported.
- Named lines are not mapped.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `named lines and areas` | Not planned | 0.2.0 | Place items by line number. |
| `auto` | Supported | 0.2.0 |  |
| `1 / 3` | Supported | 0.2.0 |  |
| `a` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Stretch a section header across every column

```css
.settings-grid {
  display: grid;
  grid-template-columns: 160px 1fr 1fr;
}
.settings-grid .section-title {
  grid-column: 1 / -1;
}
```

### Make a featured card two columns wide

```css
.card.featured {
  grid-column: span 2;
}
```

## Edge cases

- A negative line number counts from the end of the explicit grid, so `1 / -1` spans every column.

## Related

- [grid-row](grid-row.md)
- [grid-area](grid-area.md)
