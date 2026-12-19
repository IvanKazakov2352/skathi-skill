# outline-style

> Sets the line style of an element's outline.

Source: https://skathi.land/css/outline-style/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/outline-style

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `dotted` | Supported | 0.2.0 |  |
| `double` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |
| `solid` | Supported | 0.2.0 |  |

## Examples

### Mark a drop target with a dashed ring

```css
.folder.drop-target {
  outline-style: dashed;
  outline-color: #3b82f6;
  outline-offset: 2px;
}
```

## Edge cases

- `outline-style` without a width draws at `medium`, `3px`.
- `none` and `hidden` set the width to `0`.

## Related

- [outline](outline.md)
- [outline-width](outline-width.md)
- [outline-color](outline-color.md)
- [outline-offset](outline-offset.md)
