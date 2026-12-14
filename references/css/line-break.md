# line-break

> Sets the strictness of line-breaking rules for CJK text.

Source: https://skathi.land/css/line-break/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/line-break

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `strict` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `line-break: strict` logs an advisory and is not applied; `CSS.supports("line-break", "strict")` returns `false`.
