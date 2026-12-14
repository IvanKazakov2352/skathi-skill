# quotes

> Sets the quotation marks used by `open-quote` and `close-quote`.

Source: https://skathi.land/css/quotes/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/quotes

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `quotes: none` logs an advisory and is not applied; `CSS.supports("quotes", "none")` returns `false`.
