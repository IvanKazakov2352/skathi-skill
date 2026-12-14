# text-box-edge

> Chooses the font metrics used to trim a text box.

Source: https://skathi.land/css/text-box-edge/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-box-edge

## Behavior

- `auto` uses the ascent and descent. `cap` and `ex` fall back to ascent if the primary face lacks the requested metric. `alphabetic` is a block-end edge and is paired with `text`, `cap`, or `ex`.
- Uses the font's ascent, descent, cap height and x-height.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.7.0 |  |
| `text` | Supported | 0.7.0 |  |
| `cap` | Supported | 0.7.0 |  |
| `ex` | Supported | 0.7.0 |  |
| `cap alphabetic` | Supported | 0.7.0 |  |
| `ideographic` | Not planned | 0.7.0 |  |
| `ideographic-ink` | Not planned | 0.7.0 |  |
| `text alphabetic` | Supported | 0.7.0 |  |
| `ex alphabetic` | Supported | 0.7.0 |  |

## Limitations

- Ideographic metrics and `line-fit-edge` are unavailable.

## Related

- [text-box](text-box.md)
- [text-box-trim](text-box-trim.md)
