# max-block-size

> The flow-relative counterpart of `max-height`: sets the box's size along the block axis.

Source: https://skathi.land/css/max-block-size/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/max-block-size

## Behavior

- Mapped left-to-right, top-to-bottom. Lengths, percentages, `auto`, `none` and `calc()` are supported. Bare intrinsic sizing keywords are skipped without an advisory.
- Intrinsic sizing keywords are ignored; use flex or grid sizing.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `none` | Supported | 0.4.0 |  |
| `10px` | Supported | 0.4.0 |  |
| `calc-size(fit-content, size)` | Supported | 0.4.0 |  |
| `min-content` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |
| `max-content` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |
| `fit-content` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |
| `stretch` | Unsupported | 0.4.0 | Not applied by the app stylesheet mapper. |

## Examples

### Cap a popover's height

```css
.popover {
  max-block-size: 360px;
  overflow-y: auto;
}
```

## Edge cases

- The inline axis is horizontal and the block axis vertical: `writing-mode` is not applied, so the mapping never turns.

## Related

- [inline-size](inline-size.md)
- [block-size](block-size.md)
- [min-inline-size](min-inline-size.md)
- [max-inline-size](max-inline-size.md)
- [min-block-size](min-block-size.md)
