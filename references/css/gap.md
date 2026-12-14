# gap

> Sets the gaps between rows and columns in flex and grid layouts.

Source: https://skathi.land/css/gap/

- Kind: Shorthand (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/gap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `10px 20px` | Supported | 0.2.0 |  |

## Examples

### Space toolbar buttons without margins

```css
.toolbar {
  display: flex;
  gap: 4px;
}
```

### Space a card grid's rows and columns differently

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px 12px;
}
```

## Edge cases

- `em` resolves against the container's own `font-size`.

## Limitations

- `normal` changes nothing, so it cannot undo an earlier gap; write `0`.

## Related

- [row-gap](row-gap.md)
- [column-gap](column-gap.md)
