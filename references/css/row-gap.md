# row-gap

> Sets the gap between rows in flex and grid layouts.

Source: https://skathi.land/css/row-gap/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Animates: interpolated.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/row-gap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Separate wrapped lines more than items

```css
.tags {
  display: flex;
  flex-wrap: wrap;
  column-gap: 4px;
  row-gap: 8px;
}
```

## Limitations

- `normal` changes nothing, so it cannot undo an earlier gap; write `0`.

## Related

- [gap](gap.md)
- [column-gap](column-gap.md)
