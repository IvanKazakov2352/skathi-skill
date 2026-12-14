# text-decoration-skip-ink

> Accepts `none`. Underlines run continuously across glyph ink.

Source: https://skathi.land/css/text-decoration-skip-ink/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-decoration-skip-ink

## Behavior

- The underline is one unbroken line.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `auto` | Not planned | 0.2.0 |  |

## Edge cases

- `none` is accepted without an advisory, since that is what is drawn; `auto` logs one.
- `CSS.supports("text-decoration-skip-ink", "auto")` returns `false`.

## Limitations

- The underline is one unbroken line.

## Related

- [text-decoration](text-decoration.md)
