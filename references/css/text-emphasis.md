# text-emphasis

> Draws emphasis marks above or below characters.

Source: https://skathi.land/css/text-emphasis/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-emphasis

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `dot` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `text-emphasis: dot` logs an advisory and is not applied; `CSS.supports("text-emphasis", "dot")` returns `false`.
