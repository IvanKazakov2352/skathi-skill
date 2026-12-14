# font-optical-sizing

> Sets whether a variable font's optical-size axis follows the font size.

Source: https://skathi.land/css/font-optical-sizing/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-optical-sizing

## Behavior

- Always `auto`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `none` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Let a variable font's optical size follow the heading size

```css
@font-face {
  font-family: "Roboto Flex";
  src: url("./fonts/RobotoFlex.woff2") format("woff2-variations");
}

.hero-title {
  font-family: "Roboto Flex", sans-serif;
  font-size: 40px;
  font-optical-sizing: auto;
}
```

## Edge cases

- `none` logs an advisory, and the `opsz` axis keeps following the font size.
- `CSS.supports("font-optical-sizing", "none")` returns `false`.

## Limitations

- Always `auto`.

## Related

- [font-variation-settings](font-variation-settings.md)
