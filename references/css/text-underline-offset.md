# text-underline-offset

> Offsets an underline from the text. Negative lengths raise it.

Source: https://skathi.land/css/text-underline-offset/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-underline-offset

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `2px` | Supported | 0.2.0 |  |
| `-3px` | Supported | 0.2.0 |  |

## Examples

### Lower a link's underline clear of descenders

```css
.article a {
  color: #0969da;
  text-decoration-line: underline;
  text-underline-offset: 3px;
}
```

## Edge cases

- `auto` keeps the default position; a percentage logs an advisory.
- Declared without a line in the same rule, it moves an underline that another rule draws.

## Related

- [text-decoration](text-decoration.md)
- [text-underline-position](text-underline-position.md)
