# font-feature-settings

> Turns OpenType features of the font on or off by tag.

Source: https://skathi.land/css/font-feature-settings/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-feature-settings

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `"tnum"` | Supported | 0.2.0 |  |
| `normal` | Supported | 0.2.0 |  |

## Examples

### Pick a font's alternate glyphs

```css
.brand-heading {
  font-family: "Inter", sans-serif;
  font-feature-settings: "ss01", "cv11";
}

.account-id {
  font-feature-settings: "zero" on, "tnum" 1;
}
```

## Edge cases

- A tag without a value is on; `on`, `off` and numbers are accepted. A tag that is not four characters long drops the declaration with an advisory.
- `font-feature-settings`, `font-variant-numeric`, `font-variant-ligatures` and `font-kerning` write one feature list. In one rule they combine; a later rule or a child element that sets any of them replaces the whole list, so a child that sets `font-variant-numeric` loses the parent's `ss01`.
- `normal` sets nothing and does not clear features turned on by an earlier rule.

## Related

- [font-variant-numeric](font-variant-numeric.md)
- [font-variant-ligatures](font-variant-ligatures.md)
