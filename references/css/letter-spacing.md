# letter-spacing

> Sets extra space between characters.

Source: https://skathi.land/css/letter-spacing/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/letter-spacing

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `1px` | Supported | 0.2.0 |  |

## Examples

### Space out an uppercase sidebar heading

```css
.sidebar-section {
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}
```

## Edge cases

- `em` resolves against the element's own font size, so `0.06em` at `11px` is `0.66px`.
- `normal` is `0`.

## Limitations

- A percentage is not supported.

## Related

- [word-spacing](word-spacing.md)
