# print-color-adjust

> Sets whether the browser may adjust colors to save ink when printing.

Source: https://skathi.land/css/print-color-adjust/

- Kind: Property (Color)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/print-color-adjust

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `exact` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `print-color-adjust: exact` logs an advisory and is not applied; `CSS.supports("print-color-adjust", "exact")` returns `false`.
