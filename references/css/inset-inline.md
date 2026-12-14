# inset-inline

> Sets the offsets of a positioned element at the start and end of the inline axis.

Source: https://skathi.land/css/inset-inline/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/inset-inline

## Behavior

- Mapped left-to-right, top-to-bottom.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `0` | Supported | 0.2.0 |  |

## Examples

### Stretch a banner across the top of a pane

```css
.pane {
  position: relative;
}
.update-banner {
  position: absolute;
  top: 0;
  inset-inline: 0;
  height: 32px;
}
```

## Edge cases

- `initial` and `unset` reset both offsets to `auto`.

## Related

- [inset](inset.md)
- [inset-block](inset-block.md)
