# text-box-trim

> Trims above the first line and below the last line using font metrics.

Source: https://skathi.land/css/text-box-trim/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-box-trim

## Behavior

- Applies to direct block text.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.7.0 |  |
| `trim-start` | Supported | 0.7.0 |  |
| `trim-end` | Supported | 0.7.0 |  |
| `trim-both` | Supported | 0.7.0 |  |

## Limitations

- Applies to direct, plain block text, including plain button labels and badges. Mixed inline children, generated content, and trimming across nested boxes are outside this layout model.

## Related

- [text-box](text-box.md)
- [text-box-edge](text-box-edge.md)
- [line-height](line-height.md)
