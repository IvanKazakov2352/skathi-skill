# font-variant

> Selects alternate glyphs such as small capitals, numeral styles and ligatures, in one declaration.

Source: https://skathi.land/css/font-variant/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-variant

## Behavior

- SVG text supports `small-caps` when the font provides small capitals.
- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.
- `font-feature-settings: "smcp"` where the font has it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `small-caps` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: show a keyboard hint in small capitals

The font must have the `smcp` feature; without it the text stays lowercase.

```css
.shortcut-hint {
  font-feature-settings: "smcp";
  letter-spacing: 0.02em;
  color: #656d76;
}
```

## Edge cases

- `CSS.supports("font-variant", "small-caps")` returns `false` for app stylesheets. An SVG `<text style="font-variant: small-caps">` uses the font’s small capitals when available.

## Instead

In app stylesheets, use `font-feature-settings: "smcp"` where the font has it.

## Related

- [font-variant-caps](font-variant-caps.md)
- [font-variant-numeric](font-variant-numeric.md)
- [font-variant-ligatures](font-variant-ligatures.md)
- [font-feature-settings](font-feature-settings.md)
