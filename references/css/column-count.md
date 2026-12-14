# column-count

> Sets the number of columns of a multi-column layout.

Source: https://skathi.land/css/column-count/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/column-count

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `2` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: split a list into two grid columns

```css
.contacts {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use grid.

## Related

- [columns](columns.md)
