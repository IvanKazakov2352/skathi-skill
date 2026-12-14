# min-inline-size

> The flow-relative counterpart of `min-width`: sets the box's size along the inline axis.

Source: https://skathi.land/css/min-inline-size/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/min-inline-size

## Behavior

- Mapped left-to-right, top-to-bottom. Lengths, percentages, `auto`, `none` and `calc()` are supported. Bare intrinsic sizing keywords are skipped without an advisory.
- Intrinsic sizing keywords are ignored; use flex or grid sizing.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `auto` | Supported | 0.4.0 |  |
| `10px` | Supported | 0.4.0 |  |
| `calc-size(min-content, size)` | Supported | 0.4.0 |  |
| `min-content` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |
| `max-content` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |
| `fit-content` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |
| `stretch` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |

## Examples

### Keep a button from getting too narrow

```css
.dialog-button {
  min-inline-size: 88px;
}
```

## Edge cases

- The inline axis is horizontal and the block axis vertical: `writing-mode` is not applied, so the mapping never turns.

## Related

- [inline-size](inline-size.md)
- [block-size](block-size.md)
- [max-inline-size](max-inline-size.md)
- [min-block-size](min-block-size.md)
- [max-block-size](max-block-size.md)
