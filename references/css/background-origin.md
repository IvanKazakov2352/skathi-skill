# background-origin

> Sets which box background images are positioned from.

Source: https://skathi.land/css/background-origin/

- Kind: Property (Backgrounds and borders)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/background-origin

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `border-box` | Unsupported |  | Accepted by the parser without a visible effect. |
| `content-box` | Unsupported |  | Accepted by the parser without a visible effect. |

## Edge cases

- Accepted without an advisory and without effect, so `CSS.supports("background-origin", "content-box")` returns `true`.

## Limitations

- The background fills the padding box.

## Related

- [background-clip](background-clip.md)
