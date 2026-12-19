# text-wrap-mode

> Sets whether text wraps.

Source: https://skathi.land/css/text-wrap-mode/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-wrap-mode

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `wrap` | Supported | 0.2.0 |  |
| `nowrap` | Supported | 0.2.0 |  |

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

## Related

- [text-wrap](text-wrap.md)
- [white-space](white-space.md)
