# font-size-adjust

> Scales fallback fonts so their x-height matches the first choice.

Source: https://skathi.land/css/font-size-adjust/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-size-adjust

## Behavior

- Inherited. The computed `font-size` and `em` stay as declared; `line-height: normal` is that of the font at its adjusted size, and a fallback font's taller box grows the line from there.
- The size is applied per run: a stretch of text the first font has no glyphs for is shaped again at its font's adjusted size.
- `ic-height` is refused; text fields and `<sk-editor>` draw without it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `<number>` | Supported | 0.2.0 | Every font of the text, the first included, is drawn at the size that makes its x-height that fraction of the font size. |
| `from-font` | Supported | 0.2.0 | The number is the first available font's own, so the first font keeps its size and each fallback font is drawn at the size that matches it. |
| `ex-height` | Supported | 0.2.0 | The metric matched, and the default. A font without an x-height counts as 0.5. |
| `cap-height` | Supported | 0.2.0 | A font without a cap height counts its ascent. |
| `ch-width` | Supported | 0.2.0 | The advance of "0"; 0.5 where the font has none. |
| `ic-width` | Supported | 0.2.0 | The advance of "水"; 1 where the font has none. |
| `ic-height` | Not planned | 0.2.0 | Use `ic-width`, which is the same for most CJK fonts. |
| `0.5` | Supported | 0.2.0 |  |
| `cap-height 0.7` | Supported | 0.2.0 |  |
| `ic-height 1` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Keep CJK fallback glyphs in proportion to the Latin font

```css
.message {
  font-family: Inter, sans-serif;
  font-size-adjust: from-font;
}
```

## Edge cases

- `font-size-adjust: 0.5` with no metric matches the x-height.
- `font-size-adjust: ic-height 1` logs an advisory and is not applied; `CSS.supports("font-size-adjust", "ic-height 1")` returns `false`.

## Limitations

- `from-font` takes the first font of each element, so an element that inherits it with another `font-family` matches its own first font, not the number of the element that declared it. `getComputedStyle` returns that number for the element's own font.
- Text fields and `<sk-editor>` draw without it.

## Related

- [font-size](font-size.md)
- [font-family](font-family.md)
- [line-height](line-height.md)
