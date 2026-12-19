# text-decoration-color

> Sets the color of text decoration lines.

Source: https://skathi.land/css/text-decoration-color/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-decoration-color

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `currentColor` | Supported | 0.2.0 |  |
| `red` | Supported | 0.2.0 |  |

## Examples

### Fade a link's underline in on hover

```css
.doc-link {
  text-decoration-line: underline;
  text-decoration-color: transparent;
  transition: text-decoration-color 150ms ease-out;
}

.doc-link:hover {
  text-decoration-color: #0969da;
}
```

## Edge cases

- Declared in a rule without a line, it colors a line from another rule, in either order, as Tailwind's separate `underline` and `decoration-*` classes need.
- `currentColor` logs an advisory. Leave the property unset instead: the line then takes the text color.

## Related

- [text-decoration](text-decoration.md)
