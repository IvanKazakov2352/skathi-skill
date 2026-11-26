# grid-template

> Sets `grid-template-rows`, `grid-template-columns` and `grid-template-areas` in one declaration.

Source: https://skathi.land/css/grid-template/

- Kind: Shorthand (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-template

## Examples

### Instead: set rows and columns separately

```css
.calendar {
  display: grid;
  grid-template-rows: 32px repeat(6, 1fr);
  grid-template-columns: repeat(7, 1fr);
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use the longhands.

## Related

- [grid](grid.md)
- [grid-template-columns](grid-template-columns.md)
- [grid-template-rows](grid-template-rows.md)
- [grid-template-areas](grid-template-areas.md)
