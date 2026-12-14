# grid-template-areas

> Names areas of a grid with an ASCII-art template that items can be placed into.

Source: https://skathi.land/css/grid-template-areas/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-template-areas

## Behavior

- Place items by line number.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `"a b"` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: place a header, sidebar and main area by line number

```css
.layout {
  display: grid;
  grid-template-columns: 220px 1fr;
  grid-template-rows: 48px 1fr;
}
.layout .header {
  grid-column: 1 / -1;
}
.layout .sidebar {
  grid-row: 2;
}
.layout .main {
  grid-row: 2;
  grid-column: 2;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Place items by line number.

## Related

- [grid-area](grid-area.md)
