# block-size

> The flow-relative counterpart of `height`: sets the box's size along the block axis.

Source: https://skathi.land/css/block-size/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/block-size

## Behavior

- Mapped left-to-right, top-to-bottom. Lengths, percentages, `auto`, `none` and `calc()` are supported. Use `min-content`, `max-content` or `fit-content` to size the box from its contents.
- The stretch sizing keyword is not supported. Use 100% and account for margins separately.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `min-content` | Supported | 0.4.0 |  |
| `max-content` | Supported | 0.4.0 |  |
| `fit-content` | Supported | 0.4.0 |  |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `auto` | Supported | 0.4.0 |  |
| `10px` | Supported | 0.4.0 |  |
| `calc-size(auto, size)` | Supported | 0.4.0 |  |
| `stretch` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |

## Examples

### Give a toolbar a fixed height

```css
.toolbar {
  block-size: 40px;
}
```

## Edge cases

- The inline axis is horizontal and the block axis vertical: `writing-mode` is not applied, so the mapping never turns.

## Related

- [inline-size](inline-size.md)
- [min-inline-size](min-inline-size.md)
- [max-inline-size](max-inline-size.md)
- [min-block-size](min-block-size.md)
- [max-block-size](max-block-size.md)
