# margin-block

> Sets the margins at the start and end of the block axis.

Source: https://skathi.land/css/margin-block/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/margin-block

## Behavior

- Mapped left-to-right, top-to-bottom.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Space a settings section from its neighbours

The first value is the top margin, the second the bottom one.

```css
.settings-section {
  margin-block: 24px 12px;
}
```

## Related

- [margin](margin.md)
- [margin-inline](margin-inline.md)
