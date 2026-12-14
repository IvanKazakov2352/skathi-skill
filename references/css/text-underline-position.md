# text-underline-position

> Sets where an underline is placed relative to its text.

Source: https://skathi.land/css/text-underline-position/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-underline-position

## Behavior

- The underline is one unbroken line.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `under` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `text-underline-position: under` logs an advisory and is not applied; `CSS.supports("text-underline-position", "under")` returns `false`.

## Limitations

- The underline is one unbroken line.

## Related

- [text-underline-offset](text-underline-offset.md)
