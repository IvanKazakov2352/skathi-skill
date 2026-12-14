# background-clip

> Sets which box a background extends under: border, padding, content, or the text itself.

Source: https://skathi.land/css/background-clip/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-clip

## Behavior

- Only `text`; the background fills the padding box.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `text` | Supported | 0.2.0 |  |
| `border-box` | Not planned | 0.2.0 | The background fills the padding box. |
| `padding-box` | Not planned | 0.2.0 | The background fills the padding box. |
| `content-box` | Not planned | 0.2.0 | The background fills the padding box. |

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
- Any value other than `text` prints an advisory.

## Limitations

- Only `text` is supported; with other values the background fills the padding box.

## Related

- [-webkit-text-fill-color](webkit-text-fill-color.md)
- [background-origin](background-origin.md)
