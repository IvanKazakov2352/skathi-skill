# font-variant-caps

> Selects small-capital and other capital glyphs.

Source: https://skathi.land/css/font-variant-caps/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-variant-caps

## Behavior

- `font-feature-settings: "smcp"` where the font has it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `small-caps` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: set an acronym in all small capitals

`c2sc` turns the capitals into small capitals too, which the font must support.

```css
.plan-name {
  font-feature-settings: "smcp", "c2sc";
  letter-spacing: 0.03em;
}
```

## Edge cases

- `font-variant-caps: small-caps` logs an advisory and is not applied; `CSS.supports("font-variant-caps", "small-caps")` returns `false`.

## Instead

Use `font-feature-settings: "smcp"` where the font has it.

## Related

- [font-variant](font-variant.md)
- [font-feature-settings](font-feature-settings.md)
