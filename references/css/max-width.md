# max-width

> Sets the largest width an element's box can grow to.

Source: https://skathi.land/css/max-width/

- Kind: Property (Box model and sizing)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/max-width

## Behavior

- Lengths, percentages, `auto`, `none` and `calc()` are supported. Bare intrinsic sizing keywords are skipped without an advisory.
- Intrinsic sizing keywords are ignored; use flex or grid sizing.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `calc-size()` | Supported | 0.4.0 | Sizes the box from its `auto`, `min-content`, `max-content`, `fit-content` or `content` size; see `calc-size()`. |
| `none` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |
| `calc-size(max-content, size)` | Supported | 0.4.0 |  |
| `min-content` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `max-content` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `fit-content` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `stretch` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Cap a chat bubble's width

```css
.bubble {
  max-width: 520px;
  padding: 8px 12px;
  border-radius: 12px;
  overflow-wrap: break-word;
}
```

### Center a readable column in a wide window

```css
.article {
  width: 100%;
  max-width: 680px;
  margin-inline: auto;
}
```

## Edge cases

- `max-width: none` removes a cap set by an earlier rule.
- When `max-width` is smaller than `min-width`, `min-width` wins.

## Related

- [width](width.md)
- [min-width](min-width.md)
