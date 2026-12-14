# direction

> Sets the direction of text and of the inline axis: left-to-right or right-to-left.

Source: https://skathi.land/css/direction/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/direction

## Behavior

- Left-to-right text only.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `rtl` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `direction: rtl` logs an advisory and is not applied; `CSS.supports("direction", "rtl")` returns `false`.
- `getComputedStyle(el).direction` is always `"ltr"`.

## Limitations

- Left-to-right, horizontal text only.

## Related

- [unicode-bidi](unicode-bidi.md)
- [writing-mode](writing-mode.md)
