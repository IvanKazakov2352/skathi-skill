# ex

> A length equal to the x-height of the element's font.

Source: https://skathi.land/css/unit-ex/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Examples

### Size an unread dot to the x-height

```css
.unread-dot {
  width: 1ex;
  height: 1ex;
  border-radius: 50%;
  background-color: #7aa2ff;
}
```

## Edge cases

- `ex` is measured from the x-height of the element's own font at its own size.
- When the font cannot be measured, `1ex` falls back to `0.5em`.

## Related

- [rex](unit-rex.md)
