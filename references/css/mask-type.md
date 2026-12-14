# mask-type

> Sets whether an SVG `<mask>` element uses luminance or alpha.

Source: https://skathi.land/css/mask-type/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-type

## Behavior

- Set `mask-type: alpha` on the SVG mask to use opacity, including opaque black.
- The SVG renderer reads this property from the element's inline style or a stylesheet inside the SVG. An app stylesheet cannot set it.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `luminance` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Edge cases

- An app rule such as `mask { mask-type: alpha }` is dropped. Use `<mask style="mask-type: alpha">` inside the SVG.

## Related

- [mask-mode](mask-mode.md)
