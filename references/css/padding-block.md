# padding-block

> Sets the padding at the start and end of the block axis.

Source: https://skathi.land/css/padding-block/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/padding-block

## Behavior

- Mapped left-to-right, top-to-bottom.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Pad a menu above its first item and below its last

```css
.menu {
  display: flex;
  flex-direction: column;
  padding-block: 4px;
}
```

## Related

- [padding](padding.md)
- [padding-inline](padding-inline.md)
