# flex-wrap

> Sets whether flex items wrap onto several lines.

Source: https://skathi.land/css/flex-wrap/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/flex-wrap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `wrap` | Supported | 0.2.0 |  |
| `nowrap` | Supported | 0.2.0 |  |

## Examples

### Wrap tag chips onto new lines

```css
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.tag {
  padding: 2px 8px;
  border-radius: 9999px;
  background: #ffffff14;
}
```

## Related

- [flex-direction](flex-direction.md)
- [flex-flow](flex-flow.md)
