# unicode-bidi

> Sets how bidirectional text in an element is ordered.

Source: https://skathi.land/css/unicode-bidi/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/unicode-bidi

## Behavior

- Left-to-right text only.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `isolate` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `unicode-bidi: isolate` logs an advisory and is not applied; `CSS.supports("unicode-bidi", "isolate")` returns `false`.

## Limitations

- Left-to-right, horizontal text only.

## Related

- [direction](direction.md)
