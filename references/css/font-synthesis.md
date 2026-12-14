# font-synthesis

> Sets whether the browser may synthesize bold, italic or small-capital faces the font lacks.

Source: https://skathi.land/css/font-synthesis/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-synthesis

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `font-synthesis: none` logs an advisory and is not applied; `CSS.supports("font-synthesis", "none")` returns `false`.
