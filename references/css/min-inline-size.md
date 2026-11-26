# min-inline-size

> The flow-relative counterpart of `min-width`: sets the box's size along the inline axis.

Source: https://skathi.land/css/min-inline-size/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.4.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/min-inline-size

## Behavior

- Mapped left-to-right, top-to-bottom. Lengths, percentages, `auto`, `none` and `calc()` are supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `min-content` | Not planned | 0.4.0 | Ignored without an advisory; use flex or grid sizing. |
| `max-content` | Not planned | 0.4.0 | Ignored without an advisory; use flex or grid sizing. |
| `fit-content` | Not planned | 0.4.0 | Ignored without an advisory; use flex or grid sizing. |
| `stretch` | Not planned | 0.4.0 | Ignored without an advisory; use flex or grid sizing. |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |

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
