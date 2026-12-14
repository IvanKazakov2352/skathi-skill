# font-variation-settings

> Sets the axes of a variable font by tag, such as `wdth`, `GRAD` or one of the font's own.

Source: https://skathi.land/css/font-variation-settings/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-variation-settings

## Behavior

- A setting overrides what `font-weight`, `font-stretch` and `font-style` set on the same axis, and a value outside the axis is clamped to it. An axis the font does not have is ignored.
- The `@font-face` `font-variation-settings` descriptor applies too; the property overrides it axis by axis.
- On macOS the axes are set on `@font-face` fonts; an installed variable font keeps the instance Core Text picks for its weight and style.
- `font-weight`, `font-stretch` and `font-variation-settings` are not animated: they snap to the end value.
- Any axis the font has, clamped to it, over what `font-weight`, `font-stretch` and `font-style` set; not animated.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 | Uses the axes `font-weight`, `font-stretch` and `font-style` set. |
| `axis tag and value pairs` | Supported | 0.2.0 |  |
| `"wght" 400` | Supported | 0.2.0 |  |
| `"wdth" 75, "GRAD" 50` | Supported | 0.2.0 |  |

## Examples

### Narrow a variable font and raise its grade

```css
.label {
  font-family: "Roboto Flex", sans-serif;
  font-variation-settings: "wdth" 75, "GRAD" 50;
}
```

## Edge cases

- A tag that is not four characters long, or a value that is not a number, drops the declaration with an advisory.
- A setting for `wght` wins over `font-weight`, so `font-weight: bold` on a child does not make it bold while the setting is inherited.

## Related

- [font-weight](font-weight.md)
- [font-style](font-style.md)
- [font-optical-sizing](font-optical-sizing.md)
