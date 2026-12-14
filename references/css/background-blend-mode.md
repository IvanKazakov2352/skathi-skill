# background-blend-mode

> Sets how an element's background layers blend with each other.

Source: https://skathi.land/css/background-blend-mode/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-blend-mode

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `multiply` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- A declaration prints an advisory and changes nothing; `CSS.supports("background-blend-mode", "multiply")` returns `false`.

## Related

- [mix-blend-mode](mix-blend-mode.md)
