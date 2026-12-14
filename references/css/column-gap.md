# column-gap

> Sets the gap between columns in flex and grid layouts.

Source: https://skathi.land/css/column-gap/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/column-gap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Separate a form's label column from its fields

```css
.form-grid {
  display: grid;
  grid-template-columns: 120px 1fr;
  column-gap: 16px;
  row-gap: 8px;
}
```

## Limitations

- `normal` changes nothing, so it cannot undo an earlier gap; write `0`.

## Related

- [gap](gap.md)
- [row-gap](row-gap.md)
