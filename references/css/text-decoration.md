# text-decoration

> Draws lines on text, setting their kind, style, color and thickness in one declaration.

Source: https://skathi.land/css/text-decoration/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-decoration

## Behavior

- Use `text-decoration-line: none` to undo a decoration.
- `none` cannot undo an earlier line; use `text-decoration-line: none`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `underline` | Supported | 0.2.0 |  |
| `line-through red` | Supported | 0.2.0 |  |
| `none` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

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

## Limitations

- Underline and line-through are drawn; overline is not.
- A style such as `wavy` or a thickness written in the shorthand is ignored without an advisory; set `text-decoration-style` and `text-decoration-thickness` as longhands.

## Related

- [text-decoration-line](text-decoration-line.md)
- [text-decoration-style](text-decoration-style.md)
- [text-decoration-color](text-decoration-color.md)
- [text-decoration-thickness](text-decoration-thickness.md)
