# text-wrap

> Sets whether and how text wraps.

Source: https://skathi.land/css/text-wrap/

- Kind: Shorthand (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-wrap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `balance` | Unsupported |  | Not applied by the app stylesheet mapper. |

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

## Instead

Use `white-space: nowrap` for no wrapping.

## Related

- [text-wrap-mode](text-wrap-mode.md)
- [text-wrap-style](text-wrap-style.md)
- [white-space](white-space.md)
