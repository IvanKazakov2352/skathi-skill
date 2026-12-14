# columns

> Sets the number and width of the columns of a multi-column layout.

Source: https://skathi.land/css/columns/

- Kind: Shorthand (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/columns

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `2` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: lay a link list out in three columns with grid

```css
.shortcuts {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  column-gap: 24px;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use grid.

## Related

- [column-count](column-count.md)
- [column-width](column-width.md)
- [column-rule](column-rule.md)
