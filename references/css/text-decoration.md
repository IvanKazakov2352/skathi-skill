# text-decoration

> Draws lines on text, setting their kind, style, color and thickness in one declaration.

Source: https://skathi.land/css/text-decoration/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-decoration

## Behavior

- Use `text-decoration-line: none` to undo a decoration.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `underline` | Supported | 0.2.0 |  |
| `line-through red` | Supported | 0.2.0 |  |
| `overline dashed` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 |  |

## Examples

### Underline links on hover and strike through removed items

```css
.inline-link {
  color: #0969da;
}

.inline-link:hover {
  text-decoration: underline;
}

.removed-item {
  text-decoration: line-through #8c959f;
}
```

## Edge cases

- The shorthand resets the color to `currentColor`, which ends a `text-decoration-color` from an earlier rule.
- `CSS.supports("text-decoration", "none")` returns `false`.

## Related

- [text-decoration-line](text-decoration-line.md)
- [text-decoration-style](text-decoration-style.md)
- [text-decoration-color](text-decoration-color.md)
- [text-decoration-thickness](text-decoration-thickness.md)
