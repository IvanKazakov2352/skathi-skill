# text-justify

> Sets how justified text distributes its spacing.

Source: https://skathi.land/css/text-justify/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-justify

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `inter-word` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- `text-justify: inter-word` logs an advisory and is not applied; `CSS.supports("text-justify", "inter-word")` returns `false`.

## Related

- [text-align](text-align.md)
