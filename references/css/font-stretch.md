# font-stretch

> Selects a condensed or expanded face of the font.

Source: https://skathi.land/css/font-stretch/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-stretch

## Behavior

- Keywords and percentages. A variable font draws at that `wdth`, within the axis and the face's `@font-face` `font-stretch` range; among static faces the nearest width is picked before style and weight.
- A variable font's `wdth` axis, clamped to it and to the `@font-face` range; among static faces the nearest width wins.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `condensed` | Supported | 0.2.0 |  |
| `87.5%` | Supported | 0.2.0 |  |
| `normal` | Supported | 0.2.0 |  |

## Edge cases

- A face declared `font-stretch: 75% 100%` in `@font-face` draws `font-stretch: expanded` at 100%.
- A family with no face near the width asked for and no `wdth` axis draws at the width it has; nothing is synthesized.

## Related

- [font-width](font-width.md)
- [font-variation-settings](font-variation-settings.md)
