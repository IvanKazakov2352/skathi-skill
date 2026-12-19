# text-decoration-line

> Sets which lines are drawn on text: underline, overline or line-through.

Source: https://skathi.land/css/text-decoration-line/

- Kind: Property (Typography and text)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/text-decoration-line

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `underline` | Supported | 0.2.0 |  |
| `line-through` | Supported | 0.2.0 |  |
| `none` | Supported | 0.2.0 | Undoes an earlier decoration. |
| `overline` | Supported | 0.2.0 |  |
| `underline overline` | Supported | 0.2.0 |  |

## Examples

### Strike through completed tasks

```css
.task.done .task-title {
  text-decoration-line: line-through;
  color: #8c959f;
}

.task.done:hover .task-title {
  text-decoration-line: none;
}
```

## Edge cases

- `underline line-through` draws both lines.
- `none` cancels both lines, and a color, style or thickness declared later does not bring them back.

## Related

- [text-decoration](text-decoration.md)
