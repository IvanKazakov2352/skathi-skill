# text-wrap-mode

> Sets whether text wraps.

Source: https://skathi.land/css/text-wrap-mode/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-wrap-mode

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `nowrap` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: keep a status pill on one line

```css
.status-pill {
  padding: 2px 8px;
  border-radius: 999px;
  white-space: nowrap;
}
```

## Edge cases

- `text-wrap-mode: nowrap` logs an advisory and is not applied; `CSS.supports("text-wrap-mode", "nowrap")` returns `false`.

## Instead

Use `white-space: nowrap` for no wrapping.

## Related

- [text-wrap](text-wrap.md)
- [white-space](white-space.md)
