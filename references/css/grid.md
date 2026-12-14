# grid

> Sets every explicit and implicit grid property in one declaration.

Source: https://skathi.land/css/grid/

- Kind: Shorthand (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid

## Behavior

- Use the longhands.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto / 1fr 1fr` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: declare a grid with the longhands

```css
.board {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 120px;
  grid-auto-flow: row;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use the longhands.

## Related

- [grid-template](grid-template.md)
- [grid-template-columns](grid-template-columns.md)
- [grid-template-rows](grid-template-rows.md)
- [grid-auto-flow](grid-auto-flow.md)
