# text-box

> Sets the trimmed sides and the font metrics used for trimming.

Source: https://skathi.land/css/text-box/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-box

## Behavior

- `normal` resets both longhands. Supplying only an edge sets `text-box-trim: trim-both`.
- Applies to direct block text.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.7.0 |  |
| `trim-start` | Supported | 0.7.0 |  |
| `trim-both cap alphabetic` | Supported | 0.7.0 |  |
| `ideographic` | Unsupported | 0.7.0 | Not applied by the app stylesheet mapper. |

## Limitations

- Uses the block text layout and font metrics supported by the longhands.

## Related

- [text-box-trim](text-box-trim.md)
- [text-box-edge](text-box-edge.md)
- [line-height](line-height.md)
