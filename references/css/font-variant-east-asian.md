# font-variant-east-asian

> Selects East Asian glyph variants such as simplified, traditional or ruby forms.

Source: https://skathi.land/css/font-variant-east-asian/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/font-variant-east-asian

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `ruby` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `font-variant-east-asian: ruby` logs an advisory and is not applied; `CSS.supports("font-variant-east-asian", "ruby")` returns `false`.
