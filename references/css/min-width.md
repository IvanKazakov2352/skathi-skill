# min-width

> Sets the smallest width an element's box can shrink to.

Source: https://skathi.land/css/min-width/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/min-width

## Behavior

- Lengths, percentages, `auto`, `none` and `calc()` are supported. Use `min-content`, `max-content` or `fit-content` to size the box from its contents.
- The stretch sizing keyword is not supported. Use 100% and account for margins separately.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `min-content` | Supported | 0.2.0 |  |
| `max-content` | Supported | 0.2.0 |  |
| `fit-content` | Supported | 0.2.0 |  |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |
| `calc-size(min-content, size)` | Supported | 0.4.0 |  |
| `stretch` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Let a long title truncate inside a flex row

Without `min-width: 0` the title never shrinks below its one line of text, and pushes the row wider.

```css
.chat-header {
  display: flex;
  align-items: center;
  gap: 8px;
}
.chat-title {
  flex: 1;
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

### Keep a button wide enough for its label

```css
.dialog-button {
  min-width: 88px;
  padding: 6px 12px;
}
```

## Edge cases

- A flex item's `min-width: auto` is its min-content width: wrapping text can shrink to its longest word, and `white-space: nowrap` text keeps its whole line.
- An item with `overflow: hidden`, `auto` or `scroll` has an automatic minimum of `0`, so it shrinks without `min-width: 0`.

## Related

- [width](width.md)
- [max-width](max-width.md)
