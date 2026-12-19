# background-clip

> Sets which box a background extends under: border, padding, content, or the text itself.

Source: https://skathi.land/css/background-clip/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-clip

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `text` | Supported | 0.2.0 |  |
| `border-box` | Supported | 0.2.0 |  |
| `padding-box` | Supported | 0.2.0 |  |
| `content-box` | Supported | 0.2.0 |  |

## Examples

### Fill a heading with a gradient

```css
.brand-title {
  font-size: 32px;
  font-weight: 700;
  background: linear-gradient(90deg, #7c3aed, #db2777);
  background-clip: text;
  color: transparent;
}
```

## Edge cases

- With `text`, the element's own box paints no background; the color and every layer move into the glyphs.
- A `text-shadow` still draws behind the gradient-filled glyphs.
- List one clip per layer. The last clip also applies to the background color.

## Related

- [-webkit-text-fill-color](webkit-text-fill-color.md)
- [background-origin](background-origin.md)
