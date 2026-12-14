# text-wrap-style

> Sets how wrapped text is balanced across lines.

Source: https://skathi.land/css/text-wrap-style/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-wrap-style

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `balance` | Unsupported |  | Not applied by the app stylesheet mapper. |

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

## Instead

Use `white-space: nowrap` for no wrapping.

## Related

- [text-wrap](text-wrap.md)
