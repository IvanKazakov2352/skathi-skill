# line-height

> Sets the height of a line of text.

Source: https://skathi.land/css/line-height/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/line-height

## Behavior

- `normal`, the initial value, comes from the first available font of the element's `font-family`: its ascent, descent and line gap, each rounded to a pixel as Chromium does. It inherits as the keyword, so each element resolves it for its own font and size.
- A line with glyphs from another font (a later family of the list, or the system's fallback) grows where that font's box reaches further: its rounded ascent and descent with half its rounded line gap on each side, set on the shared baseline, as Chromium unites them. Under `line-metrics: snapped` that font's snapped box. A line without such glyphs keeps the first font's height, and a declared `line-height` never grows.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `1.5` | Supported | 0.2.0 |  |

## Examples

### Set a readable rhythm for message text

```css
.message-list {
  font-size: 14px;
  line-height: 1.45;
}

.message-list .timestamp {
  font-size: 11px;
}
```

### Center a one-line label in a fixed-height tag

```css
.tag {
  height: 22px;
  padding: 0 8px;
  font-size: 12px;
  line-height: 22px;
}
```

## Edge cases

- `normal` is the first available font's ascent, descent and line gap, each rounded to a pixel; a line with glyphs from a taller fallback font grows to fit that font's box.
- A number inherits as the number, so each child multiplies its own font size. An `em` or `%` value is resolved to px on the element that declares it, and children inherit that px.

## Limitations

- Text fields and `<sk-editor>` keep the first font's `normal` height.
- Baseline alignment takes the first baseline of the text laid out on one line, so a first line that wraps before the fallback glyphs is aligned as if it held them.

## Related

- [font](font.md)
- [line-metrics](line-metrics.md)
- [line-leading](line-leading.md)
- [font-size-adjust](font-size-adjust.md)
