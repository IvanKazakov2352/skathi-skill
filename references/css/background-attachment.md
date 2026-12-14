# background-attachment

> Sets whether a background scrolls with its element or stays fixed to the viewport.

Source: https://skathi.land/css/background-attachment/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-attachment

## Behavior

- A background scrolls with its element.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `scroll` | Unsupported |  | Accepted by the parser without a visible effect. |
| `fixed` | Unsupported |  | Accepted by the parser without a visible effect. |

## Edge cases

- `CSS.supports("background-attachment", "fixed")` returns `true`, so feature detection does not catch it.

## Limitations

- Ignored without an advisory.
