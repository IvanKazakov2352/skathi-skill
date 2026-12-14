# inset-block

> Sets the offsets of a positioned element at the start and end of the block axis.

Source: https://skathi.land/css/inset-block/

- Kind: Shorthand (Spacing and logical properties)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/inset-block

## Behavior

- Mapped left-to-right, top-to-bottom.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `0` | Supported | 0.2.0 |  |

## Examples

### Run a side panel the full height of its parent

```css
.editor {
  position: relative;
}
.outline-panel {
  position: absolute;
  inset-block: 0;
  right: 0;
  width: 260px;
}
```

## Edge cases

- `initial` and `unset` reset both offsets to `auto`.

## Related

- [inset](inset.md)
- [inset-inline](inset-inline.md)
