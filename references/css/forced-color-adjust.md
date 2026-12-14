# forced-color-adjust

> Sets whether an element's colors may be overridden in forced-colors mode.

Source: https://skathi.land/css/forced-color-adjust/

- Kind: Property (Color)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/forced-color-adjust

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `forced-color-adjust: none` logs an advisory and is not applied; `CSS.supports("forced-color-adjust", "none")` returns `false`.

## Related

- [@media (forced-colors)](media-forced-colors.md)
