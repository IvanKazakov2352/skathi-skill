# text-wrap

> Sets whether and how text wraps.

Source: https://skathi.land/css/text-wrap/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-wrap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `wrap` | Supported | 0.2.0 |  |
| `nowrap` | Supported | 0.2.0 |  |
| `balance` | Supported | 0.2.0 |  |
| `pretty` | Supported | 0.2.0 |  |

## Examples

### Instead: stop a button label from wrapping

```css
.dialog-actions button {
  padding: 6px 12px;
  white-space: nowrap;
}
```

## Edge cases

- `text-wrap: balance` logs an advisory and is not applied; `CSS.supports("text-wrap", "balance")` returns `false`, so an `@supports (text-wrap: balance)` block is skipped.

## Related

- [text-wrap-mode](text-wrap-mode.md)
- [text-wrap-style](text-wrap-style.md)
- [white-space](white-space.md)
