# outline

> Draws a line outside an element's border, setting its width, style and color in one declaration.

Source: https://skathi.land/css/outline/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/outline

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `2px solid red` | Supported | 0.2.0 |  |

## Examples

### Show a focus ring for keyboard users

```css
button:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 2px;
}
```

### Keep a list item's focus ring inside its scroller

A negative offset pulls the ring inside the border box, where the scroller's clip does not cut it.

```css
.result-row:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: -2px;
}
```

## Edge cases

- A `:focus` rule with `outline: none` removes a ring declared on the base rule.
- `outline: auto` draws a solid ring.
- Without a color, the ring takes the element's `color`.
- An outline does not transition; it snaps to the new value.

## Limitations

- `dotted` draws dashed.

## Related

- [outline-width](outline-width.md)
- [outline-color](outline-color.md)
- [outline-style](outline-style.md)
- [outline-offset](outline-offset.md)
