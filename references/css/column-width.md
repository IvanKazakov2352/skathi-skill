# column-width

> Sets the ideal column width of a multi-column layout.

Source: https://skathi.land/css/column-width/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/column-width

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `100px` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: make as many 200px columns as fit

```css
.contacts {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use grid.

## Related

- [columns](columns.md)
