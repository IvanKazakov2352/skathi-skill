# outline-color

> Sets the color of an element's outline.

Source: https://skathi.land/css/outline-color/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/outline-color

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Supported | 0.2.0 |  |
| `transparent` | Supported | 0.2.0 |  |

## Examples

### Recolor a focus ring for a destructive button

```css
button:focus-visible {
  outline: 2px solid #3b82f6;
}
button.danger:focus-visible {
  outline-color: #ef4444;
}
```

## Edge cases

- A state rule that sets only `outline-color` keeps the width and style of the ring on the base rule.

## Limitations

- `dotted` draws dashed.

## Related

- [outline](outline.md)
- [outline-width](outline-width.md)
- [outline-style](outline-style.md)
- [outline-offset](outline-offset.md)
