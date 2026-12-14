# field-sizing

> Lets text inputs, textareas, and closed selects size to their content.

Source: https://skathi.land/css/field-sizing/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.7.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/field-sizing

## Behavior

- Empty text fields use their placeholder or caret width. Textareas can grow vertically after wrapping. A select measures the selected option label and its control padding.
- Content sizing applies to text inputs, textareas, and closed selects.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `fixed` | Supported | 0.7.0 |  |
| `content` | Supported | 0.7.0 |  |

## Edge cases

- A `field-sizing` declaration is dropped with an advisory, and `CSS.supports()` returns `false` for it.

## Limitations

- Applies to text-entry inputs, textareas, and the closed select control. Other input types keep their existing sizing.

## Related

- [width](width.md)
- [height](height.md)
- [min-width](min-width.md)
- [max-width](max-width.md)
- [min-height](min-height.md)
- [max-height](max-height.md)
