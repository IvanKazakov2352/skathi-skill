# grid-auto-columns

> Sets the size of grid columns that are created implicitly.

Source: https://skathi.land/css/grid-auto-columns/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-auto-columns

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `1fr` | Supported | 0.2.0 |  |

## Examples

### Size the columns a horizontal list creates

```css
.recent-files {
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: 140px;
  gap: 8px;
}
```

## Edge cases

- A `fit-content()` track drops the whole declaration with an advisory.

## Related

- [grid-auto-rows](grid-auto-rows.md)
- [grid-auto-flow](grid-auto-flow.md)
