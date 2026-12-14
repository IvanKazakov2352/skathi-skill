# place-content

> Sets `align-content` and `justify-content` in one declaration.

Source: https://skathi.land/css/place-content/

- Kind: Shorthand (Layout)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/place-content

## Behavior

- Use the `align-*` / `justify-*` longhands.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: center a grid's tracks with the longhands

```css
.color-swatches {
  display: grid;
  grid-template-columns: repeat(6, 24px);
  align-content: center;
  justify-content: center;
}
```

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Use the `align-*` / `justify-*` longhands.

## Related

- [align-content](align-content.md)
- [justify-content](justify-content.md)
