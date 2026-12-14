# text-rendering

> Hints what to optimize for when rendering text: speed, legibility or geometric precision.

Source: https://skathi.land/css/text-rendering/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-rendering

## Behavior

- On SVG text, `optimizeSpeed` changes glyph rasterization.
- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `optimizeLegibility` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Edge cases

- `CSS.supports("text-rendering", "optimizeLegibility")` returns `false` for app stylesheets. The SVG renderer reads text rendering hints set on its text elements.

## Limitations

- App text uses the platform's text rendering.
