# text-wrap-style

> Sets how wrapped text is balanced across lines.

Source: https://skathi.land/css/text-wrap-style/

- Kind: Property (Typography and text)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-wrap-style

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `balance` | Supported | 0.2.0 | Balances up to six lines. Longer blocks wrap normally. |
| `pretty` | Partial | 0.2.0 | Uses normal wrapping. |
| `auto` | Supported | 0.2.0 |  |

## Examples

### Instead: keep a short card title on one line

```css
.card-title {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
```

## Edge cases

- `text-wrap-style: balance` logs an advisory and is not applied; `CSS.supports("text-wrap-style", "balance")` returns `false`.

## Related

- [text-wrap](text-wrap.md)
