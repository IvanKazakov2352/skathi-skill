# column-rule

> Draws a line between the columns of a multi-column layout.

Source: https://skathi.land/css/column-rule/

- Kind: Shorthand (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/column-rule

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1px solid red` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: draw a divider between grid columns

```css
.split {
  display: grid;
  grid-template-columns: 1fr 1fr;
}
.split > :nth-child(2) {
  border-left: 1px solid #ffffff26;
  padding-left: 16px;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use grid.

## Related

- [columns](columns.md)
