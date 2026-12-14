# grid-auto-rows

> Sets the size of grid rows that are created implicitly.

Source: https://skathi.land/css/grid-auto-rows/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-auto-rows

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `1fr` | Supported | 0.2.0 |  |

## Examples

### Give rows a minimum height that grows with content

```css
.issue-board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-auto-rows: minmax(80px, auto);
  gap: 8px;
}
```

## Edge cases

- A `fit-content()` track drops the whole declaration with an advisory.

## Related

- [grid-auto-columns](grid-auto-columns.md)
- [grid-auto-flow](grid-auto-flow.md)
