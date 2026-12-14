# white-space-collapse

> Sets how white space in text is collapsed.

Source: https://skathi.land/css/white-space-collapse/

- Kind: Property (Typography and text)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/white-space-collapse

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `preserve` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: keep a breadcrumb on one line

```css
.breadcrumb {
  display: flex;
  gap: 4px;
  white-space: nowrap;
}
```

## Edge cases

- `white-space-collapse: preserve` logs an advisory and is not applied; `CSS.supports("white-space-collapse", "preserve")` returns `false`.

## Instead

Use `white-space: nowrap` for no wrapping.

## Related

- [white-space](white-space.md)
