# list-style-image

> Accepts `none`. List markers use the shape or numbering from `list-style-type`.

Source: https://skathi.land/css/list-style-image/

- Kind: Property (Generated content and lists)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/list-style-image

## Behavior

- Marker images are not drawn.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 | The marker comes from `list-style-type`. |
| `<image>` | Not planned | 0.2.0 | Marker images are not drawn. |
| `url(a.png)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: draw checkmark bullets

```css
.checklist li {
  display: flex;
  gap: 8px;
  list-style-type: none;
}
.checklist li::before {
  content: "✓";
  color: #1e8e3e;
}
```

## Edge cases

- `list-style-image: url(…)` is dropped with an advisory; `list-style-image: none` is accepted.

## Instead

Use `::before { content: "…" }`.

## Related

- [list-style-type](list-style-type.md)
