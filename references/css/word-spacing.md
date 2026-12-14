# word-spacing

> Sets extra space between words.

Source: https://skathi.land/css/word-spacing/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/word-spacing

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `2px` | Supported | 0.2.0 |  |

## Examples

### Loosen the words of a tracked-out banner

```css
.update-banner {
  text-transform: uppercase;
  letter-spacing: 0.1em;
  word-spacing: 0.25em;
}
```

## Edge cases

- `normal` is `0`, and `em` resolves against the element's own font size.

## Limitations

- A percentage is not supported.

## Related

- [letter-spacing](letter-spacing.md)
