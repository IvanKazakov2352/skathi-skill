# text-orientation

> Sets the orientation of characters in vertical text.

Source: https://skathi.land/css/text-orientation/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-orientation

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `upright` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `text-orientation: upright` logs an advisory and is not applied; `CSS.supports("text-orientation", "upright")` returns `false`.

## Limitations

- Left-to-right, horizontal text only.

## Related

- [writing-mode](writing-mode.md)
