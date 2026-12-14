# outline-offset

> Sets the space between an element's outline and its border.

Source: https://skathi.land/css/outline-offset/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/outline-offset

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `2px` | Supported | 0.2.0 |  |

## Examples

### Push a focus ring off a rounded button

```css
.icon-button {
  border-radius: 8px;
}
.icon-button:focus-visible {
  outline: 2px solid #3b82f6;
  outline-offset: 3px;
}
```

## Edge cases

- Negative lengths are accepted and draw the ring inside the border box.
- A value that is not a single length, such as a percentage, prints an advisory and is ignored.
- A `:focus` rule that sets only `outline-offset` keeps the base ring's width, style and color.

## Limitations

- `dotted` draws dashed.

## Related

- [outline](outline.md)
- [outline-width](outline-width.md)
- [outline-color](outline-color.md)
- [outline-style](outline-style.md)
