# -webkit-text-fill-color

> Sets the fill color of text, separately from `color`.

Source: https://skathi.land/css/webkit-text-fill-color/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/-webkit-text-fill-color

## Behavior

- Use it with `background-clip: text` for gradient text.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `red` | Supported | 0.2.0 |  |
| `transparent` | Supported | 0.2.0 |  |

## Examples

### Fill a welcome heading with a gradient

```css
.welcome-title {
  font-size: 32px;
  font-weight: 700;
  background: linear-gradient(90deg, #8957e5, #0969da);
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

## Edge cases

- A `text-shadow` without a color takes the element's `color`, not the fill color.
- `currentColor` draws the text in `color` again, undoing a fill from an earlier rule.
- A value that is not a color logs an advisory.

## Related

- [background-clip](background-clip.md)
- [-webkit-text-stroke](webkit-text-stroke.md)
